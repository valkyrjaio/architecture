# Http test vectors

This document defines the inputs that the Http vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

---

## The server variables

Five operations read a request from server variables. The server variables are a plain map from the name of a variable to its text, such as `REQUEST_URI`. The marshal of every port takes this map, whatever the server of the port gives. The test passes the map as it is, and it needs no server.

| Operation                                                                         | Input                  |
| --------------------------------------------------------------------------------- | ---------------------- |
| `http.message.header.factory.header-factory.marshal-headers`                      | the map itself         |
| `http.message.uri.factory.marshal-uri-factory.marshal-request-uri`                | the map itself         |
| `http.message.request.factory.request-factory.from-globals`                       | `server`               |
| `http.message.uri.factory.marshal-uri-factory.marshal-host-and-port-from-headers` | `server` and `headers` |
| `http.message.uri.factory.marshal-uri-factory.marshal-uri-from-server`            | `server` and `headers` |

`server` holds the map. `headers` is a map from the name of a header to its value.

```json
{
  "server": { "SERVER_NAME": "example.com", "REQUEST_URI": "/path" },
  "headers": { "X-Forwarded-Proto": "https" }
}
```

The same map gives the same request in every port. The raw request below covers the other end: it starts from the request of the port's own server.

---

## A raw request

The operation `http.message.request.factory.request-factory.from-raw-request` gives a request as a client sends it. The operation stands for the factory method that reads the request of the port's own server, because each port names that method after its server. It is never the method that makes a JSON request. The test builds the input of that method from the raw request, and it reads the server request that comes back.

| Key        | Is                                                              |
| ---------- | --------------------------------------------------------------- |
| `method`   | the method of the request line                                  |
| `target`   | the request target of the request line                          |
| `protocol` | the HTTP version of the request, such as `HTTP/1.1` or `HTTP/2` |
| `secure`   | `true` when the connection uses TLS                             |
| `headers`  | a list of a name and a value for each header, in order          |

```json
{
  "method": "GET",
  "target": "/users/42?page=2",
  "protocol": "HTTP/1.1",
  "secure": false,
  "headers": [["Host", "example.com"]]
}
```

The result gives `protocol` as the version alone, so `HTTP/1.1` gives `1.1`.

A port whose factory reads server variables sets these, and no other:

| Variable                           | From                                                    |
| ---------------------------------- | ------------------------------------------------------- |
| `REQUEST_METHOD`                   | `method`                                                |
| `REQUEST_URI`                      | `target`                                                |
| `QUERY_STRING`                     | the part of `target` after the first `?`, or empty text |
| `SERVER_PROTOCOL`                  | `protocol`                                              |
| `HTTPS`                            | `on` when `secure` is `true`. It is absent otherwise    |
| `CONTENT_TYPE` or `CONTENT_LENGTH` | the header of that name                                 |
| `HTTP_` and the name of the header | each other header, in upper case, with `_` for each `-` |

---

## A stream mode

`input.mode` in a stream vector is one of the case names in this table. The mode sets
what a caller can do, and what opening the stream does:

| Case                | Text | Read | Write | On open                                                           |
| ------------------- | ---- | ---- | ----- | ----------------------------------------------------------------- |
| `READ`              | `r`  | yes  | no    | starts at the beginning, and fails if the resource is missing     |
| `READ_WRITE`        | `r+` | yes  | yes   | starts at the beginning, and fails if the resource is missing     |
| `WRITE`             | `w`  | no   | yes   | removes the content, and creates the resource if it is missing    |
| `WRITE_READ`        | `w+` | yes  | yes   | the same as `WRITE`                                               |
| `WRITE_END`         | `a`  | no   | yes   | creates the resource if it is missing. Each write goes to the end |
| `WRITE_READ_END`    | `a+` | yes  | yes   | the same as `WRITE_END`                                           |
| `CREATE_WRITE`      | `x`  | no   | yes   | creates the resource, and fails if it exists                      |
| `CREATE_WRITE_READ` | `x+` | yes  | yes   | the same as `CREATE_WRITE`                                        |
| `WRITE_CREATE`      | `c`  | no   | yes   | keeps the content, and creates the resource if it is missing      |
| `WRITE_READ_CREATE` | `c+` | yes  | yes   | the same as `WRITE_CREATE`                                        |

The operations `is-mode-readable` and `is-mode-writeable` of the stream factory take the mode as text. The text is the one in the table, and it can also hold a flag that changes neither answer, such as the `b` in `rb`. A text with no mode in it is not readable and not writeable. A `+` on its own is both.

An absent `mode` leaves the stream at the default mode of the port. That mode reads and writes, and it writes at the position of the stream, not at the end. The vectors test the read column, the write column and the writes that go to the end. They do not test what opening does, because a port can hold a stream in memory.

```json
{ "mode": "READ", "steps": [{ "call": "isReadable" }] }
```

---

## The application

The `http.application.*` vectors use the inputs, the fixture and the test doubles that the Application component defines ([`VECTORS.md`](../application/VECTORS.md)).
