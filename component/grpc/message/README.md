# Grpc Message

Part of the Grpc component. [The Grpc README](../README.md) describes how this
subcomponent works with the others.

## The call

| Asks              | Returns                                                |
| ----------------- | ------------------------------------------------------ |
| `getMethod`       | the full method, which is the routing key              |
| `getMetadata`     | the metadata the caller sent                           |
| `getDeadline`     | when the caller stops waiting                          |
| `getCancellation` | whether the caller gave up                             |
| `getPeer`         | who called, and how they authenticated                 |
| `getMessages`     | the inbound messages                                   |
| `isStreaming`     | whether the call runs under the streaming model        |
| `getRoute`        | the route, once the router resolved one                |
| `hasRoute`        | whether the call carries a route yet                   |
| `send`            | pushes one outbound message, under the streaming model |
| `cancellable`     | wraps a sequence, so iteration stops on a cancellation |
| `withRoute`       | returns a copy of the call carrying the route          |

The call is immutable, and `withRoute` is the one change. The response is
immutable too, with a `with` form for each part of it.

## The four shapes, and the two models

A method declares which side streams, and the two flags give the protocol's four
shapes.

| Shape            | Declares                                | Runs under |
| ---------------- | --------------------------------------- | ---------- |
| unary            | neither flag                            | buffered   |
| server streaming | `serverStreaming`                       | buffered   |
| client streaming | `clientStreaming`                       | buffered   |
| bidirectional    | `clientStreaming` and `serverStreaming` | streaming  |

**Under the buffered model the handler runs once.** The adapter reads every
inbound message first, so `getMessages` returns a fixed sequence, and the handler
returns its own messages on the response.

```text
@Route(name: "ListGreetings", serverStreaming: true)
listGreetings(container, route) {
    return ServiceResponse.ok().withMessages(container.getSingleton(GreetingRepository).all())
}
```

**Under the streaming model the handler runs while messages arrive.** The adapter
calls the handler at once, `getMessages` yields each message as it arrives, and
the handler replies through `send` rather than by returning its messages.

```text
@Route(name: "Chat", clientStreaming: true, serverStreaming: true)
chat(container, route) {
    call = container.getSingleton(ServiceCallContract)

    for (message in call.getMessages()) {
        call.send(message)
    }

    return ServiceResponse.ok()
}
```

**Buffered is the default**, and it is the shape the pipeline is designed
around. Streaming is the deliberate exception, for a caller that waits for a
reply before it sends more. Without it such a caller would deadlock.

Warning: `send` fails under the buffered model. Return the messages on the
response instead.

Warning: `send` fails for a second send that starts while the first one runs. A
streaming handler emits from one thread.

Warning: the inbound sequence ends on a half-close, and it ends on a
cancellation too. Read the cancellation after the loop to tell the two apart.

A streaming response reaches the wire through an **outbound stream**, which the
adapter owns. The stream sends the headers, then each message, and it closes
with the terminal response.

## Status

A response carries a status, and the status carries a code from the gRPC
standard set: `OK`, `CANCELLED`, `UNKNOWN`, `INVALID_ARGUMENT`,
`DEADLINE_EXCEEDED`, `NOT_FOUND`, `ALREADY_EXISTS`, `PERMISSION_DENIED`,
`RESOURCE_EXHAUSTED`, `FAILED_PRECONDITION`, `ABORTED`, `OUT_OF_RANGE`,
`UNIMPLEMENTED`, `INTERNAL`, `UNAVAILABLE`, `DATA_LOSS` and `UNAUTHENTICATED`.

The set is the protocol's, so a port adds nothing to it and renames nothing in
it. `Status` carries one named constructor per code, and a response carries one
for each case a handler answers with often.

```text
user = container.getSingleton(UserRepository).find(id)

// The method failed, and the code names the failure.
if (user == null) {
    return ServiceResponse.of(Status.notFound("No such user."))
}

// The method succeeded.
return ServiceResponse.ok(user)
```

| Builds                          | Answers with                         |
| ------------------------------- | ------------------------------------ |
| `ServiceResponse.ok`            | `OK`, with the messages you pass     |
| `ServiceResponse.of`            | the status you pass                  |
| `ServiceResponse.unimplemented` | `UNIMPLEMENTED`                      |
| `ServiceResponse.cancelled`     | `CANCELLED`, for the reason you pass |

