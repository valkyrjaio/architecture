# Queue

Implements
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/queue/QUEUE.md).

## Introduction

The Queue component runs work outside the unit of work that asked for it. One
part of the application publishes a **job**, and a consumer runs that job later,
in its own process.

A job is a name and a body. The name routes the job to a handler, exactly as a
path routes to a controller, and the body carries what the handler reads. The
component takes a job in and hands an **outcome** back.

Nobody waits for the outcome. A job is acknowledged, retried or dead-lettered
instead of answered, so a caller gets no reply and the handler reports what
happened to the processor rather than to a person.

The framework depends on no specific processor. The component defines the job,
the outcome and the pipeline, and a **client** publishes to one processor.
"Processor" covers a message broker and a managed platform that delivers over
HTTP. A client's own library is the application's dependency rather than the
framework's.

This document assumes the framework, where the container resolves the client and
a provider builds it.

## How the parts work together

A job passes through each subcomponent in turn, from the producer that publishes
it to the handler that settles it.

### A route names the job

The application declares each job as a route. The route's name is the job's
routing key, and the route names the handler that runs the job. See
[Routing](routing/README.md).

### A producer publishes the job

A producer builds a job, sets its retry policy, and pushes it through a client.
The client publishes the job to a processor, or runs it in the same process.
See [Client](client/README.md).

### The job travels as an envelope

The job crosses the processor as the envelope, which every port reads alike.
The envelope carries the name, the body, the headers and the retry policy. See
[Message](message/README.md).

### A consumer receives the job

An entry polls the processor or is sent the job, and it hands the job to the job
handler. The job handler runs the pipeline and returns the outcome to the entry.
See [Server](server/README.md).

### The router matches the route

The router finds the route that the job's name keys, and calls the route's
handler. See [Routing](routing/README.md).

### Middleware runs around the job

A middleware runs at each stage of the pipeline, and it can change the job, the
route or the outcome. The application schedules middleware in its config, or on
one route. See [Middleware](middleware/README.md).

### The handler returns an outcome

The handler returns one outcome of a closed set, and the entry settles that
outcome with the processor. A throwable from the handler becomes an outcome
too. See [Message](message/README.md) for the outcomes,
[Server](server/README.md) for how a throwable maps to one, and
[Throwable](throwable/README.md) for the exceptions.

## An end-to-end example

The producer publishes a job named `orders.charge-card`. The consumer runs the
route that name keys, and the outcome settles the job.

```text
// The application declares the job.
@Name("orders")
class OrderJobController {

    @Route(name: "charge-card", description: "Charge the card for an order")
    @Handler([self, "chargeCard"])
    static chargeCard(container, route) {
        job = container.getSingleton(JobContract)

        container.getSingleton(PaymentGateway).charge(job.getPayload().get("orderId"))

        return JobResult.ACK
    }
}

// The producer publishes the job.
client = container.getSingleton(ClientContract)
factory = container.getSingleton(JobFactoryContract)

client.push(factory.create("orders.charge-card", { orderId: order.id }))

// The entry, not the application, runs each delivered job.
job = factory.fromJson(delivery.body)
result = container.getSingleton(JobHandlerContract).run(job)

// The result is JobResult.ACK, so the entry acknowledges the delivery.
```

## Configuration

The component reads the application's Queue config for the pipeline. The client
reads config contracts of its own, which [Client](client/README.md#configuration)
describes.

Your application has one config class. Where it implements one of these
contracts, the provider binds your class. Where it does not, the provider binds
the component's own default. So implementing a contract is how you override, and
implementing nothing leaves every default in place.

### The pipeline config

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

## Service registration

The component ships one provider per area, and they bind:

| Binding                     | Is                                                 |
| --------------------------- | -------------------------------------------------- |
| `JobFactoryContract`        | the factory that builds a job                      |
| `RouteCollectionContract`   | the jobs, and the lookup the router uses           |
| `RouteCollectorContract`    | the collector for the way this port declares a job |
| `RouterContract`            | the router                                         |
| each stage handler contract | that stage's handler, as a singleton               |
| `JobHandlerContract`        | the handler that runs a job end to end             |
| each shipped middleware     | bound under its own name                           |
| `ClientContract`            | the client the client config names                 |
| each client                 | bound under its own name, for an explicit ask      |
| each client config          | your application's own config class                |

```text
class QueueServerServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            JobHandlerContract: [self, "publishJobHandler"],
            LogThrowableCaughtMiddleware: [self, "publishLogThrowableCaughtMiddleware"],
            RetryPolicyThrowableCaughtMiddleware: [self, "publishRetryPolicyThrowableCaughtMiddleware"],
        }
    }

    static publishJobHandler(container) {
        container.setSingleton(JobHandlerContract, new JobHandler(
            container: container,
            router: container.getSingleton(RouterContract),
            jobReceivedHandler: container.getSingleton(JobReceivedHandlerContract),
            throwableCaughtHandler: container.getSingleton(ThrowableCaughtHandlerContract),
            settlingResultHandler: container.getSingleton(SettlingResultHandlerContract),
            resultSettledHandler: container.getSingleton(ResultSettledHandlerContract),
        ))
    }
}
```

**The router and the job handler resolve the same stage handlers.** Each stage
handler is a singleton, so the middleware a route appends at a stage reaches the
handler that runs it. Two instances means that middleware never runs, and
nothing reports it.
