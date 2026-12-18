# Queue Routing

Part of [Queue](../README.md). Implements
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/queue/QUEUE.md).

Routing turns a job's name into the handler that runs the job. The application
declares each job as a route, and the router matches a delivered job to its
route by the name.

## Declaring a job

A job route is a name, a description and a handler. Declare it on the method
that handles it, where the language has a marker for that, and the collector
reads each class a route provider lists.

```text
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
```

| Part            | Is                                               |
| --------------- | ------------------------------------------------ |
| the name        | the routing key, which is the job's `name` field |
| the description | what the job does, for a reader                  |
| the handler     | what to call, as a named reference               |
| the middleware  | what runs around this job, per stage             |

**The handler is named rather than taken from the method the marker sits on.**
The marker records what to register, and `@Handler` names the reference the
route carries. A route that names none is rejected where the routes are
collected. It is never registered, so no job is taken off the queue and
discarded unhandled.

**The name is a plain string.** It is the key a consumer matches, so renaming a
handler class does not strand a job already in the queue.

A `@Name` on the class prefixes every route the class declares, so one class
holds the jobs of one area.

### Declaring routes in a provider

A route provider returns the classes to scan and any prebuilt route, and the
application lists that provider in its config
([`PROVIDERS.md`](https://github.com/valkyrjaio/architecture/blob/26.x/convention/PROVIDERS.md)).
The component discovers nothing on its own.

```text
class AppQueueRouteProvider implements QueueRouteProviderContract {

    getControllerClasses() {
        return [OrderJobController]
    }

    getRoutes() {
        return [
            new Route(
                name: "orders.email-receipt",
                description: "Email the receipt for an order",
                handler: [ReceiptMailer, "send"],
            ),
        ]
    }
}
```

Each list is a literal with no conditional logic, because the build tool reads
the declaration rather than running it. A port whose language has no marker
returns an empty list from `getControllerClasses`.

## Writing a handler

A handler takes the container and the route, and returns an outcome. It reads
the job from the container, because the job is not a parameter.

```text
static chargeCard(container, route) {
    job = container.getSingleton(JobContract)

    if (container.getSingleton(OrderRepository).isCharged(job.getId())) {
        return JobResult.ACK
    }

    container.getSingleton(PaymentGateway).charge(job.getPayload().get("orderId"))

    return JobResult.ACK
}
```

**Write every handler to tolerate a duplicate delivery.** Delivery is at least
once, so the same job can arrive twice. The job's id is stable across every
retry, so it is what an idempotency check keys on.

Return the outcome where the handler knows what happened, and throw only for a
genuine failure. [The outcome](../message/README.md#the-outcome) covers what
each one settles as.
