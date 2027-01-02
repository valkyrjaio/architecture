# Http Application

Implements the `Application` row of
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/http/HTTP.md),
in the shape that
[`APPLICATION.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/application/APPLICATION.md#the-protocol-application)
defines.

## Introduction

The `Application` subcomponent boots an HTTP application. It builds on the
Application component, which holds what every protocol's application shares
([Application](../../application/README.md)).

| Class                                         | Is                                                        |
| --------------------------------------------- | --------------------------------------------------------- |
| `Kernel/Contract/ApplicationContract`         | the HTTP application contract                             |
| `Kernel/<Framework>`                          | the HTTP application                                      |
| `Kernel/ChildApplication`                     | the HTTP application scoped to one request                |
| `Provider/Contract/ComponentProviderContract` | the contract of a component provider with HTTP routes     |
| `Provider/HttpApplicationComponentProvider`   | the components an HTTP application needs                  |
| `Data/Contract/HttpConfigContract`            | the HTTP application config                               |
| `Data/HttpConfig`                             | the default implementation of the HTTP application config |
| `Entry/App`                                   | the default entry point                                   |
| `Entry/Abstract/App`                          | the boot steps every HTTP entry shares                    |
| `Entry/Abstract/WorkerApp`                    | the base a persistent runtime shares                      |
| `Entry/<Runtime>/<Runtime>App`                | one per runtime that needs its own server                 |

Each class here has the name of the role it fills. Where it has the same name as
the shared class it extends, the port qualifies the shared class.

## Writing the HTTP config

`HttpConfigContract` extends `ConfigContract`, and it adds one list per HTTP
stage. Each list names the middleware classes scheduled globally at that stage.
`requestBodyLimit` holds the limit of a request body in bytes
([The limit of a request body](#the-limit-of-a-request-body)).

| Property                    | Holds                              | Default                                                         |
| --------------------------- | ---------------------------------- | --------------------------------------------------------------- |
| `requestReceivedMiddleware` | the `RequestReceived` middleware   | an empty set                                                    |
| `routeMatchedMiddleware`    | the `RouteMatched` middleware      | an empty set                                                    |
| `routeNotMatchedMiddleware` | the `RouteNotMatched` middleware   | `ViewRouteNotMatchedMiddleware`                                 |
| `routeDispatchedMiddleware` | the `RouteDispatched` middleware   | an empty set                                                    |
| `throwableCaughtMiddleware` | the `ThrowableCaught` middleware   | `LogThrowableCaughtMiddleware`, `ViewThrowableCaughtMiddleware` |
| `sendingResponseMiddleware` | the `SendingResponse` middleware   | an empty set                                                    |
| `responseSentMiddleware`    | the `ResponseSent` middleware      | an empty set                                                    |
| `requestBodyLimit`          | the largest request body, in bytes | 8,388,608, which is 8 MiB                                       |

Warning: a list you pass **replaces** the default. Re-list a built-in you keep,
or the list you pass takes that built-in away.

The Http entry point binds your config class under `HttpConfigContract`.
`HttpConfig` implements the contract, and the defaults above are that class's
own. A class that implements the contract from nothing supplies every
property itself.

Warning: nothing falls back. The boot binds the contract only where the
application's own config implements it. An application that implements nothing
has no pipeline config, and the stage handlers then fail to build.

Extend `HttpConfig` to take those defaults, and name the HTTP component provider
of your application:

```text
class Config extends HttpConfig {

    construct() {
        super(
            dir: "/srv/orders",
            key: "a secret this environment holds",
            providers: [
                new AppHttpComponentProvider(),
            ],
            requestReceivedMiddleware: [
                CacheResponseMiddleware,
            ],
        )
    }
}
```

## The component provider

`HttpApplicationComponentProvider` names `ApplicationComponentProvider` first,
and then the HTTP, Log and View components. Name it first in your own
application's component provider.

A component provider that declares HTTP routes implements Http's
`ComponentProviderContract`. That contract extends the shared one and adds
`getHttpProviders`:

```text
// ComponentProviderContract is Http's, in Http/Application/Provider/Contract.

class AppHttpComponentProvider implements ComponentProviderContract {

    getComponentProviders(app) {
        return [
            new HttpApplicationComponentProvider(),
        ]
    }

    getContainerProviders(app) {
        return [
            new AppHttpServiceProvider(),
        ]
    }

    getEventProviders(app) {
        return []
    }

    getHttpProviders(app) {
        return [
            new AppHttpRouteProvider(),
        ]
    }
}
```

Warning: the HTTP application reads `getHttpProviders` only from a component
provider that implements Http's `ComponentProviderContract`. A component
provider that declares the getter and implements only the shared contract
registers its bindings, and no route of it reaches the HTTP application.

## The application

Http's `ApplicationContract` extends the shared `ApplicationContract`, and adds
one reader:

| Operation          | Answers                                          |
| ------------------ | ------------------------------------------------ |
| `getHttpProviders` | the HTTP route providers collected from the tree |

The boot binds the application under the shared contract and under Http's
contract, so both resolve to the same object. The HTTP routing resolves Http's
contract.

```text
// ApplicationContract is Http's, in Http/Application/Kernel/Contract.
app = container.getSingleton(ApplicationContract)

routeProviders = app.getHttpProviders()
```

## Pointing a runtime at an entry point

`Entry/App` serves HTTP on the language's own server. Point the runtime at it
from the project's HTTP entry file:

```text
// The project's HTTP entry file, which the web server serves.
// App is Http/Application/Entry/App.
App.run(new Config())
```

| Entry                          | Runs                                            |
| ------------------------------ | ----------------------------------------------- |
| `Entry/App`                    | HTTP on the language's own server               |
| `Entry/Abstract/App`           | nothing; it is what every HTTP entry shares     |
| `Entry/Abstract/WorkerApp`     | nothing; it is what a persistent runtime shares |
| `Entry/<Runtime>/<Runtime>App` | HTTP on that runtime's server                   |

Each runtime that needs its own server gets a directory, and its entry takes the
runtime's name: `OpenSwoole/OpenSwooleApp`. A port names the runtimes its own
ecosystem has.

## The limit of a request body

The entry point reads a request body into memory, and it keeps no more than
`requestBodyLimit`. It answers 413 to a larger body, with a `Content-Length` or without
one. The limit counts the whole body, so the limit for an upload holds the file and the
other fields of the form.

Set the limit in your config:

```text
class Config extends HttpConfig {

    construct() {
        super(
            // ...the other settings
            requestBodyLimit: 32 * 1024 * 1024,
        )
    }
}
```

Warning: each request in progress can hold a body as large as the limit, and its form and
its files take more memory. Send a very large file to a file store rather than raise the
limit for every route.

The entry point also answers 400 to a `multipart/form-data` body that it cannot parse,
and it sends no answer where the client breaks off. No middleware runs in these cases, and
none runs for a 413, because no request exists.

## Serving many requests from one process

A persistent runtime boots once and serves each request on a child application.
`Kernel/ChildApplication` is the HTTP child. It answers `getContainer` with the
child container, and it forwards every other operation to the parent,
`getHttpProviders` included.

`WorkerApp` is what a persistent HTTP runtime shares.

`bootstrap` runs `start`, not `app` alone. So the worker runs the process-wide
steps once, and sets the default timezone
([Booting](../../application/README.md#booting)).

| Operation                 | Does                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `bootstrap`               | runs `start` once, and returns the application                                                                                            |
| `handle`                  | serves one request on a child, and binds the response sender where the entry passes one                                                   |
| `bootstrapParentServices` | resolves the services the parent holds                                                                                                    |
| `getChildApplication`     | constructs the child application for a request                                                                                            |
| `getChildContainer`       | constructs the child container for a request                                                                                              |
| `bootstrapChildContainer` | registers the child application, under the shared and the protocol's contract, and the container and its provider collection on the child |
| `handleRequest`           | resolves the request handler and runs it                                                                                                  |
| `getRequest`              | builds the request from the runtime                                                                                                       |
| `logThrowable`            | logs an error that no other part of the framework handled                                                                                 |

A runtime entry point extends it, boots once, and calls `handle` per request:

```text
// WorkerApp is Http/Application/Entry/Abstract/WorkerApp.
class CustomApp extends WorkerApp {

    static run(config) {
        app = self.bootstrap(config)

        // The runtime's own loop.
        while (runtime.hasRequest()) {
            try {
                self.serve(app)
            } catch (throwable) {
                // The answer comes first, so a log that fails does not take it away.
                try {
                    self.endFailedResponse(runtime.getResponse())
                } finally {
                    self.logThrowable(throwable)
                }
            }
        }
    }

    static serve(app) {
        try {
            request = self.getRequest()
        } catch (HttpInvalidArgumentException) {
            self.answerInvalidRequest(runtime.getResponse())

            return
        }

        self.handle(app, request, new RuntimeResponseSender(runtime.getResponse()))
    }

    // Answers 400 with an empty body.
    static answerInvalidRequest(response) { }

    // Answers 500 with an empty body when nothing was sent, without the headers and the
    // cookies of the failed response. Closes the connection when only a part was sent.
    // Changes nothing after a complete delivery. Must never throw, because nothing catches
    // its error.
    static endFailedResponse(response) { }
}
```

**An entry catches each error that no other part of the framework handled**, so one failed
request never stops the server. `logThrowable` writes to the error log of the runtime by
default. Override it to use a logger of your own:

```text
class CustomApp extends WorkerApp {

    static logThrowable(throwable) {
        errorTracker.report(throwable)
    }
}
```

An entry that reads the body itself also answers 413 to a body that is too large, and
sends nothing to a client that broke off ([The limit of a request body](#the-limit-of-a-request-body)).
Handle these two cases before the 400, because their exceptions can be a kind of
`HttpInvalidArgumentException`. Neither case reaches the request handler, and neither gets
the 500 or a line in the error log.

Warning: take no service from the container in `logThrowable`, because the container can be
what failed. An override must never throw, because nothing catches its error.

The example shows static steps. A port whose entry points hold instance steps
drops `static`
([Extending an entry point](../../application/README.md#extending-an-entry-point)).

A runtime that writes through the language's own response output passes no sender,
because the component's default sender writes there
([Pointing a runtime at the component](../README.md#pointing-a-runtime-at-the-component)).

`bootstrap` resolves the services that belong in the parent before it returns,
so each request reads them rather than building them again. Override
`bootstrapParentServices` to add one of the application's own:

```text
class CustomApp extends WorkerApp {

    static bootstrapParentServices(app) {
        app.getContainer().getSingleton(RouteCollectionContract)
        app.getContainer().getSingleton(OrderRepository)
    }
}
```

An override replaces the base's own list. Repeat what the base resolves where
the application still needs it. A service that no override resolves is built on
the child instead, once for each request.
