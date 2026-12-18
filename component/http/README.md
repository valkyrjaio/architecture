# Http

Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

The Http component takes a request and produces a response. It matches the
request to a route, calls that route's handler, and runs middleware at each
stage of the work.

The component owns no server. A runtime receives the bytes and hands the
component a request. The component never binds a port, and it never reads a
socket.

Http is a **protocol component**. It runs a seven-stage pipeline, and it shares
that pipeline's shape with Cli, Grpc and Queue. Every stage carries a name, and
application code attaches middleware to a stage by that name
([`LIFECYCLE.md`](https://github.com/valkyrjaio/architecture/blob/26.x/convention/LIFECYCLE.md)).

The component is seven subcomponents. Each one has a README of its own.

| Subcomponent                         | Holds                                                           |
| ------------------------------------ | --------------------------------------------------------------- |
| [`Message`](message/README.md)       | the value types a request and a response are made of            |
| [`Routing`](routing/README.md)       | the routes, and everything that turns a request into one        |
| [`Server`](server/README.md)         | the handler that runs a unit of work end to end                 |
| [`Middleware`](middleware/README.md) | one contract per pipeline stage, and the handlers               |
| [`Struct`](struct/README.md)         | the declared shape of a request's input and a response's output |
| [`Client`](client/README.md)         | the outbound side, for a request this application sends         |
| [`Throwable`](throwable/README.md)   | the component's throwable contracts and its exceptions          |

This document assumes the framework, where the container resolves each piece and
a provider builds it. [Container](../container/README.md) covers contracts,
bindings and the resolve operations.

## How a request flows

A request passes through the subcomponents in this order:

1. **A runtime hands the request to the server.** The runtime builds a server
   request and calls the request handler, which runs every stage that follows
   ([Server](server/README.md)).
2. **`RequestReceived` middleware sees the request first.** The middleware
   continues with the request, or it answers at once and skips the route
   ([Middleware](middleware/README.md)).
3. **The router matches the request to a route.** The routes come from the
   route providers. Where no route matches, `RouteNotMatched` middleware
   replaces the default response ([Routing](routing/README.md)).
4. **`RouteMatched` middleware decides about the route.** Authentication runs
   here. A request struct also validates the input here
   ([Struct](struct/README.md)).
5. **The route's handler produces the response.** The handler reads the request
   and builds a response from the message value types
   ([Message](message/README.md)).
6. **`RouteDispatched` middleware transforms the response.** A response struct
   shapes the body here ([Middleware](middleware/README.md)).
7. **A throwable becomes a response.** The request handler catches a throwable
   from any stage before this one, and `ThrowableCaught` middleware presents it
   ([Throwable](throwable/README.md)).
8. **The server sends the response.** `SendingResponse` middleware changes the
   response last. The server writes the response, and `ResponseSent` middleware
   runs after the client has it ([Server](server/README.md)).

A request the application sends itself takes the outbound side. The client uses
the same message value types ([Client](client/README.md)).

## An end-to-end example

A route provider declares one route, with a parameter, a middleware, and a
handler. The application's component provider lists this route provider
([Routing](routing/README.md#listing-the-providers)).

```text
class ArticleRouteProvider implements HttpRouteProviderContract {

    getControllerClasses() {
        return []
    }

    getRoutes() {
        return [
            new DynamicRoute(
                path: "/articles/{slug}",
                name: "articles.show",
                regex: "",
                parameters: [new Parameter(name: "slug", regex: Regex.SLUG)],
                routeMatchedMiddleware: [AuthMiddleware],
                handler: [self, "showHandler"],
            ),
        ]
    }

    static showHandler(container, route) {
        slug = route.getParameter("slug").getValue()

        return new JsonResponse({ slug: slug })
    }
}
```

The config schedules one middleware globally. `AuthMiddleware` and
`SecurityHeadersMiddleware` are the examples in
[Middleware](middleware/README.md#what-each-stage-is-for).

```text
class Config implements ConfigContract, HttpConfigContract {
    sendingResponseMiddleware = [SecurityHeadersMiddleware]
}
```

The runtime hands one request to the request handler. The comments trace each
stage.

```text
// GET /articles/hello-world, with an Authorization header
requestHandler = container.getSingleton(RequestHandlerContract)
requestHandler.run(request)

// RequestReceived: no middleware, so the request continues.
// The router matches articles.show, and the slug is "hello-world".
// RouteMatched: AuthMiddleware finds the header, so the route continues.
// The dispatcher calls showHandler, which returns a JsonResponse.
// RouteDispatched: no middleware, so the response continues.
// SendingResponse: SecurityHeadersMiddleware adds its headers.
// The request handler writes the response, then ResponseSent runs.
```

## Configuration

The component reads the application's HTTP config for the pipeline, plus one
config contract per concern that configures separately.

**The pipeline config is the application's own.** An HTTP application implements
`HttpConfigContract` on its config class, and the application's boot binds that
class. The framework ships a config class that implements the contract, and the
defaults below are that class's own. Extend that class to take those defaults. A
class that implements the contract from nothing supplies all seven properties
itself.

Warning: nothing falls back. The boot binds the contract only where the
application's own config implements it. An application that implements nothing
has no pipeline config, and the stage handlers then fail to build.

Each **per-concern** contract does have a default. Where your config class
implements one, the component's provider binds your class. Where it does not, the
provider binds the component's own default. So implementing a contract is how you
override, and implementing nothing leaves that concern's defaults in place.

```text
// In the component's provider. Your class, or the component's default.
static publishConfig(container) {
    config = container.getSingleton(ConfigContract)

    if (config implements HttpServerConfigContract) {
        container.setSingleton(HttpServerConfigContract, config)

        return
    }

    container.setSingleton(HttpServerConfigContract, new HttpServerConfig())
}
```

### The pipeline config

`HttpConfigContract` declares one list per stage. Each list names the middleware
classes scheduled globally at that stage.

| Property                    | Holds                            | Default                                                         |
| --------------------------- | -------------------------------- | --------------------------------------------------------------- |
| `requestReceivedMiddleware` | the `RequestReceived` middleware | an empty set                                                    |
| `routeMatchedMiddleware`    | the `RouteMatched` middleware    | an empty set                                                    |
| `routeNotMatchedMiddleware` | the `RouteNotMatched` middleware | `ViewRouteNotMatchedMiddleware`                                 |
| `routeDispatchedMiddleware` | the `RouteDispatched` middleware | an empty set                                                    |
| `throwableCaughtMiddleware` | the `ThrowableCaught` middleware | `LogThrowableCaughtMiddleware`, `ViewThrowableCaughtMiddleware` |
| `sendingResponseMiddleware` | the `SendingResponse` middleware | an empty set                                                    |
| `responseSentMiddleware`    | the `ResponseSent` middleware    | an empty set                                                    |

Warning: a list you pass **replaces** the default. Re-list a built-in you keep,
or the list you pass takes that built-in away.

### The server config

| Property                | Holds                              | Default                        |
| ----------------------- | ---------------------------------- | ------------------------------ |
| `responseCacheFilePath` | where a cached response is written | the framework's cache location |

A default that is only known at run time is not a value the config holds. The
framework resolves its own cache location after it sets the base path, so the
default here is nothing and the provider resolves the location.

```text
class Config implements ConfigContract, HttpConfigContract, HttpServerConfigContract {
    requestReceivedMiddleware = [CacheResponseMiddleware]
    responseSentMiddleware    = [CacheResponseMiddleware]

    responseCacheFilePath = "/app/storage/cache/response"
}
```

### The client config

| Property        | Holds                                    | Default                        |
| --------------- | ---------------------------------------- | ------------------------------ |
| `defaultClient` | the adapter `ClientContract` resolves to | the port's own library adapter |

Name a different adapter, and every call that resolves `ClientContract` gets it.
No call site changes, and a call that names an adapter directly is unaffected.

```text
class Config implements ConfigContract, HttpClientConfigContract {
    defaultClient = NullClient
}
```

### The log adapter's config

| Property              | Holds                          | Default            |
| --------------------- | ------------------------------ | ------------------ |
| `httpClientLogLogger` | which logger the records go to | the default logger |

The log adapter names a logger rather than holding one. So the records go
wherever that logger goes. Log covers the adapters that record
([Log](../log/README.md)).

Each property carries the component name as well as the adapter name, because
`Client` names a subcomponent of more than one component. So one config class
sets a different logger per component.

## Service registration

The component has one provider per area, and each one binds what that area
offers.

| Provider's area | Binds                                                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `Message`       | the response factory                                                                                                                       |
| `Routing`       | the router, the collection, the matcher, the collector, the processor, the url builder, the routing response factory, and the routing data |
| `Middleware`    | one stage handler per stage, each holding the config's middleware for that stage                                                           |
| `Server`        | the server config, the request handler, and each middleware the component ships                                                            |
| `Client`        | the client config, the log adapter's config, `ClientContract`, and each adapter under its own name                                         |

```text
class HttpServerServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            HttpServerConfigContract: [self, "publishConfig"],
            RequestHandlerContract: [self, "publishRequestHandler"],
            CacheResponseMiddleware: [self, "publishCacheResponseMiddleware"],
            // ...one publisher per middleware the component ships
        }
    }

    static publishRequestHandler(container) {
        app = container.getSingleton(ApplicationContract)

        container.setSingleton(RequestHandlerContract, new RequestHandler(
            container: container,
            router: container.getSingleton(RouterContract),
            requestReceivedHandler: container.getSingleton(RequestReceivedHandlerContract),
            throwableCaughtHandler: container.getSingleton(ThrowableCaughtHandlerContract),
            sendingResponseHandler: container.getSingleton(SendingResponseHandlerContract),
            responseSentHandler: container.getSingleton(ResponseSentHandlerContract),
            debug: app.getDebugMode(),
        ))
    }
}
```

A stage handler holds the middleware scheduled at its stage, and `add` is what
registers one. The middleware provider reads the config and adds each class as
it builds the handler.

```text
class HttpMiddlewareServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            RequestReceivedHandlerContract: [self, "publishRequestReceivedHandler"],
            // ...one publisher per stage
        }
    }

    static publishRequestReceivedHandler(container) {
        config = container.getSingleton(HttpConfigContract)

        handler = new RequestReceivedHandler(container)

        container.setSingleton(RequestReceivedHandlerContract, handler)

        handler.add(config.requestReceivedMiddleware)
    }
}
```

The client's provider follows the pattern every service component follows.
`ClientContract` resolves to the adapter the config names. The provider also
binds each adapter under its own name, for a caller that asks for one
directly.

```text
class HttpClientServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            HttpClientConfigContract: [self, "publishConfig"],
            HttpClientLogConfigContract: [self, "publishLogConfig"],
            ClientContract: [self, "publishClient"],
            LogClient: [self, "publishLogClient"],
            NullClient: [self, "publishNullClient"],
        }
    }

    static publishClient(container) {
        config = container.getSingleton(HttpClientConfigContract)

        container.setSingleton(
            ClientContract,
            container.getSingleton(config.defaultClient),
        )
    }

    static publishLogClient(container) {
        config = container.getSingleton(HttpClientLogConfigContract)

        container.setSingleton(LogClient, new LogClient(
            container.getSingleton(config.httpClientLogLogger),
        ))
    }
}
```
