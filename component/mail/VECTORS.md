# Mail test vectors

This document defines the input shapes, the test doubles and the projections that the Mail vectors
use beyond [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

## Recipient and attachment

A recipient input is `{email, name?}`. An attachment input is `{path, name?}`. When `name` is
absent, the test calls the constructor with the address or the path alone.

```json
{ "email": "ada@example.com", "name": "Ada Lovelace" }
```

A recipient projects to `{email, name, hasName}`, and an attachment projects to
`{path, name, hasName}`. The test reads each field through the getter
that the field names. An unset value is the exception.

## Unset values

A name or a plain body that is not set projects to `null`. The test reads the value only when
`hasName` or `hasPlainBody` gives `true`. The vectors assert nothing about what the getter returns
for a value that is not set.

## Message

A message input is a map with these keys:

| Key                   | Is                          | Required |
| --------------------- | --------------------------- | -------- |
| `from`                | a recipient input           | yes      |
| `subject`             | a string                    | yes      |
| `body`                | a string                    | yes      |
| `recipients`          | a list of recipient inputs  | no       |
| `replyToRecipients`   | a list of recipient inputs  | no       |
| `copyRecipients`      | a list of recipient inputs  | no       |
| `blindCopyRecipients` | a list of recipient inputs  | no       |
| `attachments`         | a list of attachment inputs | no       |
| `isHtml`              | a boolean                   | no       |
| `plainBody`           | a string                    | no       |

The test builds the message in this order:

1. Construct the message from `from`, `subject` and `body`.
2. Call the added form once for each item, set by set, in the order of the table.
3. Call `withIsHtml` with `isHtml`, when the key is present.
4. Call `withPlainBody` with `plainBody`, when the key is present.

```json
{
  "from": { "email": "orders@example.com", "name": "Orders" },
  "subject": "Order 4821 shipped",
  "body": "<p>Your order is on its way.</p>",
  "recipients": [{ "email": "ada@example.com" }],
  "isHtml": true
}
```

A message projects to a map with one field for each key in the table, plus `hasPlainBody`.
A name and a plain body that are not set project as [Unset values](#unset-values) says. A
recipient set and the attachments project to lists in the order added.

## With forms

The input of a `with` operation names the object and the arguments of the call:

```json
{ "message": { "from": { "email": "orders@example.com" }, "subject": "s", "body": "b" }, "args": [] }
```

The object key is `recipient`, `attachment` or `message`. An argument that is a recipient or an
attachment is a recipient input or an attachment input. An empty `args` calls the form with no
argument.

The result is the projection of the copy that the call returns, plus `originalUnchanged`.
`originalUnchanged` is `true` when the object that the call was made on still projects to the same
values as before the call.

## Class names in a config

A config value that names an adapter is the short name that [`README.md`](README.md) uses, such as
`LogMailer`. A value that names the default logger is `LoggerContract`, the short name that
[`LOG.md`](../log/LOG.md) uses. The test maps the short name to the port's own class or binding key, in
the input and in the result.

## Probes

A log adapter case writes to the in-memory logger that [`LOG.md`](../log/LOG.md) defines. The
input holds the message and a list of probe strings:

```json
{ "message": { "from": { "email": "orders@example.com" }, "subject": "s", "body": "b" }, "probes": ["orders@example.com"] }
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
{ "key": "LogMailer" }
```

## Adapter scope

A file with the top-level key `adapter` applies only to a port that lists that adapter for Mail in
its manifest. The names are `mailgun` and `php-mailer`. The null and the log adapter take no key,
because every port ships both.