| Asks on a status | Answers                                   |
| ---------------- | ----------------------------------------- |
| `getCode`        | the code                                  |
| `getMessage`     | the message that travels with the code    |
| `getDetails`     | the details, where the status carries any |
| `hasDetails`     | whether it carries details                |
| `isOk`           | whether the call succeeded                |
| `isCancellation` | whether it represents a cancellation      |

A caller tests the meaning rather than comparing codes, so `isOk` and
`isCancellation` are what a middleware branches on.

**Prefer returning a status to throwing.** A status is the protocol's own
vocabulary, and a throwable has to be mapped to one.

## Metadata

Metadata is the key and value pairs a call carries. The caller sends it one way,
and the response sends it back the other way.

```text
traceId = call.getMetadata().get("x-trace-id")

return ServiceResponse.ok(user)
    .withTrailingMetadata(new Metadata().with("x-trace-id", traceId))
```

| Asks          | Does                                   |
| ------------- | -------------------------------------- |
| `get`         | reads a key's first value              |
| `getAll`      | reads a key's values                   |
| `has`         | answers whether a key holds a value    |
| `isBinaryKey` | answers whether a key carries binary   |
| `with`        | returns metadata with a key replaced   |
| `withAdded`   | returns metadata with a value appended |
| `without`     | returns metadata with a key removed    |

Metadata is iterable, so a middleware that copies or records every pair reads
them by iterating.

A key is case insensitive, and the metadata lowercases each one it is given. A
key that ends in `-bin` carries a binary value, and every other key carries a
string.

**Metadata validates on write.** An invalid key and a value whose type does not
match its key's kind each fail where the caller set them, rather than when the
response reaches the wire.

A response carries metadata twice. The **initial** metadata is the headers, and
the **trailing** metadata follows the last message.

Warning: the initial metadata locks once the first message reaches the wire. Set
it before the handler sends anything. The trailing metadata stays open until the
handler returns.

## The deadline and the cancellation

**The deadline and the cancellation are separate.** A deadline passes on its
own. A cancellation is something the caller did. A component that treated them
as one could not tell a slow call from an abandoned one.

| Asks on the deadline | Answers                      |
| -------------------- | ---------------------------- |
| `getAbsoluteTime`    | the instant the call expires |
| `getRemaining`       | how long is left             |
| `isExpired`          | whether the instant passed   |
| `hasDeadline`        | whether the caller set one   |

| Asks on the cancellation | Does                                  |
| ------------------------ | ------------------------------------- |
| `isCancelled`            | answers whether the caller gave up    |
| `getReason`              | reads which of the two causes it was  |
| `throwIfCancelled`       | throws instead of answering           |
| `onCancelled`            | runs a listener when the call cancels |

**Neither one is ever absent.** Each has a sentinel for "none", so no caller
checks for an empty value. The sentinel deadline is a finite far-future instant
rather than an unbounded one, so arithmetic on it cannot overflow.

The reason is where the two meet. A cancellation reports either that the caller
cancelled or that the deadline passed, so code tests the cancellation and reads
the reason where the difference matters.

### Cancellation is cooperative

A caller can give up at any time, and **the framework never interrupts running
handler code**. Forcible interruption is unsafe in every one of these languages,
so the model is the same everywhere.

The framework checks the cancellation between its own steps and stops advancing
when it is set. A handler that runs a long computation, or that calls a library
which knows nothing about cancellation, checks for itself.

```text
chargeEach(container, route) {
    call = container.getSingleton(ServiceCallContract)

    for (order in call.getMessages()) {
        if (call.getCancellation().isCancelled()) {
            return ServiceResponse.cancelled(call.getCancellation().getReason())
        }

        container.getSingleton(PaymentGateway).charge(order)
    }

    return ServiceResponse.ok()
}
```

`cancellable` does the same for a sequence the handler iterates, so a loop over
it ends when the call cancels.

**A detected cancellation produces a response, not a throwable.** So
cancellation is never a special case in the `ThrowableCaught` stage, and that
stage handles only real failures.

A handler that does not check runs to completion after the caller has gone.
