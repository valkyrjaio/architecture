# Http test vectors

This document defines the inputs that the Http vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

---

## A raw request

`http.message.request.factory.request-factory.from-raw-request` gives a request as a client sends it. The operation has no method of that name in a port. Each port builds the input that its own server gives, such as a request object or a map of server variables. The test then calls the factory method that the port has for that server, and it reads the server request that comes back.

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

A port whose factory reads server variables sets the variables that its server sets for that request. The test sets no variable that the server does not set.

---

## A stream mode

`input.mode` in a stream vector is a case name of the stream mode enum, such as `READ` or `WRITE_READ`. An absent `mode` leaves the stream at its default mode.

```json
{ "mode": "READ", "steps": [{ "call": "isReadable" }] }
```
