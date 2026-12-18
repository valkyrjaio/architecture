# Http Message

Part of [Http](../README.md). Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

The Message subcomponent holds the value types a request and a response are made
of.

Every message value type is **immutable**. A reader returns the value, and a
`with` form returns a copy that carries the change. So nothing changes a request
in place. A stage that wants a change returns the copy, and the stage that
follows receives that copy.

The message value types need no container. Construct a request or a response,
and call it.

## Reading the request

An inbound request is a `ServerRequestContract`: a request, plus the data the
server itself supplied. Read a parameter from the collection that matches its
**source**.

| Reader             | Returns                     | Holds                        |
| ------------------ | --------------------------- | ---------------------------- |
| `getQueryParams`   | a query collection          | the uri's query string       |
| `getParsedBody`    | a parsed body collection    | the submitted form           |
| `getCookieParams`  | a cookie collection         | what the client sent back    |
| `getServerParams`  | a server collection         | what the runtime supplied    |
| `getAttributes`    | an attribute collection     | what this process set itself |
| `getUploadedFiles` | an uploaded file collection | what the client uploaded     |
| `getHeaders`       | a header collection         | the request's headers        |
| `getBody`          | a stream                    | the request's body           |

**The collections are separate because the sources have different trust
levels.** Reading from the collection that matches the source is how an
application states which source it trusts. A port does not merge them into one
bag.

Each parameter collection answers the same questions:

| Method         | Returns                                            |
| -------------- | -------------------------------------------------- |
| `has`          | whether a key holds a value                        |
| `get`          | the first value under a key                        |
| `getValues`    | every value under a key, in order                  |
| `getAll`       | every key, with its value or values                |
| `getOnly`      | the keys you name, with their values               |
| `getAllExcept` | every key but the ones you name, with their values |
| `with`         | a copy holding the values you pass                 |
| `withAdded`    | a copy with those values added                     |

```text
page  = request.getQueryParams().get("page")
title = request.getParsedBody().get("title")
theme = request.getCookieParams().get("theme")

method = request.getMethod()      // a RequestMethod value
path   = request.getUri().getPath()
```

**The query, the form, the cookies and the uploaded files map each name to a list of values.** A
name is a literal string, so `filter[tag]` names one parameter, and a name can
repeat. `get` returns the first value, `getValues` returns every value in order,
and `withAdded` appends a value rather than replacing the name:

```text
// ?id=42&id=43&filter[tag]=a
first = request.getQueryParams().get("id")             // "42"
ids   = request.getQueryParams().getValues("id")       // ["42", "43"]
tag   = request.getQueryParams().get("filter[tag]")    // "a"
```

The server parameters, the attributes and parsed JSON hold one value for each
name, so `withAdded` replaces a name they hold already. Parsed JSON keeps its tree, so its `get` returns a nested collection for an object or an array. A reader never reaches into a bare map.

### The request kinds

| Kind                        | Is                                              |
| --------------------------- | ----------------------------------------------- |
| `RequestContract`           | an outbound request: method, uri, headers, body |
| `ServerRequestContract`     | an inbound request, with the server's own data  |
| `JsonServerRequestContract` | an inbound request whose body is parsed JSON    |

A JSON request parses its body into a collection of its own, which
`getParsedJson` returns. An entry point chooses which kind it builds, so an
application that serves JSON builds the JSON kind.

### Headers, files and the uri

A header is a `HeaderContract` with a parsed value, and `getHeaderLine` returns
one header's values joined into a string. The framework names every standard
header as a constant, so a reader names the constant rather than a string.

```text
auth = request.getHeaders().getHeaderLine(HeaderName.AUTHORIZATION)
```

An uploaded file reports its own error state. Check the state before you read
the file, because a failed upload has no contents.

Several files can share one name. `get` returns the first file of a name, and
`getValues` returns every file of the name, in order.

`get` throws for a name the request holds no file for, so check `has` first
when the file is optional.

```text
file = request.getUploadedFiles().get("avatar")

if (file.getError() == UploadError.OK) {
    file.moveTo("/var/uploads/avatar")
}
```

`getStream` reads the file instead of moving it. `getSize` and
`getClientMediaType` report what the client sent.

The uri is the address in parts, and each part has its own reader:
`getScheme`, `getHost`, `getPort`, `getPath`, `getQuery`, `getFragment` and
`getAuthority`. `getHostPort` and `getSchemeHostPort` return the combined
forms, and `isSecure` answers whether the scheme is secure.

### The body is a stream

A message body is a stream in every port, and the operations are the same
everywhere:

- `read` and `write` move bytes.
- `seek`, `tell` and `rewind` move the position and report it.
- `close` and `detach` end the stream.
- `getSize`, `getMetadata`, `isReadable`, `isWritable` and `isSeekable` report
  what the stream is.

