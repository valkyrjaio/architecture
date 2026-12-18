# Http Throwable

Part of [Http](../README.md). Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

Every throwable the component throws implements `HttpThrowable`. Each
subcomponent declares its own throwable contract, which extends `HttpThrowable`.
Catch the contract of the subcomponent you call, or catch `HttpThrowable` for
any of them.

Every base exception is abstract, so the framework throws only a concrete
exception. The names follow the hierarchy in
[`THROWABLES.md`](https://github.com/valkyrjaio/architecture/blob/26.x/convention/THROWABLES.md).

```text
try {
    path = url.getUrl("users.show", { id: 42 })
} catch (HttpRoutingThrowable throwable) {
    // No route has the name users.show.
    path = url.getUrl("users.index", {})
}
```

## What each subcomponent throws

| Subcomponent | Catch                  | Thrown when                                                                           |
| ------------ | ---------------------- | ------------------------------------------------------------------------------------- |
| `Message`    | `HttpMessageThrowable` | a value is invalid where it is built, or a stream or an uploaded file operation fails |
| `Routing`    | `HttpRoutingThrowable` | a lookup finds no route, or a route lacks what a caller reads from it                 |
| `Struct`     | `HttpStructThrowable`  | a json request struct receives a request that is not a `JsonServerRequestContract`    |

`Middleware`, `Server` and `Client` each declare a contract as well, so a caller
catches every subcomponent the same way.

Each part of `Message` declares its own contract under `HttpMessageThrowable`:
the request, the response, the header, the uploaded file, the stream, and the
uri.

The routing exceptions a caller meets:

| Exception                                     | Thrown when                                                        |
| --------------------------------------------- | ------------------------------------------------------------------ |
| `HttpRoutingInvalidRouteNameException`        | no route has the name a caller looks up                            |
| `HttpRoutingInvalidDynamicRouteNameException` | the named route is static, and the caller needs a dynamic route    |
| `HttpRoutingInvalidRoutePathException`        | no route has the path for that method, or a path lacks a parameter |
| `HttpRoutingInvalidRouteRegexException`       | no route has the pattern for that method                           |
| `HttpRoutingInvalidRouteParameterException`   | the route declares no parameter with the name a caller reads       |
| `HttpRoutingNoCastException`                  | a caller reads the cast of a parameter that declares none          |
| `HttpRoutingNoRequestStructException`         | a caller reads the request struct of a route that names none       |
| `HttpRoutingNoResponseStructException`        | a caller reads the response struct of a route that names none      |
| `HttpRoutingNoRouteHandlerException`          | the collector finds a route that names no handler                  |

## Fail from inside application code

A handler returns the response it means. Code deep inside the application
raises `HttpResponseException` instead, which carries a status, headers, and a
response where one is built already.

```text
throw new HttpResponseException(StatusCode.NOT_FOUND, "Resource not found.")
```

Two kinds extend it. `HttpNotFoundResponseException` defaults the status to
`StatusCode.NOT_FOUND`. `HttpRedirectResponseException` takes a uri, and builds
a redirect response to it with `StatusCode.FOUND` as the default status.

```text
throw new HttpRedirectResponseException(new Uri(path: "/login"))
```

The request handler catches every throwable. For an `HttpResponseException` it
uses the attached response, or it builds a generic response carrying that
throwable's status. **Every other throwable produces a generic server error**,
whatever it carries. The stage that catches a throwable then runs, and middleware
there replaces the response ([Middleware](../middleware/README.md)).

Warning: with debug mode on, the request handler does not catch the throwable.
The throwable leaves `handle`, so the `ThrowableCaught` stage and every stage
after it do not run.
