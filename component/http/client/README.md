# Http Client

Part of [Http](../README.md). Implements
[`HTTP.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/http/HTTP.md).

## Introduction

`ClientContract` sends a request this application makes. It takes a request and
returns a response, so the outbound side uses the same message value types the
inbound side uses.

```text
response = client.sendRequest(new Request(
    uri: new Uri(scheme: Scheme.HTTPS, host: "api.example.com", path: "/status"),
    method: RequestMethod.GET,
))

ok   = ! response.getStatusCode().isError()
body = response.getBody().getContents()
```

An **adapter** is the thing that sends. Each one implements `ClientContract`,
and each is registered under its own name, so an application resolves whichever
one it wants. `ClientContract` itself resolves to the adapter the client config
names.

| Adapter       | Does                                      |
| ------------- | ----------------------------------------- |
| `<Lib>Client` | sends over one library the port speaks to |
| `LogClient`   | records the request instead of sending it |
| `NullClient`  | nothing; every response is an empty one   |

Every port ships the log and null adapters. Which library adapter ships is the
port's own choice.

The log and null adapters stand in during development and in a test, so code
that depends on `ClientContract` runs with no network.

The component's README lists the client config and the log adapter's config
([Configuration](../README.md#the-client-config)).