Warning: a read starts at the stream's current position, and a write leaves the
position at the end. Rewind the stream after a write before you read it back.

```text
body = new Stream()
body.write("Welcome")
body.rewind()

contents = body.getContents()
```

Two backings satisfy the contract. A port whose language has seekable
synchronous I/O wraps a native handle. A port whose streams are asynchronous
holds an in-memory buffer instead. A buffer-backed stream cannot wrap a file
descriptor, so a port on that backing delivers a large file through a response
that writes the file directly.

## Building a response

**There is one response kind per kind of body.** Each one sets the status and
the content type its kind requires, so a caller states intent rather than
assembling headers.

| Kind               | Carries                   | Sets                  |
| ------------------ | ------------------------- | --------------------- |
| `Response`         | a body, as a stream       | the status you pass   |
| `EmptyResponse`    | no body                   | the no-content status |
| `TextResponse`     | plain text                | the text content type |
| `HtmlResponse`     | markup                    | the html content type |
| `JsonResponse`     | data, encoded             | the json content type |
| `XmlResponse`      | xml                       | the xml content type  |
| `RedirectResponse` | no body, and a target uri | a redirect status     |

```text
response = Response.create("raw body", StatusCode.OK)
json     = new JsonResponse({ user: "melech" })
html     = new HtmlResponse("<h1>Welcome</h1>")
text     = new TextResponse("Welcome")
empty    = new EmptyResponse()
created  = new JsonResponse({ id: 42 }, StatusCode.CREATED)
```

`Response.create` builds the body stream from a string, so most code reaches for
it rather than for the stream-based construction.

Every status is a value rather than a number. The value reports its own code,
its phrase, and its class. `isRedirect` covers 3xx, `isClientError` covers 4xx,
and `isServerError` covers 5xx. `isError` covers 4xx and 5xx together.

```text
if (response.getStatusCode().isServerError()) {
    logger.warning("Upstream failed", { status: response.getStatusCode().code() })
}
```

A json response reads and replaces its own data with `getBodyAsJson` and
`withJsonAsBody`. `withCallback` wraps the body in a named callback and sets the
javascript content type. `withoutCallback` writes the data back as json and sets
the json content type.

### A redirect

A redirect takes a uri rather than a string. A status that is not a redirect
status is a failure rather than a redirect to nowhere.

```text
redirect  = new RedirectResponse(new Uri(path: "/dashboard"))
permanent = new RedirectResponse(new Uri(path: "/dashboard"), StatusCode.MOVED_PERMANENTLY)
```

Two forms rewrite the target from the current request. `back` returns to the
referring address, or to the root where the referrer is missing or belongs to
another host. `secure` targets the secure scheme on the current host.

```text
redirect = new RedirectResponse(new Uri(path: "/")).back(request)
redirect = new RedirectResponse(new Uri(path: "/")).secure("/account", request)
```

### Headers and cookies

A response is immutable, and its header collection is too. Build the collection
you want, then build the response that carries it.

```text
headers  = response.getHeaders().withAddedHeaders(
    new Header(HeaderName.CACHE_CONTROL, "no-store"),
    new Header("X-Request-Id", "a1b2c3"),
)
response = response.withHeaders(headers)
```

| Method             | Returns a copy that                     |
| ------------------ | --------------------------------------- |
| `withHeader`       | holds one header, replacing a repeat    |
| `withHeaders`      | holds the headers you pass, and no more |
| `withAddedHeaders` | holds those headers as well             |
| `withoutHeader`    | holds every header but the one named    |
| `withoutHeaders`   | holds every header but the ones named   |

A cookie is a header, and the response sets it for you.

```text
cookie   = new Cookie(name: "theme", value: "dark", expire: 1735689600)
response = response.withCookie(cookie)
```

Pass the same cookie to `withoutCookie` to expire a cookie the client holds. The
framework names the common headers as classes of their own, which parse their
own value: a content type, a location, a referrer and a set-cookie.

### Build a response through the factory

`ResponseFactoryContract` builds four kinds behind one resolvable contract:
the base, the text, the json and the redirect kind. A service that returns one
of those does not name a response class. The empty, the html and the xml kind
have no builder, so a caller constructs those directly.

| Method                   | Builds                   | Takes                               |
| ------------------------ | ------------------------ | ----------------------------------- |
| `createResponse`         | a response               | content, a status, headers          |
| `createTextResponse`     | a text response          | content, a status, headers          |
| `createJsonResponse`     | a json response          | data, a status, headers             |
| `createJsonpResponse`    | a json response, wrapped | a callback, data, a status, headers |
| `createRedirectResponse` | a redirect               | a uri string, a status, headers     |

Every argument is optional, except the callback the wrapped form needs.

```text
response = responseFactory.createJsonResponse({ user: "melech" }, StatusCode.CREATED)
```
