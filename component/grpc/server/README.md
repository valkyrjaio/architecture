# Grpc Server

Part of the Grpc component. [The Grpc README](../README.md) describes how this
subcomponent works with the others.

## The service handler

The service handler declares `run` as the entry point an adapter calls, and
`handle` as the method that produces the response from the first five stages.
`run` calls `send` itself. Under the buffered model, an adapter that calls
`handle` instead calls `send` with the response, writes the response that `send`
returns, then passes that same response to `terminate`.

## The adapter

The component declares the adapter contract and ships no adapter. An
implementation owns both ends of a call: taking a native call apart into the
component's own types, and writing the component's response back out.

```text
interface ServiceAdapterContract {
    start(handler: ServiceHandlerContract)
    stop()
}
```

An adapter names a gRPC library, so it is the one piece that cannot live in the
component. An application supplies one, or installs a package that does. The
address it binds, the TLS settings and the thread pool are the implementation's
own, because this protocol's server is the transport rather than the language's
own.

The write happens **between** `SendingResponse` and `ResponseSent`, which is
what makes those two stages meaningful. The first can still change the response,
and the second runs once the response is on the wire.

**An outbound write respects backpressure.** A send does not hand the transport
more than it can take, and honoring that is the adapter's obligation, because
only the adapter knows the transport's writability.

Warning: no provider binds the adapter contract. The entry point of the runtime
starts the adapter, and it hands the service handler over.
