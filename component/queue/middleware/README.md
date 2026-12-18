# Queue Middleware

Part of [Queue](../README.md). Implements
[`QUEUE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/queue/QUEUE.md).

Seven stages run around a job, and each one has its own contract. An
application implements the contract for the stage it wants, and one class may
implement several.

| Stage             | Runs                   | May change                |
| ----------------- | ---------------------- | ------------------------- |
| `JobReceived`     | always                 | the job, or the outcome   |
| `RouteMatched`    | a route was found      | the route, or the outcome |
| `RouteNotMatched` | no route was found     | the outcome               |
| `RouteDispatched` | a route was found      | the outcome               |
| `ThrowableCaught` | a throwable was caught | the outcome               |
| `SettlingResult`  | always                 | the outcome               |
| `ResultSettled`   | always                 | nothing                   |

## Writing a middleware

Each stage's contract declares one method, named for the stage, and that method
takes the stage's own handler as its last parameter. Calling the handler passes
the work to the next middleware; returning an outcome instead ends the pipeline
there.

```text
class RejectStaleJobMiddleware implements JobReceivedMiddlewareContract {

    jobReceived(job, handler) {
        if (job.getEnqueuedAtMs() < now() - 86400000) {
            return JobResult.DEAD_LETTER
        }

        return handler.jobReceived(job)
    }
}
```

`JobReceived` and `RouteMatched` can **short-circuit**: each returns either the
thing it received or an outcome, and an outcome skips every remaining stage
before `SettlingResult`.

`SettlingResult` is the last place the outcome changes, because the entry
settles it next. `ResultSettled` runs after the settlement, so it holds work the
processor never waits for.

## Scheduling middleware

The application's Queue config holds one list per stage, and the provider gives
each stage handler the list for that stage. The
[pipeline config](../README.md#the-pipeline-config) lists the properties.

```text
class Config implements QueueConfigContract {
    jobReceivedMiddleware = [RejectStaleJobMiddleware]
    throwableCaughtMiddleware = [LogThrowableCaughtMiddleware, RetryPolicyThrowableCaughtMiddleware]
}
```

Middleware runs in registration order, and the framework removes no repeat.
Scheduling one class twice at a stage runs it twice.

## Middleware on one job

Declare it on the route, and the router appends it to the stage handlers for
that job alone.

```text
@Route(name: "charge-card", description: "Charge the card for an order")
@Handler([self, "chargeCard"])
@Middleware(name: RecordChargeAttemptMiddleware)
static chargeCard(container, route) {
    // ...
}
```

A route carries a list per stage, and the stage a class lands in follows from
the contracts the class implements. `RouteNotMatched` takes no route-level
middleware, because no route matched.
