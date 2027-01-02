# Queue Application

Implements the `Application` row of
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/queue/QUEUE.md),
in the shape that
[`APPLICATION.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/application/APPLICATION.md#the-protocol-application)
defines.

## Introduction

The `Application` subcomponent boots a queue application. It builds on the
Application component, which holds what every protocol's application shares
([Application](../../application/README.md)).

| Class                                         | Is                                                         |
| --------------------------------------------- | ---------------------------------------------------------- |
| `Kernel/Contract/ApplicationContract`         | the queue application contract                             |
| `Kernel/<Framework>`                          | the queue application                                      |
| `Kernel/ChildApplication`                     | the queue application scoped to one job                    |
| `Provider/Contract/ComponentProviderContract` | the contract of a component provider with job routes       |
| `Provider/QueueApplicationComponentProvider`  | the components a queue application needs                   |
| `Data/Contract/QueueConfigContract`           | the queue application config                               |
| `Data/QueueConfig`                            | the default implementation of the queue application config |
| `Entry/App`                                   | the entry that runs one job                                |
| `Entry/PushApp`                               | the entry that receives one job a processor sends          |
| `Entry/Abstract/App`                          | the boot steps every queue entry shares                    |
| `Entry/Abstract/WorkerApp`                    | the base a persistent runtime shares                       |
| `Entry/Abstract/PullApp`                      | the base a polling runtime shares                          |
| `Entry/Abstract/InternalApp`                  | the base an in-process client shares                       |
| `Entry/<Runtime>/<Runtime>App`                | one per processor that a runtime polls                     |

## Writing the queue config

`QueueConfigContract` extends `ConfigContract`, and it adds the middleware at
each queue stage.

| Property                    | Holds                               | Default                             |
| --------------------------- | ----------------------------------- | ----------------------------------- |
| `jobReceivedMiddleware`     | the middleware at `JobReceived`     | none                                |
| `routeMatchedMiddleware`    | the middleware at `RouteMatched`    | none                                |
| `routeNotMatchedMiddleware` | the middleware at `RouteNotMatched` | none                                |
| `routeDispatchedMiddleware` | the middleware at `RouteDispatched` | none                                |
| `throwableCaughtMiddleware` | the middleware at `ThrowableCaught` | the log and retry-policy middleware |
| `settlingResultMiddleware`  | the middleware at `SettlingResult`  | none                                |
| `resultSettledMiddleware`   | the middleware at `ResultSettled`   | none                                |

Replacing `throwableCaughtMiddleware` replaces the defaults, so a config that
sets it names the retry-policy middleware again. Without it a throwable never
becomes a retry.

Which processor a deployment runs on is the **entry's** own configuration. The
pipeline config holds nothing about a broker, which is what keeps the component
free of any processor.

```text
class Config extends QueueConfig {

    construct() {
        super(
            dir: "/srv/orders",
            key: "a secret this environment holds",
            providers: [
                new AppQueueComponentProvider(),
            ],
        )
    }
}
```

## The component provider

`QueueApplicationComponentProvider` names `ApplicationComponentProvider` first,
and then the Queue and Log components. Name it first in your own application's
component provider.

A component provider that declares job routes implements Queue's
`ComponentProviderContract`. That contract extends the shared one and adds
`getQueueProviders`:

```text
// ComponentProviderContract is Queue's, in Queue/Application/Provider/Contract.
class AppQueueComponentProvider implements ComponentProviderContract {

    getComponentProviders(app) {
        return [
            new QueueApplicationComponentProvider(),
        ]
    }

    getContainerProviders(app) {
        return []
    }

    getEventProviders(app) {
        return []
    }

    getQueueProviders(app) {
        return [
            new OrderQueueRouteProvider(),
        ]
    }
}
```

## The application

Queue's `ApplicationContract` extends the shared `ApplicationContract`, and adds
one reader:

| Operation           | Answers                                           |
| ------------------- | ------------------------------------------------- |
| `getQueueProviders` | the queue route providers collected from the tree |

The boot binds the application under the shared contract and under Queue's
contract, so both resolve to the same object.

## Pointing a runtime at an entry point

A queue entry is told apart by who starts a delivery
([Running a consumer](../README.md#running-a-consumer)).

| Entry                          | Runs                                                     |
| ------------------------------ | -------------------------------------------------------- |
| `Entry/App`                    | one job, and settles nothing with a processor            |
| `Entry/PushApp`                | one job that a processor sends, and sends the settlement |
| `Entry/Abstract/App`           | nothing; it is what every queue entry shares             |
| `Entry/Abstract/WorkerApp`     | nothing; it is what a persistent runtime shares          |
| `Entry/Abstract/PullApp`       | nothing; it is what a polling runtime shares             |
| `Entry/Abstract/InternalApp`   | nothing; it is what an in-process client shares          |
| `Entry/<Runtime>/<Runtime>App` | the jobs that runtime polls from its processor           |

Point a process manager at the runtime entry for your processor:

```text
// The project's polling entry file, which a process manager runs.
// SqsApp is Queue/Application/Entry/Sqs/SqsApp.
SqsApp.run(new Config())
```

`Entry/App` binds a settler that does nothing, because no processor waits for the
result. `PushApp` binds a settler that sends the result as the response.

Point your web server at `PushApp` where the processor sends each job.

`PushApp` is the one class in Queue that uses Http, so Http is an optional
dependency of Queue. Install Http only for a deployment that runs `PushApp`. A
deployment that only polls needs no Http.

## Serving many jobs from one process

A persistent runtime boots once and runs each job on a child application.
`Kernel/ChildApplication` is the queue child. It answers `getContainer` with the
child container, and it forwards every other operation to the parent,
`getQueueProviders` included.

`WorkerApp` is what a persistent queue runtime shares.

`bootstrap` runs `start`, not `app` alone. So the worker runs the process-wide
steps once, and sets the default timezone
([Booting](../../application/README.md#booting)).

| Operation                 | Does                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `bootstrap`               | runs `start` once, and returns the application                                                                                            |
| `handle`                  | runs one job on a child, and binds a result settler that calls `settle`                                                                   |
| `handleJob`               | resolves the job handler and runs it                                                                                                      |
| `settle`                  | sends the outcome back to the processor                                                                                                   |
| `bootstrapParentServices` | resolves the services the parent holds                                                                                                    |
| `getChildApplication`     | constructs the child application for a job                                                                                                |
| `getChildContainer`       | constructs the child container for a job                                                                                                  |
| `bootstrapChildContainer` | registers the child application, under the shared and the protocol's contract, and the container and its provider collection on the child |

The job handler calls the settler between `SettlingResult` and `ResultSettled`, so
an entry supplies `settle` and never calls it.

`InternalApp` is different, because an in-process client runs a retry itself and only
the attempt ceiling ends that loop. Its `handleJob` changes every `RETRY` to
`DEAD_LETTER` when the job has no attempt left, whatever caused the `RETRY`. It must
do this between `handle` and `settle`, so it calls the steps of the handler itself
([Service registration](../README.md#service-registration)).

`PullApp` extends `WorkerApp` with the polling loop. A runtime entry for a
processor supplies these operations. The result settler calls `settle`, and the
loop calls the others:

| Operation    | Does                                     |
| ------------ | ---------------------------------------- |
| `connect`    | opens the link to the processor          |
| `receive`    | returns the next job, or none            |
| `settle`     | sends one job's outcome to the processor |
| `disconnect` | closes the link to the processor         |

```text
// PullApp is Queue/Application/Entry/Abstract/PullApp.
class OrdersApp extends PullApp {

    static connect(app) {
        self.client = app.getContainer().getSingleton(OrdersBrokerClient)
    }

    static receive() {
        return self.client.next()
    }

    static settle(job, result, client) {
        self.client.acknowledge(job, result)
    }

    static disconnect() {
        self.client.close()
    }
}
```

The example shows static steps. A port whose entry points hold instance steps
drops `static`
([Extending an entry point](../../application/README.md#extending-an-entry-point)).
