# Http Server

Part of [Http](../README.md). Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

The Server subcomponent runs a request through the pipeline. It holds the
request handler, and the middleware the component ships.

## Pointing a runtime at the component

`RequestHandlerContract` is what a runtime calls. The runtime receives the bytes,
builds a `ServerRequestContract`, and hands that request to `run`. Everything
inward belongs to the framework.

```text
requestHandler = container.getSingleton(RequestHandlerContract)

requestHandler.run(request)
```

| Method   | Does                                                                |
| -------- | ------------------------------------------------------------------- |
| `run`    | runs every stage, and sends the response                            |
| `handle` | produces the response from the first five stages, and sends nothing |

An entry point for the runtime you deploy on resolves the handler and calls
`run`.

`send` sends the response, and `terminate` ends the request after the response
is sent.

Warning: `handle` stops after stage 5. A caller that takes `handle` owes stage 6
and stage 7. That caller calls `sendingResponse` on the `SendingResponse` stage
handler first, and sets the response it returns in the container. Then it
**sends the response that the stage returned** through `send`, then passes that
same response to `terminate`. A caller that sends the response it already held
discards every change stage 6 made. Call `run` everywhere else.

## The middleware the component ships

| Middleware                        | Stage                                | Does                                   |
| --------------------------------- | ------------------------------------ | -------------------------------------- |
| `CacheResponseMiddleware`         | `RequestReceived` and `ResponseSent` | reads a cached response, and writes it |
| `RedirectTrailingSlashMiddleware` | `RequestReceived`                    | redirects a path with a trailing slash |
| `RequestStructMiddleware`         | `RouteMatched`                       | enforces the route's request struct    |
| `ResponseStructMiddleware`        | `RouteDispatched`                    | shapes the body by the response struct |
| `ViewRouteNotMatchedMiddleware`   | `RouteNotMatched`                    | renders the not-found view             |
| `LogThrowableCaughtMiddleware`    | `ThrowableCaught`                    | records the throwable                  |
| `ViewThrowableCaughtMiddleware`   | `ThrowableCaught`                    | renders the error view                 |
| `NoCacheResponseMiddleware`       | `SendingResponse`                    | tells the client not to store          |

The two that render a view reach the View component
([View](../../view/README.md)). The one that records a throwable reaches Log
([Log](../../log/README.md)). The two struct middleware enforce what a route
declares ([Struct](../struct/README.md)).

## Cache a whole response

A response cache is middleware, and it needs **both halves scheduled**. The
`RequestReceived` half reads the cache and answers at once. The `ResponseSent`
half writes it.

```text
class Config implements ConfigContract, HttpConfigContract {
    requestReceivedMiddleware = [CacheResponseMiddleware]
    responseSentMiddleware    = [CacheResponseMiddleware]
}
```

Warning: one half alone does nothing useful. A read with no write never hits,
and a write with no read never serves.

The cache key is the request's path and its method. The key covers no query
string, no header and no identity, so the cache replays one entry to every later
caller of that path and method. Keep a response that varies per caller out of
this cache.

Four conditions decide what the cache does:

- **With debug mode on, the read half never serves.** The write half still
  writes, so the cache fills once per key and never hits.
- **An existing entry is never rewritten.** The write half skips a key that
  already holds an entry.
- **An entry expires, and the lifetime is fixed.** The read deletes an expired
  entry and lets the request run. No config property changes the lifetime.
- **A server-error response is never cached**, so a failure does not replay.

The server config sets where the cache writes
([Configuration](../README.md#the-server-config)).

`NoCacheResponseMiddleware` serves a different purpose. It sets the headers that
tell the **client** not to store a response. It does not change what this cache
holds.

```text
@Route(
    path: "/account",
    name: "account.show",
    sendingResponseMiddleware: [NoCacheResponseMiddleware],
)
@Handler([AccountRouteProvider, "accountHandler"])
account() { }
```
