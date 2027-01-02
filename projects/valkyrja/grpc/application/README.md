# Grpc Application

Implements the `Application` row of
[`GRPC.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/grpc/GRPC.md),
in the shape that
[`APPLICATION.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/application/APPLICATION.md#the-protocol-application)
defines.

## Introduction

The `Application` subcomponent boots a gRPC application. It builds on the
Application component, which holds what every protocol's application shares
([Application](../../application/README.md)).

| Class                                         | Is                                                        |
| --------------------------------------------- | --------------------------------------------------------- |
| `Kernel/Contract/ApplicationContract`         | the gRPC application contract                             |
| `Kernel/<Framework>`                          | the gRPC application                                      |
| `Kernel/ChildApplication`                     | the gRPC application scoped to one call                   |
| `Provider/Contract/ComponentProviderContract` | the contract of a component provider with gRPC methods    |
| `Provider/GrpcApplicationComponentProvider`   | the components a gRPC application needs                   |
| `Data/Contract/GrpcConfigContract`            | the gRPC application config                               |
| `Data/GrpcConfig`                             | the default implementation of the gRPC application config |
| `Entry/App`                                   | the default entry point                                   |
| `Entry/Abstract/App`                          | the boot steps every gRPC entry shares                    |
| `Entry/Abstract/WorkerApp`                    | the base a persistent runtime shares                      |
| `Entry/<Runtime>/<Runtime>App`                | one per runtime that needs its own server                 |

## Writing the gRPC config

`GrpcConfigContract` extends `ConfigContract`, and it adds the inbound message
limit and the middleware at each gRPC stage.

Your application has one config class, and the gRPC entry binds it under this
contract. Extend `GrpcConfig` to take the defaults in the table, and set only
the properties you change.

| Property                    | Holds                                   | Default            |
| --------------------------- | --------------------------------------- | ------------------ |
| `maxInboundMessages`        | the inbound messages one call may carry | 1000               |
| `callReceivedMiddleware`    | the middleware at `CallReceived`        | none               |
| `routeMatchedMiddleware`    | the middleware at `RouteMatched`        | none               |
| `routeNotMatchedMiddleware` | the middleware at `RouteNotMatched`     | none               |
| `routeDispatchedMiddleware` | the middleware at `RouteDispatched`     | none               |
| `throwableCaughtMiddleware` | the middleware at `ThrowableCaught`     | the log middleware |
| `sendingResponseMiddleware` | the middleware at `SendingResponse`     | none               |
| `responseSentMiddleware`    | the middleware at `ResponseSent`        | none               |

```text
class Config extends GrpcConfig {

    construct() {
        super(
            // ...the rest of the config
            maxInboundMessages: 200,
            routeMatchedMiddleware: [
                AppAuthMiddleware,
            ],
        )
    }
}
```

`maxInboundMessages` bounds the inbound side. Under the buffered model the
adapter rejects a call that exceeds the bound with `RESOURCE_EXHAUSTED`. Under
the streaming model the value bounds the flow-control window, and it rejects no
call.

Replacing `throwableCaughtMiddleware` replaces the default, so a config that
sets it names the log middleware again where a failure still has to be recorded
([Log](../../log/README.md)).

```text
class Config extends GrpcConfig {

    construct() {
        super(
            dir: "/srv/orders",
            key: "a secret this environment holds",
            providers: [
                new AppGrpcComponentProvider(),
            ],
        )
    }
}
```

## The component provider

`GrpcApplicationComponentProvider` names `ApplicationComponentProvider` first,
and then the gRPC and Log components. Name it first in your own application's
component provider.

A component provider that declares gRPC methods implements Grpc's
`ComponentProviderContract`. That contract extends the shared one and adds
`getGrpcProviders`:

```text
// ComponentProviderContract is Grpc's, in Grpc/Application/Provider/Contract.
class AppGrpcComponentProvider implements ComponentProviderContract {

    getComponentProviders(app) {
        return [
            new GrpcApplicationComponentProvider(),
        ]
    }

    getContainerProviders(app) {
        return []
    }

    getEventProviders(app) {
        return []
    }

    getGrpcProviders(app) {
        return [
            new GreeterGrpcRouteProvider(),
        ]
    }
}
```

## The application

Grpc's `ApplicationContract` extends the shared `ApplicationContract`, and adds
one reader:

| Operation          | Answers                                          |
| ------------------ | ------------------------------------------------ |
| `getGrpcProviders` | the gRPC route providers collected from the tree |

The boot binds the application under the shared contract and under Grpc's
contract, so both resolve to the same object.

## Pointing a runtime at an entry point

| Entry                          | Runs                                            |
| ------------------------------ | ----------------------------------------------- |
| `Entry/App`                    | one call, from boot to response                 |
| `Entry/Abstract/App`           | nothing; it is what every gRPC entry shares     |
| `Entry/Abstract/WorkerApp`     | nothing; it is what a persistent runtime shares |
| `Entry/<Runtime>/<Runtime>App` | gRPC on that runtime's server                   |

`Entry/App` boots and handles one call, which suits a test or an embedding. It
binds an outbound stream that records the response, and it returns that response:

```text
// App is Grpc/Application/Entry/App.
response = App.handle(new Config(), call)
```

## Serving many calls from one process

A persistent runtime boots once and serves each call on a child application.
`Kernel/ChildApplication` is the gRPC child. It answers `getContainer` with the
child container, and it forwards every other operation to the parent,
`getGrpcProviders` included.

`WorkerApp` is what a persistent gRPC runtime shares.

`bootstrap` runs `start`, not `app` alone. So the worker runs the process-wide
steps once, and sets the default timezone
([Booting](../../application/README.md#booting)).

| Operation                 | Does                                                                                                                                      |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `bootstrap`               | runs `start` once, and returns the application                                                                                            |
| `dispatch`                | serves one call on a child, buffered or streaming, through the call's outbound stream                                                     |
| `bootstrapParentServices` | resolves the services the parent holds                                                                                                    |
| `getChildApplication`     | constructs the child application for a call                                                                                               |
| `getChildContainer`       | constructs the child container for a call                                                                                                 |
| `bootstrapChildContainer` | registers the child application, under the shared and the protocol's contract, and the container and its provider collection on the child |

A runtime entry point extends it, boots once, and calls `dispatch` per call:

```text
// WorkerApp is Grpc/Application/Entry/Abstract/WorkerApp.
class CustomApp extends WorkerApp {

    static run(config) {
        app = self.bootstrap(config)

        // The runtime's own loop.
        while (runtime.hasCall()) {
            self.dispatch(app, runtime.getCall(), runtime.getOutboundStream())
        }
    }
}
```

The example shows static steps. A port whose entry points hold instance steps
drops `static`
([Extending an entry point](../../application/README.md#extending-an-entry-point)).
