# Api test vectors

This file defines the inputs, the fixtures and the projections that the Api vectors use in addition
to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

## Objects

An object input is `{type, fields}`. `type` names a fixture class. The test constructs that fixture,
and sets each entry of `fields` as a public field of the same name.

```json
{ "object": { "type": "OrderFixture", "fields": { "id": 4821, "total": 1999 } } }
```

Warning: the mapping keys the data by the name of the object's type, so the name of the fixture class
is part of the expected value. [`README.md`](README.md) gives the rule: the short type name in
lowercase, with an `s` appended for many objects. So one `OrderFixture` sits under `orderfixture`,
and many sit under `orderfixtures`. Each port names its fixture classes exactly as the vectors name
them:

| `type`               | The fixture                                               |
| -------------------- | --------------------------------------------------------- |
| `OrderFixture`       | a plain object with public fields                         |
| `OrderLineFixture`   | a plain object with public fields                         |
| `EntityOrderFixture` | an entity of [`ORM.md`](../orm/ORM.md) with public fields |

A list of objects in an input is a list of these maps. A setter step that takes an object takes
`{"object": {type, fields}}` as its argument.

## Entities

An entity input is `{type, fields, unstored?}`. `unstored` lists the fields that the entity metadata
names as not stored. The test declares that metadata the way the port declares entity metadata.

```json
{
  "entity": {
    "type": "EntityOrderFixture",
    "fields": { "id": 4821, "draftNote": "check stock" },
    "unstored": ["draftNote"]
  }
}
```

## Objects in a result

An object in a result projects as the map of its public fields. An entity projects the same way.
A list of objects projects as a list of those maps.

## Throwables

A throwable input is `{type, message}`. The `type` is always `plain`: a throwable of the language that
carries no status code.

```json
{ "throwable": { "type": "plain", "message": "secret-diagnosis-7f3a" } }
```

The test raises the throwable in the test source file. `debug` in the input is the debug mode that
the test gives the manager.

## Leak checks

The message of a throwable input is a distinctive text, so a leak shows as a substring:

- `leaksText` is `true` when the serialized result contains the message of the throwable.
- `leaksTrace` is `true` when the serialized result contains the base name of the source file that
  raised the throwable.

For an envelope, the serialized result is the envelope as an array, serialized as JSON. For a
response, it is the response body.

## Setters

A setter vector runs `input.steps` on a new envelope or on new data, as `TEST_VECTORS.md` describes.
The result holds the fields after the last step. `returnsTheEnvelope` or `returnsTheData` is `true`
when the last step returned the object that the step was called on.

A step that sets a status code takes the int status. The test maps it to the port's own status code
type.

A step that sets a status takes the text of the status. The test maps `success` to `Status.SUCCESS` and
`error` to `Status.ERROR`, as the examples in [`README.md`](README.md) show them. Any other text is a
status that the application adds. A status in a result is its text.

## Status codes

A status code is an int in every input and every result.

## Responses

A response projects as `{status, headers, body}`. `status` is the int status. `headers` maps each
lowercase header name to its list of values. `body` is the response body parsed as JSON.

The parser keeps the kind of each JSON value. A JSON object becomes a map and a JSON array becomes
a list. An empty object projects as the text `{}`, and an empty array projects as the text `[]`,
because the harness compares an empty map and an empty list as equal. For a body that holds the
string `{}` or `[]` itself, the test throws a `VectorFailure`.

The comparison of a body does not read the order of the members, the whitespace or the escaping.
`envelopeKeys` checks the order of the envelope's parts, as [The middleware](#the-middleware) says.

## The middleware

The middleware vector takes `{response, throwable}`. `response` is `{status, headers}`, and
`headers` is a list of `{name, values}`. The test builds a response from it and calls the
middleware with a request, that response, the throwable, and a handler double. The handler double
returns the response it receives.

The result reads the returned response and its body, which the test parses as
[Responses](#responses) says:

- `envelopeKeys` is the list of the top-level keys of the body, in the order that the text of the
  body writes them. The test reads the order from that text where the parsed map keeps none.
- `envelopeStatus`, `envelopeStatusCode`, `envelopeMessage`, `envelopeErrors` and
  `envelopeWarnings` are those parts of the body.
- `dataKeys` is the list of the keys of the body data.

## The trace code

`traceCodeIsTheThrowableTraceCode` is `true` when the body data holds a `traceCode` equal to the
trace code that the port's Throwable component derives from the same throwable
([`THROWABLE.md`](../throwable/THROWABLE.md)).

## The publishers

The publishers vector gives one binding key in `input.key`. The result is `true` when the
publishers of the service provider hold that key.
