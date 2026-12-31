# Http test vectors

This document defines the inputs that the Http vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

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

| Case                | Read | Write | On open                                                           |
| ------------------- | ---- | ----- | ----------------------------------------------------------------- |
| `READ`              | yes  | no    | starts at the beginning, and fails if the resource is missing     |
| `READ_WRITE`        | yes  | yes   | starts at the beginning, and fails if the resource is missing     |
| `WRITE`             | no   | yes   | removes the content, and creates the resource if it is missing    |
| `WRITE_READ`        | yes  | yes   | the same as `WRITE`                                               |
| `WRITE_END`         | no   | yes   | creates the resource if it is missing. Each write goes to the end |
| `WRITE_READ_END`    | yes  | yes   | the same as `WRITE_END`                                           |
| `CREATE_WRITE`      | no   | yes   | creates the resource, and fails if it exists                      |
| `CREATE_WRITE_READ` | yes  | yes   | the same as `CREATE_WRITE`                                        |
| `WRITE_CREATE`      | no   | yes   | keeps the content, and creates the resource if it is missing      |
| `WRITE_READ_CREATE` | yes  | yes   | the same as `WRITE_CREATE`                                        |

An absent `mode` leaves the stream at the default mode of the port. That mode reads and writes, and it writes at the position of the stream, not at the end. The vectors test the read column, the write column and the writes that go to the end. They do not test what opening does, because a port can hold a stream in memory.

```json
{ "mode": "READ", "steps": [{ "call": "isReadable" }] }
```
