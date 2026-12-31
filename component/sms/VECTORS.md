# Sms test vectors

This document defines the input shapes, the test doubles and the projections that the Sms vectors
use beyond [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

## Message

A message input is `{to, from, text, isUnicode}`. The test calls the constructor with all four
values.

```json
{ "to": "+15555550123", "from": "+15555550100", "text": "Your order has shipped.", "isUnicode": false }
```

A message projects to `{to, from, text, isUnicode}`. The test reads each field through the getter
that the field names.

## With forms

The input of a `with` operation names the message and the arguments of the call:

```json
{ "message": { "to": "+15555550123", "from": "+15555550100", "text": "t", "isUnicode": false }, "args": ["ACME"] }
```

The result is the projection of the copy that the call returns, plus `originalUnchanged`.
`originalUnchanged` is `true` when the message that the call was made on still projects to the
same values as before the call.

## Class names in a config

A config value that names an adapter or a binding is the short name that the README uses, such as
`LogMessenger` or `LoggerContract`. The test maps the short name to the port's own class or binding key, in the input and in
the result.

## Probes

A log adapter case writes to the in-memory logger that [`LOG.md`](../log/LOG.md) defines. The
input holds the message and a list of probe strings:

```json
{ "message": { "to": "+15555550123", "from": "ACME", "text": "t", "isUnicode": false }, "probes": ["ACME"] }
```

A record holds a probe when the record message, or a string value at any depth of the record
context, contains the probe. The match is a case-sensitive substring match. The result maps each
probe to `true` when at least one record holds the probe, and to `false` when no record holds it.
The vectors assert no record format and no severity.

## The publishers

A component provider vector takes an empty input. The result is the list of the class short names
of the providers that the method returns, in order.

The publishers vector gives one binding key in `input.key`, as a short name. The result is `true`
when the publishers of the service provider hold that key. The cases name only the bindings that
every port ships.

```json
{ "key": "LogMessenger" }
```

## Adapter scope

A file with the top-level key `adapter` applies only to a port that lists that adapter for Sms in
its manifest. The name is `vonage`. The null and the log adapter take no key, because every port
ships both.
