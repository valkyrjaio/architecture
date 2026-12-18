# Grpc Throwable

Part of the Grpc component. [The Grpc README](../README.md) describes how this
subcomponent works with the others.

## The hierarchy

Every exception the component throws implements `GrpcThrowable`. Routing,
Middleware and Server each add their own contract, such as
`GrpcRoutingThrowable`, and each one extends `GrpcThrowable`. So a caller that
catches `GrpcThrowable` catches every exception of the component.

Each level has an abstract runtime exception and an abstract invalid-argument
exception. The component throws only the concrete exceptions below.

## The exceptions

| Exception                            | Thrown when                                                     | Handle it by                                    |
| ------------------------------------ | --------------------------------------------------------------- | ----------------------------------------------- |
| `GrpcCancelledException`             | `throwIfCancelled` finds the call cancelled                     | letting it propagate                            |
| `GrpcMetadataInvalidKeyException`    | a metadata key is not a valid header name                       | fixing the key                                  |
| `GrpcMetadataInvalidValueException`  | a key without `-bin` gets a value that is not printable ASCII   | putting a binary value under a `-bin` key       |
| `GrpcNonStreamingSendException`      | a handler calls `send` under the buffered model                 | returning the messages on the response          |
| `GrpcConcurrentSendException`        | a send starts while another send on the same call runs          | sending from one thread                         |
| `GrpcRoutingInvalidMethodException`  | a method is not `/package.Service/Method`, or no route holds it | fixing the method, or asking `has` before `get` |
| `GrpcRoutingNoRouteHandlerException` | the collector finds no handler for a route marker               | naming a handler for the route                  |

`GrpcCancelledException` carries the cancellation's reason, and `getReason`
reads it.

## What the service handler does with a throwable

The service handler catches a throwable from every stage before
`SendingResponse`. It maps the throwable to a response, then it runs the
`ThrowableCaught` stage with both:

- `GrpcCancelledException` maps to `CANCELLED`, for the exception's reason.
- Every other throwable maps to `INTERNAL`.

A middleware at `ThrowableCaught` can replace that response. The metadata
exceptions and the send exceptions are faults in the caller's code, so they
answer `INTERNAL` unless the handler catches them.

```text
try {
    trailing = new Metadata().with(key, value)
} catch (GrpcMetadataInvalidKeyException exception) {
    return ServiceResponse.of(Status.invalidArgument("The key is not valid."))
}
```
