# Grpc Support

Part of the Grpc component. [The Grpc README](../README.md) describes how this
subcomponent works with the others.

## The cancellation check

`Cancellation.checkAndFinalize` runs the check the framework makes between its
own steps. It takes the call, and the response in hand where one exists. It
answers two questions, in this order:

1. Did the caller cancel, or did the deadline pass? The helper returns a
   cancellation response for that reason. Where a response is in hand, the
   helper keeps it and replaces only its status.
2. Does the response in hand already represent a cancellation? The helper
   returns that response.

Where both answers are no, the helper returns nothing, and the caller of the
helper continues.

The helper treats a passed deadline as a cancellation, even where the transport
never cancelled the call. So a call whose deadline passed before a check answers
`DEADLINE_EXCEEDED`, and the steps after that check do not run.

The service handler, the router and the stage handlers of the first five stages
each call the helper. An application calls the helper where it replaces one of
those classes, so the replacement stops on a cancellation the same way.

```text
// A stage handler that the application writes in place of the framework's own.
cancelled = Cancellation.checkAndFinalize(call, response)

if (cancelled != null) {
    return cancelled
}
```

A handler does not call the helper. A handler checks the cancellation itself
([Message](../message/README.md#cancellation-is-cooperative)).
