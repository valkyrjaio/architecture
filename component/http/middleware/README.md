# Http Middleware

Part of [Http](../README.md). Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

The pipeline has seven stages. Each stage has one contract, and one class
implements several contracts to run at several stages. A middleware receives the
stage's handler as its last argument. It calls that handler to continue, or it
returns a response to stop the work.

| Stage             | Contract                            | Receives                               | Returns                  |
| ----------------- | ----------------------------------- | -------------------------------------- | ------------------------ |
| `RequestReceived` | `RequestReceivedMiddlewareContract` | the request                            | a request, or a response |
| `RouteMatched`    | `RouteMatchedMiddlewareContract`    | the request, and the route             | a route, or a response   |
| `RouteNotMatched` | `RouteNotMatchedMiddlewareContract` | the request, and a default response    | a response               |
| `RouteDispatched` | `RouteDispatchedMiddlewareContract` | the request, the response, the route   | a response               |
| `ThrowableCaught` | `ThrowableCaughtMiddlewareContract` | the request, a response, the throwable | a response               |
| `SendingResponse` | `SendingResponseMiddlewareContract` | the request, and the final response    | a response               |
| `ResponseSent`    | `ResponseSentMiddlewareContract`    | the request, and the sent response     | nothing                  |

## What each stage is for

**`RequestReceived` is the only stage that sees every request**, including one
that matches no route. It holds what applies to all of them: a maintenance-mode
check, a rate limit, and a lookup of a cached response. Code here answers at
once and skips the rest.

```text
class MaintenanceModeMiddleware implements RequestReceivedMiddlewareContract {

    construct(underMaintenance: bool) { }

    requestReceived(request, handler) {
        if (this.underMaintenance) {
            return new HtmlResponse(
                "<h1>Service unavailable</h1>",
                StatusCode.SERVICE_UNAVAILABLE,
            )
        }

        return handler.requestReceived(request)
    }
}
```

**`RouteMatched` knows the route, and the handler has not run.** A decision
about this route belongs here: authentication, authorization, resolving a
tenant, validating the input. Code here answers at once instead of letting the
handler run.

```text
class AuthMiddleware implements RouteMatchedMiddlewareContract {

    routeMatched(request, route, handler) {
        if (request.getHeaders().getHeaderLine(HeaderName.AUTHORIZATION) == "") {
            return new RedirectResponse(new Uri(path: "/login"))
        }

        return handler.routeMatched(request, route)
    }
}
```

**`RouteNotMatched` replaces a default response.** The framework supplies a
not-found response, and a not-allowed response where the path matches a route
under another method. Return a response of your own to present the failure the
way the application presents every other one.

**`RouteDispatched` transforms what the handler produced.** It receives the
route as well as the response, so it reads the declaration while it shapes the
output.

```text
class RouteNameHeaderMiddleware implements RouteDispatchedMiddlewareContract {

    routeDispatched(request, response, route, handler) {
        headers = response.getHeaders().withAddedHeaders(
            new Header("X-Route-Name", route.getName()),
        )

        return handler.routeDispatched(request, response.withHeaders(headers), route)
    }
}
```

**`ThrowableCaught` turns a failure into a reply.** It receives the throwable
and a response built from it, so it holds the reporting and the application's
own error presentation.

```text
class ReportThrowableMiddleware implements ThrowableCaughtMiddlewareContract {

    construct(logger: LoggerContract) { }

    throwableCaught(request, response, throwable, handler) {
        this.logger.throwable(throwable, "Http dispatch failed")

        return handler.throwableCaught(request, response, throwable)
    }
}
```

The throwable and its trace belong in a record rather than in the response. Log
records a throwable with its type, its message and its trace
([Log](../../log/README.md)).

**`SendingResponse` is the last chance to change the response.** The response is
final, and nothing is written yet. Compression belongs here, and so does a
header that depends on the finished body.

```text
class SecurityHeadersMiddleware implements SendingResponseMiddlewareContract {

    sendingResponse(request, response, handler) {
        headers = response.getHeaders().withAddedHeaders(
            new Header("X-Frame-Options", "DENY"),
            new Header("X-Content-Type-Options", "nosniff"),
        )

        return handler.sendingResponse(request, response.withHeaders(headers))
    }
}
```

**`ResponseSent` runs after the client has the response.** It returns nothing,
and the client sees no effect, so work the caller never waits for belongs here.

```text
class AuditLogMiddleware implements ResponseSentMiddlewareContract {

    construct(logger: LoggerContract) { }

    responseSent(request, response, handler) {
        this.logger.info("Answered " + request.getUri().getPath(), {
            status: response.getStatusCode().code(),
        })

        handler.responseSent(request, response)
    }
}
```

Warning: `SendingResponse` and `ResponseSent` **always run**, including after an
answer at `RequestReceived` and after a throwable. Code at either stage cannot
assume a route matched or a handler ran.

Warning: debug mode is the one exception. With debug mode on, the request
handler rethrows a throwable instead of mapping it to a response, so
`ThrowableCaught`, `SendingResponse` and `ResponseSent` do not run for that
request.

## Globally, per stage

The application's config declares one list per stage. Each list names classes,
and the stage handler resolves each class from the container when the stage
runs.

```text
class Config implements ConfigContract, HttpConfigContract {
    requestReceivedMiddleware = [MaintenanceModeMiddleware]
    routeMatchedMiddleware    = [AuthMiddleware, RequestStructMiddleware]
    routeNotMatchedMiddleware = [ViewRouteNotMatchedMiddleware]
    routeDispatchedMiddleware = [ResponseStructMiddleware]
    throwableCaughtMiddleware = [ReportThrowableMiddleware]
    sendingResponseMiddleware = [SecurityHeadersMiddleware]
    responseSentMiddleware    = [AuditLogMiddleware]
}
```

Every class in a list needs a binding, because the stage handler resolves the
class by its id. Bind your own middleware in a service provider. The framework
publishes its own ([Server](../server/README.md#the-middleware-the-component-ships)).

The pipeline config lists each property and its default
([Configuration](../README.md#the-pipeline-config)).

## Per route

Five stages are also scheduled on the route itself. The two global-only stages
are `RequestReceived`, which runs before a route exists, and
`RouteNotMatched`, which runs when no route matched.

A port with a marker for it names the class once, and the collector reads which
stage contracts the class implements.

```text
@Route(path: "/admin", name: "admin.dashboard")
@Middleware(AuthMiddleware)
@Middleware(AuditLogMiddleware)
@Handler([AdminRouteProvider, "dashboardHandler"])
dashboard() { }
```

The stage-named arguments do the same with the stage spelled out, which is also
what a route built as data uses.

```text
@Route(
    path: "/admin",
    name: "admin.dashboard",
    routeMatchedMiddleware: [AuthMiddleware],
    responseSentMiddleware: [AuditLogMiddleware],
)
@Handler([AdminRouteProvider, "dashboardHandler"])
dashboard() { }
```

Global middleware runs first, then the route's own. Both run at the stage they
are scheduled for.

Warning: **middleware is appended and never deduplicated.** Scheduling one class
twice at one stage runs it twice. That is the application's defect to fix, and
the framework does not hide it.
