# Http

The Http component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike. The protos in
[`projects/gleipnir/http`](../../gleipnir/http/message/ResponseContract.gleipnir) define the shape of each contract.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

Http takes a request and produces a response. It is a **protocol component**, so it
runs the pipeline in [`LIFECYCLE.md`](../../../convention/LIFECYCLE.md) and shares that
pipeline's shape with Cli, Grpc and Queue.

The component owns no server. A runtime receives the bytes and hands the
component a request; the component never binds a port or reads a socket.

---

## Hierarchy

| Subcomponent  | Holds                                                                                     |
| ------------- | ----------------------------------------------------------------------------------------- |
| `Message`     | the request, the response, and every value type they carry                                |
| `Routing`     | route data, collection, matching, dispatch, and the route stages                          |
| `Middleware`  | the contracts and the handlers of the other stages                                        |
| `Server`      | the request handler that runs the pipeline                                                |
| `Client`      | the outbound client, for a request this application sends                                 |
| `Struct`      | typed request and response data, validated at the boundary                                |
| `Throwable`   | the component's throwable contract and its exceptions                                     |
| `Application` | the HTTP application, its entry points, its component provider and its application config |

`Application` takes the shape that every protocol's application takes
([`APPLICATION.md`](../application/APPLICATION.md#the-protocol-application)).

`Message` and `Routing` each divide again. `Message` holds `Request`,
`Response`, `Header`, `Param`, `File`, `Stream` and `Uri`. `Routing` holds
`Data`, `Collection`, `Collector`, `Matcher`, `Dispatcher`, `Middleware`,
`Processor`, `Factory` and `Url`.

---

## Structure

The component is divided into areas. Each holds one concern, and the shape inside
each repeats.

| Area           | Holds                                                                         |
| -------------- | ----------------------------------------------------------------------------- |
| `Message/`     | the value types a request and a response are made of                          |
| `Routing/`     | the routes, and everything that turns a request into one                      |
| `Server/`      | the handler that runs a unit of work end to end                               |
| `Middleware/`  | one contract per stage that `Routing/` does not hold, and the handlers        |
| `Struct/`      | the declared shape of a request's input and a response's output               |
| `Client/`      | the outbound side: the framework making a request itself                      |
| `Application/` | the HTTP application, its entry points, its component provider and its config |

### `Message/`

One directory per value type, each holding its own contract and its class.

| Directory   | Holds                                                  |
| ----------- | ------------------------------------------------------ |
| `Message/`  | the contract every message implements                  |
| `Request/`  | the request, the server request, and the json variant  |
| `Response/` | the response, and one contract per kind of body        |
| `Header/`   | a header, its value, and the value's own components    |
| `Param/`    | a query or body parameter, and the collections of them |
| `File/`     | an uploaded file                                       |
| `Stream/`   | the body, as something read and written in parts       |
| `Uri/`      | the address, in parts                                  |

A request or response kind that the ecosystem already defines gets an adapter
beside the class, under a directory named for that ecosystem's interface, and a
factory that builds one from the other.

**A response has one contract per kind of body** — empty, html, json, redirect —
each extending the response contract. A caller returns the kind it means, and
the kind sets the status and the content type rather than the call site.

### `Routing/`

| Directory     | Holds                                                                              |
| ------------- | ---------------------------------------------------------------------------------- |
| `Data/`       | a route, and its parameters, as data                                               |
| `Collection/` | the routes, and the lookup a matcher uses                                          |
| `Collector/`  | reads the routes that an attribute declares, in a port that reads attributes       |
| `Matcher/`    | turns a request into a route, and resolves its casts                               |
| `Dispatcher/` | calls the route's handler                                                          |
| `Middleware/` | the contracts and the handlers of the route stages                                 |
| `Processor/`  | fills in what a declared route left out                                            |
| `Url/`        | builds a path from a route and its parameters                                      |
| `Controller/` | the base a port's controllers extend, where it has one                             |
| `Factory/`    | construction for a route and its parts                                             |
| `Marker/`     | the attributes that declare a route and its parts, in a port that reads attributes |

The collection and the collector are separate. A cached run loads the collection
and runs no collector, so a port that reads attributes has both. A port that reads none has
only the collection.

**The route stages are `RouteMatched`, `RouteNotMatched` and `RouteDispatched`.**
`Routing/Middleware/` holds their contracts and their handlers, in the same
`Contract/` and `Handler/` directories as the `Middleware/` area. The service
provider of `Routing` binds their handlers. A route lists its middleware, and
`RouteMatched` and `RouteDispatched` receive the route, so the stages in
`Middleware/` would make the subcomponents depend on each other.

### `Middleware/`

This area holds the other stages: `RequestReceived`, `ThrowableCaught`,
`SendingResponse` and `ResponseSent`. `Contract/` holds
**exactly one contract per stage**, named for the stage, and `Handler/` holds one
handler per stage that runs the middleware attached to it. The stages and their
names are in [`LIFECYCLE.md`](../../../convention/LIFECYCLE.md).

### `Server/`

| Directory     | Holds                                                                         |
| ------------- | ----------------------------------------------------------------------------- |
| `Handler/`    | the request handler, and the variant that answers with a throwable's response |
| `Delivery/`   | the response sender's contract, and the default sender where a port has one   |
| `Middleware/` | the middleware the component itself attaches                                  |
| `Collection/` | the response cookie collection, and its contract                              |
| `Data/`       | the server's config contract                                                  |

### `Struct/`

`Request/` and `Response/` each hold the structs a port ships, and `Contract/`
holds the one every struct implements. A struct is a closed set of fields, so a
port declares it as whatever its language uses for one.

### `Client/`

The outbound side is a **service component** in its own right, nested here: one
contract, adapters behind it, a config contract, and a log config contract for
the adapter that records a request instead of making it.

| Directory  | Holds                                             |
| ---------- | ------------------------------------------------- |
| `Manager/` | the client contract, and one class per adapter    |
| `Data/`    | the client's config, and the log adapter's config |

### Order

| In                          | The order is                                         |
| --------------------------- | ---------------------------------------------------- |
| the areas                   | as the table above lists them                        |
| a message's own directories | the contract, then request, response, then the parts |
| the response kinds          | the base, then empty, html, json, redirect           |
| the middleware contracts    | the stages, in the order the pipeline runs them      |
| the routing directories     | data, collection, collector, then what reads them    |

---

## Using it

### Configure it and point a runtime at it

The application's HTTP config declares the middleware scheduled at each stage,
one property per stage ([`APPLICATION.md`](../application/APPLICATION.md)). An entry point for
the runtime you deploy on receives the request and drives the component; you
point the runtime at that entry and the framework owns everything inward.

### Declare routes

Declare them in a **route provider** listed in the application's config, as a literal
list the build tool can read. In a port that reads attributes, you can also declare a
route on the controller method, and list the controller classes to scan
([`PROVIDERS.md`](../../../convention/PROVIDERS.md)).

A route states its path, the methods it answers, its name, and its handler.

### Write a handler

A handler receives the container and the route, and returns a response. It is a
typed callable, not a method the framework finds by name
([`HANDLERS.md`](../../../convention/HANDLERS.md)).

### Take parameters from the path

A dynamic route declares a parameter per path segment it captures: its name,
whether it is required, its default, and the constraint its value satisfies. The
framework casts the matched value to the declared type **before** the handler
runs, so the handler reads a typed value and never parses a string.

### Read the request

Read a parameter from the collection that matches its **source** — query, server,
cookie, attribute, parsed body or parsed JSON. They are separate because each
has a different trust level, and reading from the right one is how an application
states which it trusts.

Headers, uploaded files and the uri are each their own type with their own
collection. The body is a stream.

### Validate at the boundary

A **struct** turns untyped request data into a typed value. It declares the
fields it accepts, the rules each satisfies, and whether unexpected data is a
failure. Use one wherever a handler would otherwise read raw input.

### Build a response

Pick the response type for the body kind: empty, text, html, json or redirect.
Each sets the status and the content type its kind requires, so the caller states
intent instead of assembling headers. A factory builds them where a handler needs
the container to do it.

Headers and cookies are set through the response's own `with` forms, which return
a copy. Code that has no access to the response adds its cookie to the
[response cookie collection](#the-response-cookie-collection).

### Attach middleware

Middleware is scheduled **globally** in the config, per stage, or **per route**
on the route itself. Both run at the stage they are scheduled for, global first.

Warning: middleware is appended and never deduplicated. Scheduling the same class
twice at one stage runs it twice, and that is the application's bug to fix rather
than the framework's to hide.

### Refine a declared route

In a port that reads attributes, a declaration may be refined rather than repeated.
**Which modifiers reach the whole class is part of the contract**:

| Modifier   | Declared on                        | Applies to                                        |
| ---------- | ---------------------------------- | ------------------------------------------------- |
| path       | the class or a method              | every route in the class, or that method's routes |
| name       | the class or a method              | the same                                          |
| middleware | a method                           | that method's routes, and it repeats              |
| parameter  | a method, or one of its parameters | that method's routes                              |

A path or a name on the class is how a group of related routes shares its prefix
without each route restating it. Middleware and parameters do not reach the class,
so a group that shares middleware schedules it per route or globally in the
config.

### Generate a url

A named route generates its own url, with the parameters supplied. Generate a url
rather than writing a path literal, so a path change does not leave a stale link.
A static route supplies an empty parameter set rather than omitting the argument.

### Know when routes are collected

**Debug mode decides where the collection comes from.** With debug mode on, the
framework builds the collection from the route providers. With it off, it reads
the routing data, which a generated class supplies when one exists and which is
otherwise built from those same providers at boot.

So the cache is never required here either. What debug mode changes is whether a
generated class is consulted at all: with it on the providers are walked even
when a generated class exists, and with it off the generated class is used when
there is one.

Either way the collection is built **once**, on the first resolution of it, and
reused after that — a persistent runtime builds it once per process, not once per
unit of work. So a route that appears in development and not in production is a
generated class that was not regenerated.

A built-in command lists every registered route, which is how you confirm what
the collection actually holds.

### Cache a whole response

A response cache is middleware, and it needs **both** halves registered: the
`RequestReceived` side reads the cache and short-circuits, and the `ResponseSent`
side writes it. Registering only one half silently does nothing useful — the read
with no write never hits, and the write with no read never serves.

One entry answers every visitor, so a response that belongs to one visitor must
stay out of the cache. These rules decide, and each rule is one protected method
that an application overrides:

| Method                | Default                                                                                                                                                           |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `getCacheKey`         | the method, the scheme, the host with its port, the path, and the query                                                                                           |
| `isCacheableRequest`  | `GET` or `HEAD`, with no `Authorization` header and with empty cookie parameters                                                                                  |
| `isCacheableResponse` | a status below 400 that is not 206 or 304, with no `Set-Cookie` header, no `Vary` header, and no `no-store`, `no-cache` or `private` directive in `Cache-Control` |

- **`getCacheKey` returns a text with each part on a line of its own**, so two
  parts cannot run together and name the entry of another request. The
  middleware hashes the text for the name of the entry.
- **`HEAD` and `GET` have an entry each**, because a handler can answer `HEAD`
  with no body, and a `GET` must not receive that response.
- **The key holds the query as the request sent it**, because an application can
  read the order of the parameters.
- **The `Cache-Control` of the response decides too**, because the application
  has said there that the response is not for a shared cache. This cache cannot
  ask the application again, so it treats `no-cache` as `no-store`. It compares
  the name of each directive without regard to case, and `private="X-Name"` is
  a `private` directive.
- **A 206 or a 304 is never stored**, because it answers the `Range` or the
  `If-None-Match` of one request.
- **A request with `Range` or `If-None-Match` gets the whole stored response**,
  because a full 200 is a valid response to both.
- **A response with `Vary` is never stored**, because the key holds no request
  header. An application that stores one adds the header to the key.

**The write half never stores a response when the runtime sends a cookie that the response
does not hold.** One example is the cookie of a session that the runtime owns. The write
half reads the headers that the runtime has sent or is about to send, through the function
that the runtime has for it. The check is not part of `isCacheableResponse`, because the
read half calls that method too and would delete a good entry. This rule applies only in a
port whose runtime can send a cookie without the response.

**The write half stores only the response to a request that the read half passed
on.** When the read half does not serve a cacheable request, it adds the key to
the attributes of the request, as `valkyrja.http.responseCacheKey`, and it keeps
every other attribute. It does so in debug mode too. The write half makes the key
of the request that it receives, and it stores the response only when the
attribute holds the same key. No override changes this rule.

- A response of `RequestReceived`, a replay included, comes before the dispatch.
  The write half then receives the request that arrived, which holds no key.
- A `RequestReceived` middleware listed after the cache can change the host or
  the path. The two keys then differ, and the cache stores nothing.

**The read half serves only an entry that `isCacheableResponse` accepts.** It deletes
an entry that the method refuses, and an entry that it cannot read. The request then
goes on as if the cache held nothing. A stricter override then counts for the stored entries too.

**The cache comes after each `RequestReceived` middleware that changes or refuses a
request.** The cache reads the request that the earlier middleware returned, and a
replay answers at once. No later middleware of the stage runs then, and no stage of
the route runs. A check there refuses nobody. An application that checks a request
in a stage of the route keeps that request out of the cache with
`isCacheableRequest`.

**The key holds no attribute, no request header and no body.** A response that depends
on one goes to every visitor, such as a page in the language that a middleware put in an
attribute, or a `GET` route that answers from the body of the request. The application
adds the value to the key in `getCacheKey`. A response that names a request header in
`Vary` stays out of the cache.

**The cache sets no limit on the number of entries.** It deletes an expired entry only
when a request with the same key arrives, and any visitor can send a new query each time.
An application deletes the old entries on a schedule. It can also keep only the parameters
that it reads in `getCacheKey`, which keeps the number of entries lower.

**An entry has a lifetime of 1800 seconds by default.** An entry that is older has expired.
The read half deletes it, and the request goes on as if the cache held nothing. An
application that extends the middleware can set another lifetime, through a method or a
field of the middleware.

A replayed response has the `Age` header, with the seconds since the cache
stored it, because HTTP requires that header from a cache.

**An entry is JSON, so a response that JSON cannot hold is never stored.** That is
a response with bytes in its body or in a header that are not valid UTF-8, such as
an image or a compressed page. The write half never replaces such a byte. The client
receives the response unchanged, no part of an entry stays behind, and a failed write
reports no error.

**`NoCacheResponseMiddleware` sets a `Cache-Control` that holds `no-store`.** It runs
in the `SendingResponse` stage, which comes before the write half, so the cache does
not store the response of a route that lists it.

The cache directory and the debug flag come from a config contract. An
application that sets them implements that contract on its own config class,
which is why a component's config is split per concern rather than held in one
object. Each contract's shape is in
[`COMPONENT_CONFIG.md`](../../../convention/COMPONENT_CONFIG.md).

### Redirect a trailing slash

A middleware of the component redirects a path that ends with a slash, other than
`/`, to the path without its trailing slashes. **The client stays on the same
host.** These rules for the target keep it there:

- The target names no scheme and no host. It takes only the path, the query and the
  fragment from the uri of the request, where the uri has them.
- The target starts with exactly one slash, so several slashes at the start of the path
  become one. A client reads two slashes at the start as the start of a host.
- The path is percent-encoded, so a backslash becomes `%5C`. A browser reads a backslash
  as a slash. An escape in the path, such as `%20`, is not encoded again.

---

## The message value types

Every message type is **immutable**. A reader returns the value, and a `with`
form returns a copy that carries the change. The host object never mutates, so a
request handed to two stages cannot be changed by one of them for the other.
The naming rule is in [`METHOD_NAMING.md`](../../../convention/METHOD_NAMING.md).

| Type            | Is                                                       |
| --------------- | -------------------------------------------------------- |
| `Request`       | an outbound request: method, uri, headers, body          |
| `ServerRequest` | an inbound request: a request plus the server's own data |
| `Response`      | a status, headers and a body                             |
| `Uri`           | the parts of a uri, parsed                               |
| `Header`        | one header, with a parsed value                          |
| `Stream`        | the body, as a readable and writable sequence of bytes   |
| `UploadedFile`  | one uploaded file and its error state                    |

A **collection** type holds many of one thing: headers, uploaded files, and each
kind of parameter. A collection is a first-class immutable type, never a bare map
a caller reaches into.

**A parameter collection is typed by its source.** Query, server, cookie,
attribute, parsed body (the form) and parsed JSON each get their own collection, because
each has a different trust level and a different lifetime. A port does not merge
them into one bag.

**The query, the form, the cookies and the uploaded files map each name to a
list.** The WHATWG `application/x-www-form-urlencoded` parser reads a query
string or a form body as an ordered list of name and value pairs. RFC 7578 lets
several parts of a `multipart/form-data` body share one name, and RFC 6265 lets
a `Cookie` header repeat a name. A name is a literal string, so `filter[tag]`
names one parameter and is never a path into a tree.

Each of these list collections maps a name to the list of its values, in the order the
request sent them. The collection keeps the names in the order each name first
appears. A value that is empty stays in its list. The name order is this contract's
own rule, because the map of a language can promise no order.

Grouping by name drops the order between two names, so `a=1&b=2&a=3` cannot be
rebuilt from the collection. Read the query string from the uri when the exact
order matters.

**The server parameters, the attributes and parsed JSON map each name to one
value.** A JSON body is a tree, so parsed JSON keeps the nesting, and its `get`
returns a nested collection for an object or an array.

A JSON request parses its body when the media type of the `Content-Type` header is
`application/json`, in any case and with any parameter. It throws
`HttpRequestInvalidJsonBodyException` for a body that it cannot parse into a collection.
It does not parse an empty body, or a body with another media type, such as
`application/json-patch+json`.

| Body                                              | Message                                            |
| ------------------------------------------------- | -------------------------------------------------- |
| a text that is not valid JSON                     | `The body is not valid JSON`                       |
| valid JSON that is not an object and not an array | `The JSON body must be an object or an array`      |
| JSON that nests more than 512 levels              | `The JSON body must not nest more than 512 levels` |

Each object and each array is one level, and the outermost one is the first. A body of 512
levels is valid.

Each method answers for both kinds:

| Method                    | A name with a list                                     | A name with one value                                         |
| ------------------------- | ------------------------------------------------------ | ------------------------------------------------------------- |
| `get`                     | the first value                                        | the value                                                     |
| `getValues`               | every value, in order                                  | the elements of a JSON array, or else a list of the one value |
| `getAll`                  | each name with its list                                | each name with its value                                      |
| `getOnly`, `getAllExcept` | the names asked for, or the others, each with its list | the names asked for, or the others, each with its value       |
| `with`                    | a copy that holds only the lists you pass              | a copy that holds only the values you pass                    |
| `withAdded`               | a copy with your values appended to each name's list   | a copy with your values set, replacing a name it holds        |

`getValues` returns an empty list for a name the collection does not hold. A
parameter collection's `get` returns null for a missing name. The uploaded file collection's `get` throws for a missing name, because that `get` expects the file. A handler that treats a file as optional calls `has` first.

A JSON `null` and a missing name both give null from `get`, so `has` tells them
apart. `getValues` returns a list of one null for a JSON `null`.

**A struct field reads `get`.** A field that declares a list reads `getValues`. A list field therefore takes every value of a query name, and the elements of a JSON array. [One value or a list](#one-value-or-a-list) says how a field declares a list, and what a repeated name does to any other field.

**A port reads the raw source.** A runtime that parses the query, the form or
the cookies before the port sees them can drop a repeated name or rewrite a name.
A port builds each of those collections from the raw query string, the raw body and the raw `Cookie` header. This applies wherever the runtime gives access to the raw source.

**The minor version `0` of HTTP/2 and HTTP/3 is implied** (RFC 9110, section 2.5). A
server can report `HTTP/2.0` or `HTTP/3.0`, and each one is the same version as `HTTP/2`
or `HTTP/3`.

**A request takes only a version that exists.** The versions are 1.0, 1.1, 2 and 3. This
is a rule of the framework, because a handler reads the version as one of a fixed set.
Each factory method that reads a request from a server throws
`HttpMessageInvalidProtocolVersionException` for any other version, such as `HTTP/2.1`.
The exception extends the invalid argument base of Http Message.

**A client cannot send the method `ANY`.** `ANY` is a word for the routes, and it stands
for every method there. Each factory method that reads a request from a server throws
`HttpRequestInvalidMethodException` for `ANY`, as it does for an unknown method.

**The host of a full uri target replaces the `Host` header.** A client can send the whole
uri as the request target, as in `GET http://shop.example/cart`. RFC 9112, section 3.2.2,
requires the server to ignore the received `Host` header there, and to use the host of the
target. So `getHeaderLine("Host")` and `getUri()` name the same host for such a request.

- **The header holds the host of the target, and its port when the target has one.** It
  holds no user information (RFC 9112, section 3.2), and the uri holds none either. A port
  in the received header is gone with the rest of it. When the target has no port,
  `getUri().getPort()` gives 0, as for any uri without one.
- **A request with no `Host` header gets one from the target.**
- **A target that is only a path, or `*`, changes nothing.** The uri then takes its host from
  the `Host` header.
- **The scheme of the target does not count.** RFC 9112, section 3.3, takes it from the
  target, but a client can write `https` there over a plain connection. Valkyrja takes the
  scheme from the same source as for any other request.
- **A target with no path has the path `/`**, also when a query follows the host. An empty
  path of an `http` uri is equal to `/` (RFC 9110, section 4.2.3). That section excepts
  `OPTIONS`, but Valkyrja gives the path `/` there too. So `http://example.com?next=/admin`
  has the host `example.com`, the path `/` and the query `next=/admin`.

Each factory method that reads a request from a server applies this rule. A
`RequestReceived` middleware runs later, so it can still replace the host, such as with the
one that a trusted proxy forwards.

**A response does not send itself.** The server sends it, because only the server knows its
runtime ([`LIFECYCLE.md`](../../../convention/LIFECYCLE.md#the-delivery-contract)).

**A response type exists per body kind**: empty, text, html, json and redirect.
Each one sets the status and the content type its kind requires, so a caller
states the intent rather than assembling headers.

**`fromString` rejects an `http` or `https` text with no host.** RFC 9110, section 4.2,
requires `://` and a host that is not empty for an `http` or `https` URI.
`UriFactory.fromString` throws `HttpUriInvalidFromStringException` for a text such as
`https:/example.com`, with the message ``Invalid uri `{uri}` provided``, where `{uri}` is
that text. A browser reads `example.com` as the host there, so a port that takes it for a
path sends the client to another site.

**`fromString` reads a text with no scheme as a host.** `example.com/get` has the host
`example.com` and the path `/get`. A text that starts with a single `/` is a path, and a
text that starts with `//` has a host. A text that starts with `http:` or `https:` has a
scheme. A host can start with the same letters: `httpbin.org/get` has the host
`httpbin.org`, and `httpd:8080/get` has the host `httpd` and the port 8080.
RFC 3986 reads `example.com/get` as a relative path, and it reads `httpd` in
`httpd:8080/get` as a scheme, but a person who writes such a text means a host.

**`back` never redirects to another host.** The target is the `Referer`. It is `/` when
the header is missing, when it names a host other than the host of the request, and when
`fromString` rejects it. A client writes the header, so an invalid one is not an error of
the application.

**A JSON response reads its whole body.** `getBodyAsJson` and `withCallback` must give
the same result from any position of the stream, so code that reads the body first does
not change their result.

**A status code reports its class by the ranges of RFC 9110.** `isRedirect` is
true for 300 to 399. `isClientError` is true for 400 to 499, and
`isServerError` is true for 500 to 599. `isError` is true for both error
classes.

**A cookie that sets no attribute gets safe defaults.** The path is `/`,
`HttpOnly` is set, and `SameSite` is `Lax`. The header line encodes the name
and the value, so `/` becomes `%2F` and `=` becomes `%3D`.

**A space in a cookie value becomes `%20`, and never a plus sign.** A server that decodes
the value without the rules of a form keeps the plus sign, so `Jane Doe` would come back
as `Jane+Doe`. A plus sign in the value becomes `%2B`. This applies to the `Set-Cookie`
header of a response, and to the `Cookie` header that the HTTP client builds from the
cookie parameters. The client does not change a `Cookie` header that the request already
holds.

**The parser of the `Cookie` header decodes each percent escape in a value**, so `%20`
becomes a space and `%2B` becomes a plus sign. It reads a bare plus sign as a space,
because a client can still hold a cookie whose value was written with the rules of a form.

---

## The stream

The body is a stream in every port, and every port has these operations: read,
write, seek, tell, close, report its size, and report whether it is readable,
writable and seekable. `seek` takes a number of bytes from the start.

**What only one backing can give is not in the contract**, such as the handle behind the
stream, or the metadata of that handle. A port can have it on its own class.

Each of these backings satisfies it, and which one a port uses is a language fact:

| Backing             | Used where                                              |
| ------------------- | ------------------------------------------------------- |
| a native handle     | the language has a seekable, synchronous I/O type       |
| an in-memory buffer | the language's streams are asynchronous and cannot seek |

A buffer-backed stream satisfies every method for a message body. It cannot wrap
a file descriptor or a socket, so a port on that backing delivers a large file
through a response type that writes the file directly rather than through the
stream.

**A stream gives back every byte that it took.** An uploaded image, or an image in
a response, keeps each byte on its way through the stream.

In some languages, `read`, `getContents` and `write` take or give text that holds
characters and not bytes, so a byte that is not valid UTF-8 is lost. A port in such a
language adds these methods to the contract. They take and give the byte type of the
language. The comment on each method is the text in this table:

| Method       | Comment                                                                                                                           |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `getBytes`   | Get a copy of the bytes from the position to the end, and move the position to the end.                                           |
| `writeBytes` | Write a copy of the bytes to the place where `write` writes, move the position to their end, and get the number of bytes written. |

`getBytes` fails where `getContents` fails, and `writeBytes` fails where `write`
fails. Each text method reads or writes the same bytes as UTF-8.

A port whose `read`, `getContents` and `write` keep every byte already leaves both
methods out.

**The framework passes a body as bytes.** The entry point reads the request body as
bytes, the parser splits a multipart body as bytes, and the sender writes the
response body as bytes. An uploaded file moves to its target as bytes. A client
adapter sends and receives a body as bytes. The response cache reads the body as bytes,
and stores the response only when they are valid UTF-8.

### The limit of a request body

**An entry point that receives the request body itself holds it to a limit.** The body is
in memory before the application starts on the request. With no limit, one client can fill
the memory of the server.

`requestBodyLimit` in `HttpConfigContract` holds the limit in bytes, and `HttpConfig`
sets it to 8,388,608, which is 8 MiB. The setting is in the application config, because
an entry point receives that config and reads the body before a container of the request
exists.

**The entry point counts the bytes that arrive.** A body with no `Content-Length`, or
with a wrong one, meets the same limit. A body as large as the limit is accepted.

| The request                                                                                            | The entry point                            |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------ |
| has a `Content-Length` above the limit                                                                 | answers 413, and keeps no body             |
| passes the limit while the body arrives                                                                | answers 413, and keeps no more of the body |
| has a `multipart/form-data` body that cannot be parsed, such as one with no boundary in the media type | answers 400                                |
| ends because the client breaks off                                                                     | sends no answer, and builds no request     |

Each of these answers has an empty body. No middleware runs, because no request exists.

Warning: a client that is still sending can miss an answer where the server closes the
connection at once. So an entry point reads and discards the rest of a body that is too
large, before it closes the connection or uses it again. It can stop after a limit of time
or size, because a client can send without an end.

**A port has no `requestBodyLimit`, and the table does not apply to it, where the server
receives the body before the framework runs**, as a web server does for PHP. A limit in
the framework comes too late there, so the limit of the server holds. Warning:
`post_max_size` of PHP is not that limit. It stops the parsing of a larger form, and the
request still runs, with an empty form and no files.

---

## Routing

A **route** is an immutable data object. It holds its path, its name, the methods
it answers, its handler and its parameters. It also holds an optional request
struct type and an optional response struct type. It holds the middleware
scheduled at each stage that runs after a route is matched. It holds no policy a
caller sets per request.

The route pipeline is the same in every port:

1. The **route providers** give their routes. In a port that reads attributes, a
   **collector** also reads routes from the controller classes.
2. A **processor** turns a declared path into a matchable form, and compiles the
   pattern for a route that carries parameters.
3. A **collection** holds every route, indexed for lookup rather than scanned,
   and holds each one **as a function that returns it** rather than as the route
   itself.
4. A **matcher** resolves one request to one route, static routes first, then
   dynamic.
5. A **dispatcher** calls the matched route's handler and returns its response.

### The collection defers construction

**A collection holds a function that returns the route, not the route.** Reading a
key runs that function and returns what it produced.

A unit of work matches one route and ignores every other, so constructing all of
them to serve one is waste that scales with the route count. Deferring means a
large application pays only for the routes it actually reaches.

The collection does **not** memoize: each read invokes the function again rather
than replacing the entry with what it returned.

This is a cross-component rule: the listener collection in
[`EVENT.md`](../event/EVENT.md) holds its listeners the same way, for the same reason.

**A static match is attempted before a dynamic one.** A static path is a direct
lookup, and a dynamic path costs a pattern match, so the order is a performance
rule rather than a preference.

**The compiled pattern is a port-local form.** A port compiles the pattern for
the engine its language has, and the compiled form never crosses ports.

### A route with a placeholder matches only through its pattern

**A dynamic route whose path holds a placeholder matches only through its pattern.** The
declared path does not address the route. Take a route `/users/{id}` whose `id` takes
digits. A request for `/users/{id}` or `/users/%7Bid%7D` does not match the route. When
no other route matches, the response is 404 for every method.

A dynamic route whose path holds no placeholder has no pattern, so it matches by its
path.

### The collection lists its routes by name

**`getAll` takes a request method, and it holds each route of its result once,
with the route name as the key.** The method `ANY` asks for the routes of every
method. Two routes can share one path and answer different methods, and the result
for `ANY` holds both of them.

`getPaths` takes a request method too, and it gives each declared path with the name of
its route.

**`getAll` and `getPaths` filter by the method alone.** Each one covers the static and
the dynamic routes of the method. Only an operation that asks for one kind leaves the
other kind out. `getRegexes` is one: it gives each compiled pattern with the name of its
route, and only a dynamic route with a placeholder has a pattern.

---

## Parameters

A route parameter declares a name, whether it is required, a default, and the
constraint its value must satisfy. A port casts the matched value to the declared
type before the handler runs, so a handler receives a typed value and never
parses a string.

---

## The server

The **request handler** owns the pipeline. It declares `run` as the entry point a
runtime calls, and `handle` as the method that produces the response from the stages
before `SendingResponse`. The other steps, and the contract that a server adapter
implements to send the response, are in
[`LIFECYCLE.md`](../../../convention/LIFECYCLE.md#the-server-handler).

The handler sets the matched route on the container before it calls the route's
handler, so a route is reachable from the container as well as from the handler's
own parameter ([`HANDLERS.md`](../../../convention/HANDLERS.md)).

The handler also sets the response on the container when `handle` has produced it.
`send` sets the response again after `SendingResponse`, because that stage can
replace it and because `send` adds the collected cookies.

### The response cookie collection

Some code sets a cookie and has no access to the response, such as a session that lives
in a cookie. That code adds the cookie to the **response cookie collection**,
`ResponseCookieCollectionContract`:

| Method   | Does                                                                           |
| -------- | ------------------------------------------------------------------------------ |
| `add`    | adds a cookie, and replaces an earlier one with the same name, domain and path |
| `getAll` | returns every cookie in the collection                                         |

`add` changes the collection in place. The collections of a message never change in
place, so this one is in `Server/` and not in `Message/`.

**Each request has a collection of its own.** `handle` sets a new, empty one on the
container before the `RequestReceived` stage. A cookie of one visitor then never reaches
another one. No service provider binds the collection. A service that needs the collection
then fails to build in the container that the requests share. Code that runs before
`handle` finds no collection.

**`send` adds the cookies to the response after `SendingResponse`, and before it
delivers the response.** It adds each one once, as `withAddedCookie` does, and it keeps every
`Set-Cookie` header that the response has. The collected cookies come after those
headers. A client keeps the later one of two cookies with the same name, domain and
path, so the collected cookie wins.

The container, the client and `terminate` then all receive the response with the
cookies. `send` adds nothing when the container holds no collection, which happens when
a caller calls `send` without `handle`.

**`terminate` receives the cookies after a failed delivery too.** The handler keeps the
response to which `send` added them. When the `SendingResponse` stage itself failed,
`run` adds them to the response that `handle` returned. An entry that calls the steps
itself holds only the response that `handle` returned. When `send` throws, the entry
adds the cookies to that response before it calls `terminate`.

The response cache refuses a response with a `Set-Cookie` header, so it never stores a
response with a collected cookie.

The response has no collected cookie yet in the `SendingResponse` stage. Middleware of that
stage reads the cookies with `getAll`.

Warning: when the container holds a collection, never send a cookie through a function of
the runtime. An entry that sends only the response object loses that cookie.

Warning: a cookie that code adds in the `ResponseSent` stage reaches nobody, because the
client has the response already.

### An error that nothing else handled

**An entry whose process serves more than one request handles each error that no other part of
the framework handled.** Such an error can come from a step outside `handle`, such as the
delivery of the response. It can also come from `handle` in debug mode. One failed request
then never stops the server.

- **The entry logs the error.** By default it writes to the error log of the runtime, such as
  the standard error stream. It uses no service of the application there, because the container
  can be what failed. `WorkerApp`, and each other entry of this kind, logs in the step
  `logThrowable`. An application overrides the step to use its own logger.
- **An error after the delivery changes nothing for the client**, such as one in the
  `ResponseSent` stage. The entry logs it and keeps the response, also where the runtime still
  holds the response in a buffer.
- **The entry answers 500 when the delivery did not finish and no part of the response was
  sent.** The answer has an empty body. The entry first discards what the failed response had
  prepared, such as its status, its headers and its cookies.
- **The entry sends no second status when only a part of the response was sent.** It closes the
  connection or resets the stream, and it does not end the response in the normal way. The
  client then sees that the response is incomplete
  ([RFC 9112, section 8](https://www.rfc-editor.org/rfc/rfc9112#section-8)). On a runtime that
  gives no access to the connection, the entry logs the error and writes nothing more.
- **The server goes on with the next request.** A runtime can replace the worker that failed.

An entry can leave the log and the 500 to a runtime that does both. It then does not call
`logThrowable`.

The throwable handler of the process does not get this error, because the entry catches it
first. Debug mode then shows no error page, and the detail is in the log.

A body above the limit and a client that breaks off while it sends the body are no such
errors ([The limit of a request body](#the-limit-of-a-request-body)). The entry logs neither
one as an error.

---

## Structs

A **struct** is a typed boundary over request or response data. A request struct
declares the fields it accepts, the rules each one satisfies, and whether extra
data is a failure. A response struct declares what the application returns.

A struct is how an application gets a validated, typed value out of an untyped
request. Every port must have the struct subcomponent.

### One value or a list

**The struct decides whether a field holds one value or a list.** A field holds one value
by default, so a query or a form gives a list only where the application expects one. If a repeated name
became a list by itself, the client would decide the type: `?tag=a` would give a text, and
`?tag=a&tag=b` a list. A client could then hand a list to code that expects a text, by
accident or on purpose.

**A struct names its list fields in `getListFields`.** The method returns the name of each
field that holds a list. By default it returns an empty list, so each field takes one
value until a struct overrides the method. It is a protected step
([`EXTENSIBILITY.md`](../../../convention/EXTENSIBILITY.md)), and `RequestStructContract`
does not declare it, because only the struct itself reads it.

**A list field always gives a list**, also for one value. `getDataFromRequest` reads
`getValues` for it:

| The request holds                                 | A list field gets               |
| ------------------------------------------------- | ------------------------------- |
| a name with one or more values                    | every value, in order           |
| a JSON array                                      | its elements, in order          |
| an empty JSON array                               | an empty list                   |
| a JSON value that is not an array, such as `null` | a list of that one value        |
| no such name                                      | nothing: the data leaves it out |

**The data leaves out a list field that the request does not hold**, as it leaves out
any other missing field. An empty JSON array stays in the data as an empty list.

**Each other field takes one value, and the struct refuses a request with more.** A query
or a form can repeat a name. The struct throws `HttpStructRepeatedFieldException` for such
a name, and never drops a value without a report.

- **The source of the struct decides whether it makes the check.** A struct that reads the
  query or the parsed body makes it, because those collections map a name to a list of
  values. A struct that reads the parsed JSON never makes it. A name has one value there,
  which can be an array, and a validation rule checks the type of that value.
- **`getDataFromRequest` makes the check**, so it holds on a route without
  `RequestStructMiddleware` too. It calls the protected step `validateOneValue` once for
  each field that takes one value and that the request holds. The step takes the name of
  the field and the values of that name, and it throws when there is more than one.
- **An application overrides `validateOneValue` to accept the request.** The field then
  takes the first value.
- **The client gets a 400.** The exception extends `HttpResponseException` and carries the
  status `BAD_REQUEST`. The request handler answers it with that status, as it answers
  every `HttpResponseException`.
- **The message is `The field {name} takes one value.`** The name is the one that the
  struct declares.

`RequestStructMiddleware` reads the data with `getDataFromRequest` before the handler of
the route runs. It catches this exception, and answers with the status `BAD_REQUEST`. The
check comes after the check for extra data and before the validation rules, so no rule
judges a request that the struct refuses.

**The name of a field is the literal name in the request.** A form that sends `tags[]`
has a field with the name `tags[]`. The struct declares that name with its brackets,
`getListFields` returns it with them, and the data holds it under the same name. The
brackets alone do not declare a list, so the struct refuses a repeated `tags[]` that
`getListFields` does not name.

**`determineIfRequestContainsExtraData` compares names only.** A repeated name that the
struct declares is not extra data.

---

## Http does not depend on Cli

Http imports nothing from Cli. The command that lists the HTTP routes,
`http:list`, belongs to the bridge `Bifrost/Cli/Http`. That command boots a
fresh HTTP application to read the route collection
([`BIFROST.md`](../bifrost/BIFROST.md#clihttp)).

---

## Permitted variation

| Variation                                                               | Reason                                                                                                        |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| the stream's backing                                                    | the language has seekable synchronous I/O or not                                                              |
| the byte methods of the stream                                          | `read` and `write` of the language keep every byte or not                                                     |
| the compiled route pattern's form                                       | each regular-expression engine takes its own form                                                             |
| a standard-interface wrapper                                            | a port whose ecosystem has an HTTP message standard ships an adapter beside the native type                   |
| whether a default response sender exists                                | a runtime that passes a response object with each request has no output that a default can write to           |
| an `Attribute` routing subcomponent                                     | reading attributes is optional                                                                                |
| a `Collector` routing directory                                         | only a port that reads attributes needs one                                                                   |
| `requestBodyLimit`                                                      | the server receives the body before the framework runs, and holds the limit                                   |
| a nested view of the query, the form, the cookies or the uploaded files | a port whose ecosystem nests bracket names ships the view beside the flat collection                          |
| the names and values of a multipart body                                | a runtime that gives no raw multipart body cannot keep the literal names or every repeated value of the parts |

A port that ships a wrapper for its ecosystem's standard keeps it **beside** the
native type and never in place of it. The native type is what the framework
passes; the wrapper exists for a third-party library.

A nested view follows the same rule. A port can ship one for the query, the
form, the cookies and the uploaded files, which are the collections that map a
name to a list. The flat collection is what the framework passes, and the view
builds a tree from the bracket names for an application that wants one.

Nothing else varies.
