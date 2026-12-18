# Queue Client

Part of [Queue](../README.md). Implements
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/queue/QUEUE.md).

A client is the produce side. It takes a job from the application and publishes
the job to one processor, or runs the job in the same process.

## Publishing a job

Resolve a client, build the job, and push it.

```text
client = container.getSingleton(ClientContract)
factory = container.getSingleton(JobFactoryContract)

client.push(factory.create("orders.charge-card", { orderId: order.id }))
```

| Method        | Does                                                   |
| ------------- | ------------------------------------------------------ |
| `push`        | stamps a fresh job and enqueues it                     |
| `retry`       | enqueues a job that is already incremented             |
| `requeue`     | increments the job as dispatched, then retries it      |
| `getPushed`   | returns the jobs this client took in this unit of work |
| `clearPushed` | drops that record, ending the unit of work it covers   |

`push` throws where the processor refuses the job. The framework calls `retry`
and `requeue`, and application code calls `push`.

A publish reports whether the processor accepted the job. It reports nothing
about the run, because the run happens in another process.

## Clients

Each client implements `ClientContract`, and each is registered under its own
name, so an application resolves whichever one it wants. `ClientContract`
itself resolves to the client the config names.

| Client              | Publishes to                                               |
| ------------------- | ---------------------------------------------------------- |
| `<Processor>Client` | one processor the port speaks to                           |
| `SyncClient`        | nothing; it runs the job at once, and blocks               |
| `DeferredClient`    | nothing; it holds the job for the end of this unit of work |
| `InMemoryClient`    | nothing; it records the job for a test                     |

Every port ships the three in-process clients. Which processors ship is the
port's own choice, because the component bridges none itself.

The in-process clients are interchangeable with a durable one, so a test and a
local run need no broker. `SyncClient` runs the whole retry chain inline, with
no hold between the attempts.

**Who performs a retry depends on the processor.** A client whose processor has
no native redelivery publishes a modified copy of the job: the attempt count
incremented, the modification time stamped, and the retry hold applied. A client
whose processor owns redelivery hands over the processor's own signal and writes
no copy, and the attempt count arrives from the processor.

### Adding a client

A client implements `ClientContract`. Where this port ships a base the clients
share, extend that instead and implement how the job is published.

```text
class NatsClient extends Client {

    construct(
        connection: NatsConnection,
        factory: JobFactoryContract,
        config: QueueNatsClientConfigContract,
    ) { }

    publish(job) {
        this.connection.publish(
            this.config.queueNatsClientSubject,
            this.factory.toJson(job),
        )
    }
}
```

Give it a config contract of its own, prefixing each property with the client's
name so one config class implements several contracts at once:

```text
interface QueueNatsClientConfigContract {
    queueNatsClientHost: string
    queueNatsClientPort: int
    queueNatsClientSubject: string
}
```

Register the client and its config in a service provider
([Container](../../container/README.md) covers providers and `publishers`), then
name the client in `defaultQueueClient`, or resolve it directly where you want
it:

```text
class AppQueueServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            NatsClient: [self, "publishNatsClient"],
        }
    }

    static publishNatsClient(container) {
        container.setSingleton(NatsClient, new NatsClient(
            container.getSingleton(NatsConnection),
            container.getSingleton(JobFactoryContract),
            container.getSingleton(QueueNatsClientConfigContract),
        ))
    }
}
```

An application that publishes through a second client declares a contract of its
own over `ClientContract`, and binds that contract to the second client.

## Configuration

The client reads one config contract of its own, and one per client. The
provider binds each one as the [Queue](../README.md#configuration) README
describes.

### The client config

| Property             | Holds                                   | Default                       |
| -------------------- | --------------------------------------- | ----------------------------- |
| `defaultQueueClient` | the client `ClientContract` resolves to | the port's own durable client |

```text
class Config implements ConfigContract, QueueClientConfigContract {
    defaultQueueClient = SyncClient
}
```

### Configuring a processor client

Each processor client carries the settings that processor needs, prefixed with
the client's name.

| Property                      | Holds                            | Default             |
| ----------------------------- | -------------------------------- | ------------------- |
| `queue<Processor>ClientHost`  | where to reach the processor     | the local host      |
| `queue<Processor>ClientPort`  | the port to reach it on          | the processor's own |
| `queue<Processor>ClientQueue` | the queue the jobs are pushed to | a default queue     |

```text
class Config implements ConfigContract, QueueClientConfigContract, QueueRedisClientConfigContract {
    defaultQueueClient = RedisClient

    queueRedisClientHost = "queue.internal"
    queueRedisClientPort = 6379
    queueRedisClientQueue = "queues:orders"
}
```

### Configuring an in-process client

| Property        | Holds                                 | Default |
| --------------- | ------------------------------------- | ------- |
| `syncEntry`     | the entry that runs each job inline   | none    |
| `deferredEntry` | the entry that runs each buffered job | none    |

Each names an entry of your own application, so the framework has no default to
fall back to. The provider throws where your config implements neither contract
and something resolves one of the two clients.

The in-memory client has no config contract. It records each job and publishes
nowhere, so there is nothing to set. Name it as the default in a test that
asserts on what was published.
