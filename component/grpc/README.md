# Grpc

Implements
[`GRPC.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/grpc/GRPC.md).

## Introduction

The Grpc component answers a remote procedure call. A caller names a service and
a method on it, the component routes that name to a handler, and the handler
answers with a **service response**.

A **service** is a class, and each remote method is a method of that class. The
routing key is the two names together, in the protocol's own form,
`/package.Service/Method`, and the match is exact.

The component owns no transport. An **adapter** runs a gRPC library, takes a
native call apart into the component's own types, and writes the response back.
The adapter is the one place a library is named, so the component speaks no wire
protocol.

**A message is the port's own any-or-object type.** The component adopts the
message type of no gRPC library, and bytes never reach the framework. A handler
decodes the message it was given, and the adapter translates.

This document assumes the framework, where the container resolves the call and a
provider builds the handlers.

## How a call runs

A call passes through the subcomponents in the order below. Each part ends with
the README that covers it.

### The runtime hands the call to the server

An adapter runs the gRPC library, and it receives each native call. The adapter
builds the component's call, and it gives the call to the service handler. The
service handler binds the call in the container and runs the `CallReceived`
stage. The [Server README](server/README.md) covers the service handler and the
adapter.

### The router finds the method

The router looks up the call's method in the route collection. An unknown method
runs the `RouteNotMatched` stage, and the response answers `UNIMPLEMENTED`. A
known method runs the `RouteMatched` stage, then the method's handler, then the
`RouteDispatched` stage. The [Routing README](routing/README.md) covers how an
application declares a service and writes a handler.

### Middleware runs at each stage

Seven stages run around the call, in a fixed order. The application schedules
middleware at each stage in its config, and a method adds its own. The
[Middleware README](middleware/README.md) covers the stages and their contracts.

### The handler returns a service response

The handler resolves the call from the container and reads its messages. It
returns a service response, which carries a status, the outbound messages and
the metadata. A streaming handler also sends messages while the call runs. The
[Message README](message/README.md) covers the call, the response and every
value they carry.

### The server writes the response

The service handler runs the `SendingResponse` stage. The adapter then writes
the response, and the service handler runs the `ResponseSent` stage. The
[Server README](server/README.md#the-adapter) covers the write.

### A failure or a cancellation

A throwable runs the `ThrowableCaught` stage. The
[Throwable README](throwable/README.md) lists the exceptions, and the response
each one becomes.

The framework stops a call that the caller cancelled. The
[Support README](support/README.md) covers the check the framework runs. The
[Message README](message/README.md#cancellation-is-cooperative) covers how a
handler checks for itself.

## An end-to-end example

The service below declares one remote method. A call to
`/example.Greeter/SayHello` runs the flow above. The router matches the method,
`AppAuthMiddleware` runs at `RouteMatched`, and the handler answers `OK` with a
greeting. A route provider lists `GreeterController`
([Routing](routing/README.md#declaring-methods-in-a-provider)).

```text
@Service(service: "example.Greeter")
class GreeterController {

    @Route(name: "SayHello")
    @Middleware(name: AppAuthMiddleware)
    sayHello(container, route) {
        call = container.getSingleton(ServiceCallContract)

        return ServiceResponse.ok(
            container.getSingleton(GreetingRepository).greet(call.getMessages()),
        )
    }
}
```

## Configuration

The component reads the application's gRPC config for the pipeline and for the
inbound message limit.

Your application has one config class. Where it implements this contract, the
provider binds your class. Where it does not, the provider binds the component's
own default. So implementing the contract is how you override, and implementing
nothing leaves every default in place.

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
class Config implements ConfigContract, GrpcConfigContract {
    maxInboundMessages = 200

    routeMatchedMiddleware = [AppAuthMiddleware]
}
```

`maxInboundMessages` bounds the inbound side. Under the buffered model the
adapter rejects a call that exceeds the bound with `RESOURCE_EXHAUSTED`. Under
the streaming model the value bounds the flow-control window, and it rejects no
call.

Replacing `throwableCaughtMiddleware` replaces the default, so a config that
sets it names the log middleware again where a failure still has to be recorded
([Log](../log/README.md)).

## Service registration

The component ships one provider per area, and they bind:

| Binding                     | Is                                                    |
| --------------------------- | ----------------------------------------------------- |
| `RouteCollectionContract`   | the methods, and the lookup the router uses           |
| `RouteCollectorContract`    | the collector for the way this port declares a method |
| `RouterContract`            | the router                                            |
| each stage handler contract | that stage's handler, as a singleton                  |
| `ServiceHandlerContract`    | the handler that runs a call end to end               |
| each shipped middleware     | bound under its own name                              |

```text
class GrpcServerServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            ServiceHandlerContract: [self, "publishServiceHandler"],
        }
    }

    static publishServiceHandler(container) {
        container.setSingleton(ServiceHandlerContract, new ServiceHandler(
            container: container,
            router: container.getSingleton(RouterContract),
            callReceivedHandler: container.getSingleton(CallReceivedHandlerContract),
            throwableCaughtHandler: container.getSingleton(ThrowableCaughtHandlerContract),
            sendingResponseHandler: container.getSingleton(SendingResponseHandlerContract),
            responseSentHandler: container.getSingleton(ResponseSentHandlerContract),
        ))
    }
}
```

**The router and the stage handlers resolve the same instances.** Each stage
handler is a singleton, so the middleware a method appends at a stage reaches the
handler that runs it. Two instances means that middleware never runs, and
nothing reports it.
