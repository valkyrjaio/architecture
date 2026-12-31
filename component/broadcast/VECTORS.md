# Broadcast test vectors

This file defines the inputs, the test doubles and the projections that the Broadcast vectors use
in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

## The message input

A message input is a map of the four parts. The test constructs the port's own message from the map.

```json
{
  "channel": "orders.4821",
  "event": "order.shipped",
  "message": "Your order has shipped.",
  "data": { "orderId": 4821 }
}
```

A message in a result projects as the same four parts.

## The with forms

A `with` operation takes `{message, args}`. The test constructs the message from `message`, and
calls the `with` operation on it with `args`. The result holds the four parts of the copy.

`originalUnchanged` is `true` when the message that the call was made on still holds every part
that it held before the call.

```json
{
  "message": { "channel": "orders.4821", "event": "order.shipped", "message": "Shipped.", "data": {} },
  "args": ["user.17"]
}
```

## Log probes

The log adapter writes to an in-memory logger, as [`LOG.md`](../log/LOG.md) describes. The case
lists strings in `input.probes`. The result maps each probe to `true` when a record holds the
probe, and to `false` when no record holds it.

A record holds a probe when the record message contains the probe, or when a string value at any
depth of the record context contains the probe. The comparison is case-sensitive.

```json
{
  "message": { "channel": "orders.4821", "event": "order.shipped", "message": "Shipped.", "data": {} },
  "probes": ["orders.4821", "order.shipped"]
}
```

## Adapter scoping

A file with an `adapter` key applies only to a port that declares that adapter. The Pusher adapter
and the Pusher config files carry `"adapter": "pusher"`. The encrypting Pusher adapter file carries
`"adapter": "crypt-pusher"`, because a port can ship the Pusher adapter without it. The null and
log files carry no key, because every port ships those adapters.

## The client double

The test gives a Pusher adapter a client double instead of a live service client. The input names
the double in `client`:

| `client`    | The double                                                                         |
| ----------- | ---------------------------------------------------------------------------------- |
| `recording` | keeps each trigger call as a channel, an event and a payload, and returns normally |
| `failing`   | throws on each trigger call                                                        |

The result reads the recorded calls:

- `triggers` is the number of trigger calls.
- `channel` and `event` are the channel and the event of the first trigger call.
- `payloadHoldsMessageText` is `true` when the payload of the first trigger call contains the
  message part as text.
- `payloadHoldsDataText` is `true` when that payload contains a data value as text.

A payload that is not a string is read as its JSON text.

## The crypt double

The encrypting adapter takes a crypt as well. The input names the crypt in `crypt`:

| `crypt`   | The crypt                                                                                |
| --------- | ---------------------------------------------------------------------------------------- |
| `working` | the port's own crypt from [`CRYPT.md`](../crypt/CRYPT.md), with a key the test generates |
| `failing` | a crypt that throws on every encrypt operation: a string, a list or map, and an object   |

```json
{
  "client": "recording",
  "crypt": "working",
  "message": { "channel": "orders.4821", "event": "order.shipped", "message": "Shipped.", "data": {} }
}
```

## Class names in a config

A config value that names an adapter is the short name that [`README.md`](README.md) uses, such as
`NullBroadcaster`. A value that names the default logger is `LoggerContract`, the short name that
[Log](../log/README.md) uses. The test maps the short name to the port's own class or binding key, in
the input and in the result.

## The publishers

The publishers vector gives one binding key in `input.key`. The result is `true` when the
publishers of the service provider hold that key. The cases name only the bindings that every port
ships.
