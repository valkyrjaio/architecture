# Orm test vectors

This file defines the test machinery that the Orm vectors use and that
[`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md) does not define.

---

## Adapters

| File                      | Key in the file      | Required in every port |
| ------------------------- | -------------------- | ---------------------- |
| `data.orm-mysql-config.*` | `"adapter": "mysql"` | no                     |
| `data.orm-pgsql-config.*` | `"adapter": "pgsql"` | no                     |
| every other file          | none                 | yes                    |

No vector connects to a database. The manager vectors run on the null manager,
and the repository vectors run on a recording manager.

---

## Enum inputs

An enum input is the case name, and the result of an enum `value` vector is the
text of that case. A `format` is a case name of the date format vocabulary, in
the input and in the result. No vector holds the text of a date format, because
each language spells one differently.

---

## Entities

A file in `fixtures/entity/` describes an application entity:

```json
{
  "contracts": ["dated"],
  "properties": [{ "name": "id", "type": "int|null", "default": null }]
}
```

- `contracts` lists the entity contracts that the class opts into: `dated` or
  `softDelete`.
- `properties` lists the properties in order. A property with no `default` has
  no value until the test sets one.

Each port writes one fixture class for each file. The label of an entity is the
file name without `.json`, such as `dated-post`.

An entity case builds its entity from these keys:

| Key        | Is                                                                                     |
| ---------- | -------------------------------------------------------------------------------------- |
| `entity`   | the fixture file of the entity. In a registry vector, its label                        |
| `metadata` | the metadata that the test registers for the entity before it builds the entity        |
| `read`     | the record as the store returned it. It holds no relationship and no unstored property |
| `set`      | the properties that the application assigns after the read                             |
| `args`     | the arguments of the call                                                              |

With no `read`, the test makes a new entity. A property that `set` gives its
read value is not a change.

---

## Metadata

A metadata input is a map of the constructor arguments:

```json
{
  "table": "posts",
  "idField": "id",
  "repository": "repository",
  "relationships": ["author"],
  "unstored": ["editorNote"],
  "dated": { "format": "DEFAULT", "dateCreatedField": "created_at", "dateModifiedField": "updated_at" },
  "softDelete": { "format": "DEFAULT", "dateDeletedField": "deleted_at" }
}
```

An absent key leaves the argument at its default. `repository` is the label of a
repository class. `repository` names the class that the component ships, and
`featured-post-repository` names a subclass that the test declares.

A `registry` or `registered` input maps an entity label to a metadata input. The
test registers each entry before the call.

`registry.entity-metadata-registry.with-entity` takes these keys:

- `add` holds the label and the metadata that the call adds.
- `check` lists the labels that `newHas` and `originalHas` report.

---

## Query parts

| Part        | Input                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------ |
| a value     | `name` and `value`                                                                         |
| a condition | `class`, `value`, and an optional `comparison` and `type`                                  |
| a group     | `class`, and the conditions in `where`                                                     |
| a join      | `class`, `table`, `column`, `joinColumn`, `comparison`, `operator`, and an optional `type` |
| an order    | `field`, and an optional `order`                                                           |

`class` names the class of the part, such as `AndWhere`, `OrWhereGroup` or
`LeftJoin`. A file whose operation names the class leaves the key out. An absent
key leaves the argument at its default.

A subquery is a value that holds a builder. `kind` names the builder, and
`select` is the only kind. The other keys are the keys of a builder input:

```json
{
  "name": "author_id",
  "value": {
    "builder": { "kind": "select", "table": "authors", "chain": [{ "call": "withColumns", "args": ["id"] }] }
  }
}
```

---

## Builders

A builder input holds `table`, `chain`, and an optional `base` and `render`:

1. The test makes a builder for `table`.
2. The test applies the calls in `base`. The result is the base builder.
3. The test applies the calls in `chain` to the base builder. Each call runs on
   the result of the call before it.
4. The test renders the result of `chain`. With `"render": "base"`, it renders
   the base builder instead.

A query part in `args` uses the input of its kind above.

A factory vector makes the builder through the factory. Where the input holds
`set`, the test passes those values to `withSet`, then renders the builder.

---

## The recording manager

A repository vector runs on a manager that the test writes. The manager behaves
as the null manager, with these differences:

- It records the text of each statement that the repository prepares.
- It records the name of each value that the repository binds.
- `lastInsertId` returns the string `"1"`.
- With `"manager": { "execute": false }`, each statement reports a failed
  `execute` and no error.

`createQueryBuilder` returns the component's own SQL builder factory. The test
gives the repository this manager, the entity class, and a registry that holds
the `registry` input.

The projection holds these fields:

| Field        | Is                                                                      |
| ------------ | ----------------------------------------------------------------------- |
| `result`     | the records that a read returns, each as a map of its stored properties |
| `statements` | the text of each prepared statement, in order                           |
| `bound`      | the name of each bound value, sorted                                    |
| `changed`    | the properties whose value differs after the call, in fixture order     |
| `datesEqual` | whether the created field and the modified field hold the same value    |
| `id`         | the identifier of the record after the call                             |

`create-repository` gives the label of the class of the repository that the
manager returns.

---

## The null statement

`column` is the position of a column, and the first column is 0. The test passes
it to `fetchColumn` or `getColumnMeta`. `value` is a value, as the query parts
define it.
