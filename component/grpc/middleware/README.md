# Grpc Middleware

Part of the Grpc component. [The Grpc README](../README.md) describes how this
subcomponent works with the others.

## The stages

Seven stages run around a call, and each one has its own contract. An
application implements the contract for the stage it wants, and one class may
implement several.

| Stage             | Runs                   | May change                 |
| ----------------- | ---------------------- | -------------------------- |
| `CallReceived`    | always                 | the call, or the response  |
| `RouteMatched`    | a route was found      | the route, or the response |
| `RouteNotMatched` | no route was found     | the response               |
| `RouteDispatched` | a route was found      | the response               |
| `ThrowableCaught` | a throwable was caught | the response               |
| `SendingResponse` | always                 | the response               |
| `ResponseSent`    | always                 | nothing                    |

Each stage's contract declares one method, named for the stage, and that method
takes the stage's own handler as its last parameter. Calling the handler passes
the work to the next middleware; returning a response instead ends the pipeline
there.

```text
class AppAuthMiddleware implements RouteMatchedMiddlewareContract {

    routeMatched(call, route, handler) {
        if (! call.getMetadata().has("authorization")) {
            return ServiceResponse.of(Status.unauthenticated("No credentials."))
        }

        return handler.routeMatched(call, route)
    }
}
```

`CallReceived` and `RouteMatched` can **short-circuit**: each returns either the
thing it received or a response, and a response skips every remaining stage
before `SendingResponse`.

`SendingResponse` is the last place the response changes, because the adapter
writes it next. Under the streaming model it runs at the stream open, against a
response whose initial metadata becomes the headers. `ResponseSent` runs after
the write, so it holds work the caller never waits for.

**Middleware runs once per call, not once per message.** A stage is about the
call, so a streaming call does not multiply the pipeline.

## Scheduling middleware

The application's gRPC config holds one list per stage, and the provider gives
each stage handler the list for that stage.

```text
class Config implements GrpcConfigContract {
    routeMatchedMiddleware = [AppAuthMiddleware]
    throwableCaughtMiddleware = [LogThrowableCaughtMiddleware]
}
```

Middleware runs in registration order, and the framework removes no repeat.
Scheduling one class twice at a stage runs it twice.

Every middleware class needs a binding, because the stage handler resolves each
one through the container ([Container](../../container/README.md) covers bindings).

## Middleware on one method

Declare it on the method, and the router appends it to the stage handlers for
that call alone. A method's route carries a list per stage, and the stage a class
lands in follows from the contracts the class implements.

`RouteNotMatched` takes no method-level middleware, because no route matched.
That stage is where an application replaces the `UNIMPLEMENTED` answer for an
unknown method.
