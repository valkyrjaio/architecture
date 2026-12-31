# Orm test vectors

This file defines the test machinery that the Orm vectors use and that
[`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md) does not define.

---

## Adapters

| File                      | Key in the file      | Required in every port |
| ------------------------- | -------------------- | ---------------------- |
| `data.orm-mysql-config.*` | `"adapter": "mysql"` | no                     |
| `data.orm-pgsql-config.*` | `"adapter": "pgsql"` | no                     |
| `mysql.*`                 | `"adapter": "mysql"` | no                     |
| `pgsql.*`                 | `"adapter": "pgsql"` | no                     |
| `sqlite.*`                | none                 | yes                    |
| every other file          | none                 | yes                    |

A repository vector, a query builder vector and the transaction vector run on a
database. See [The database](#the-database). No vector states the text of a statement.

---

## The database

**Each database has its own files.** The first segment of the operation after the
component names the database, and the rest names the operation. So
`orm.mysql.repository.repository.create` tests the `create` of the repository on MySQL.
The files of one database hold what that database does, so a case that only some of
them run is in their files alone.

| Files      | The test runs them on                                                                       |
| ---------- | ------------------------------------------------------------------------------------------- |
| `mysql.*`  | a MySQL server, 8.0.16 or later, with its default settings, through the MySQL manager       |
| `pgsql.*`  | a PostgreSQL server, 12 or later, with its default settings, through the PostgreSQL manager |
| `sqlite.*` | SQLite 3.39 or later in memory, in the test process                                         |

Every port runs the SQLite files, because they need no server. A port adds the SQLite
driver as a test dependency only. A port that ships no SQLite manager writes a small one
in its test tree, and `lastInsertId` of that manager gives the identifier as text.

The test starts each case with an empty database.

`rows` maps a table to its rows before the call, or it names a file in
`fixtures/rows/` that holds the same map. The test creates each table that `rows`
names, and it adds the rows. `fixtures/tables.json` gives the columns of every
table, in order:

| Column type | Is                                              | MySQL                            | PostgreSQL           | SQLite                |
| ----------- | ----------------------------------------------- | -------------------------------- | -------------------- | --------------------- |
| `id`        | an integer primary key that the store generates | `INT AUTO_INCREMENT PRIMARY KEY` | `SERIAL PRIMARY KEY` | `INTEGER PRIMARY KEY` |
| `int`       | an integer, or null                             | `INT`                            | `INTEGER`            | `INTEGER`             |
| `string`    | a text, or null                                 | `VARCHAR(255)`                   | `VARCHAR(255)`       | `TEXT`                |

No table has another constraint. PostgreSQL does not count the identifiers of the rows
that the test adds. The test there sets the sequence of each `id` column, so that the
next identifier is one more than the highest one in the table, or 1 for an empty table.

A result compares in these ways:

- **A list of rows compares in any order, and each row counts.** Two equal rows are
  two rows. The order counts only when the `chain` of the builder in the case has an order
  part. The test marks every other list of rows, and each list that a table holds, with
  `anyOrder`.
- **`{ "isSet": true }` stands for a value that the clock gives.** The projection writes
  it in a column that `dateCreatedField`, `dateModifiedField` or `dateDeletedField` of the
  case names. It does so when the value is not null, is not empty, and stands nowhere in
  the input. The harness then compares it like any other value.
- **`rows` in `expect` lists the rows of a table after the call.** The test reads
  each table that `expect` names, with its own statement. It compares every column.

No vector covers the stored form of a boolean, a date or a decimal.

---

## Enum inputs

An enum input is the case name. A `format` is a case name of the date format vocabulary, in
the input and in the result. No vector holds the text of a date format.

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
- `type` is `int`, `string` or `any`, and `|null` means that the property can hold
  null. `any` holds a value of every type. A port spells each type its own way.

Each port writes one fixture class for each file. The label of an entity is the
file name without `.json`, such as `dated-post`.

An entity case builds its entity from these keys:

| Key        | Is                                                                                                            |
| ---------- | ------------------------------------------------------------------------------------------------------------- |
| `entity`   | the fixture file of the entity. In a registry vector, its label                                               |
| `metadata` | the metadata that the test registers for the entity before it builds the entity                               |
| `read`     | the record as the store returned it. It holds no relationship and no unstored property                        |
| `create`   | the properties of a new record that the test writes with the `create` operation. It takes the place of `read` |
| `writes`   | the writes that the test runs on the object before it assigns `set`                                           |
| `set`      | the properties that the application assigns after the read, the create or the writes                          |
| `args`     | the arguments of the call                                                                                     |

With no `read` and no `create`, the test makes a new entity.

Each entry in `writes` names an operation of the repository in `call`, and it can hold
a `set` of its own. The test assigns that `set`, and it then passes the same object to
the operation:

```json
{ "writes": [{ "call": "update", "set": { "title": "Changed" } }], "set": { "title": "Second" } }
```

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
| a condition | `class`, `value`, and an optional `comparison`                                             |
| a group     | `class`, and the conditions in `where`                                                     |
| a join      | `class`, `table`, `column`, `joinColumn`, `comparison`, `operator`, and an optional `type` |
| an order    | `field` and `order`                                                                        |

`class` names the class of the part, such as `AndWhere`, `OrWhereGroup` or
`LeftJoin`. An absent key leaves the argument at its default.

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

## A builder

`to-string` stands for the method that gives the text of the statement. Each port names
it after its own runtime.

A builder input holds `rows`, `table`, `chain`, and an optional `base`, `render`
and `bind`:

1. The test makes a builder for `table`.
2. The test applies the calls in `base`. The result is the base builder.
3. The test applies the calls in `chain` to the base builder. Each call runs on
   the result of the call before it.
4. The test renders the result of `chain`. With `"render": "base"`, it renders
   the base builder instead.
5. The test prepares the text through the manager, binds each value in `bind`, and
   runs the statement.

`bind` lists the values that the statement needs, each as a value input. An absent
`bind` binds nothing. A value that holds a list binds one value for each item, under
the name and the index, such as `id0` and `id1`. The test makes a value object from
each entry in `bind`, and it passes that object to `bindValue`. A value object with the
same name as the one in the condition gives the same parameter.

A select gives the rows that the statement returns, each as a map of column to
value. The key is the name of the column without its table, so `stories.title` gives
`title`. Every other builder gives `rows`, the tables after the statement ran.

A factory vector makes the builder through the factory, then follows the same
steps.

```json
{
  "rows": { "fixture": "rows/stories.json" },
  "table": "stories",
  "chain": [
    { "call": "withColumns", "args": ["id"] },
    { "call": "withWhere", "args": [{ "class": "Where", "value": { "name": "status", "value": "published" } }] }
  ],
  "bind": [{ "name": "status", "value": "published" }]
}
```

---

## A repository

The test gives the repository a manager over [the database](#the-database), the
entity class, and a registry that holds the `registry` input. A read passes `args`
to the call. A write passes the record that `read` and `set` build. `read` can be
older than the row in `rows`, because another process changed the row after the
read. After a `create`, the call uses the same object.

A read can hold `create` and `set` too. The test then writes the record that `create`
gives, assigns `set` to the same object, and writes that object with `update`. The
read comes last.

| Field    | Is                                                                                |
| -------- | --------------------------------------------------------------------------------- |
| `result` | what a read returns. Each record is the map that `asStorableArray` gives          |
| `rows`   | the tables after the call                                                         |
| `record` | the listed properties of the record after the call, as the application reads them |

---

## A transaction

`manager.manager.ensure-transaction` of each database runs on the manager over
[the database](#the-database). The test runs `steps` in order on one manager. The
test ignores what a step returns. The call `add` is not an operation of the manager. It
takes a map of table to rows, and the test adds those rows with a statement of its own on
the same connection. `rows` in `expect` then gives the tables after the last step.

A port that writes its SQLite manager in its test tree takes `ensureTransaction` from
the code that the port ships. The vector then checks that code, and not the test.

---

## The null manager and the null statement

A `null-manager` vector runs on the null manager, and a `null-statement` vector runs
on the statement that the null manager prepares. Neither one reaches the database.

`create-repository` runs on the null manager. It gives the label of the class of
the repository that the manager returns.
