# Orm

The Orm component: what it does, how it is used, and the names and behavior every
language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

Orm reads and writes an application's own records in a relational store. It is a
**service component** on the shape in [`LOG.md`](../log/LOG.md), with the adapters named
for the stores they speak to.

Every port must have the [four layers](#four-layers-each-hiding-the-next), in the order
of that table, because each layer hides the one beneath it.

---

## Hierarchy

| Subcomponent   | Holds                                                        |
| -------------- | ------------------------------------------------------------ |
| `Entity`       | the record contracts an application's own records implement  |
| `Repository`   | the per-entity read and write surface                        |
| `QueryBuilder` | one builder per statement kind                               |
| `Statement`    | a prepared statement and its result                          |
| `Manager`      | the component contract: connections, transactions, factories |
| `Schema`       | tables, columns, indexes, constraints, migrations            |
| `Registry`     | the entity metadata the component reads                      |
| `Data`         | the component config, and one config per store               |
| `Middleware`   | the stages a persistence operation passes through            |
| `Enum`         | the shared vocabulary: orders, joins, operators              |
| `Constant`     | the names the component shares across its own layers         |
| `Factory`      | construction for the pieces a caller does not build itself   |
| `Provider`     | the service provider                                         |
| `Throwable`    | the component's throwable contract and its exceptions        |

---

## Four layers, each hiding the next

| Layer         | A caller reaches for it when                               |
| ------------- | ---------------------------------------------------------- |
| repository    | the work is about one entity — nearly always               |
| query builder | the query is shaped in a way a repository does not express |
| statement     | the statement is written by hand                           |
| manager       | the work spans entities, or needs a transaction            |

**Reach for the highest layer that expresses the work.** A repository call is
readable and portable across stores; a hand-written statement is neither. Each
step down trades one for the other, and most code never leaves the first.

---

## The entity

An entity is the application's own record. It implements a contract rather than
extending a base, so the application owns the class.

| Operation                | Returns                                                         |
| ------------------------ | --------------------------------------------------------------- |
| `getIdValue`             | the value that identifies this record                           |
| `asStorableArray`        | every property, in the form the store writes                    |
| `asStorableChangedArray` | the changed properties, and those that an earlier write changed |

**The changed-only form is what makes an update cheap and safe.** Writing every
property overwrites a column another process changed between the read and the
write. The first `update` after a read or a `create` writes only what this caller
changed, so it does not.

**A property that an earlier write changed stays in that form.** Every later `update`
of the same record writes it again. A value that goes back to what it was before the
write therefore reaches the store. Such an `update` also overwrites a value that
another process wrote to the property in between. Read the record again when another
process can change it.

**A `create` changes no property.** The values that it stored, and an identifier that
the store generated, are what a later write compares with, the same as after a read. A
value that the application sets for the first time after the `create` is therefore a
change. So is the date that a soft deletion stamps.

**An `update` of a dated entity always writes the modified date.** It does so when
nothing else changed, and when the new date equals the stored one. The repository adds
the date when the changed-only form does not hold it.

**An `update` of any other entity with nothing to write does nothing.** When the
changed-only form is empty, the repository sends no statement and reports no failure. An
application can therefore save a record without a check for a change.

**An `update` of an entity with no identifier fails.** It also fails when it has nothing
to write, because the application would otherwise lose a record that it never created.

The component also reads metadata about an entity:

| Metadata          | Names                                         |
| ----------------- | --------------------------------------------- |
| the table         | where the record lives                        |
| the identifier    | the field that identifies the record          |
| the repository    | which repository reads and writes the record  |
| the relationships | which properties hold other records           |
| the unstored      | the properties the store does not hold        |
| the dated fields  | where the created and last changed times live |
| the deleted field | where a soft deletion records its time        |
| the date formats  | how the component writes a stored time        |

**A service provider declares that metadata in the `Registry`, keyed by the
entity class.** The entity does not declare it.

**A port declares the metadata rather than inferring it.** A port that infers it
needs reflection, and the cached path must not require reflection.

A component that defines its own entity contract registers its own metadata in
the same `Registry`.

Two further contracts add behavior an entity opts into:

| Contract      | Adds                                                     |
| ------------- | -------------------------------------------------------- |
| dated         | the times the record was created and last changed        |
| soft deletion | a deletion that marks the record rather than removing it |

An entity that implements neither is a plain record, and the component does not
assume either. A contract states that the behavior applies. The `Registry` names
the fields the component reads and writes, so an entity carries none of those
field names.

---

## The repository

A repository is the surface for one entity:

| Operation     | Does                                                      |
| ------------- | --------------------------------------------------------- |
| `find`        | reads one record by its identifier                        |
| `findBy`      | reads one record by other criteria                        |
| `all`         | reads every record                                        |
| `allBy`       | reads every record matching criteria                      |
| `create`      | writes a new record                                       |
| `update`      | writes the changes to an existing record                  |
| `delete`      | deletes, respecting soft deletion where the entity has it |
| `forceDelete` | removes the record whatever the entity implements         |

**`create` keeps an identifier that the application set.** It reads the identifier
from the store only when the entity has none. Some stores report a number of their own
for a row whose identifier they did not generate. A record that takes that number no
longer matches its row.

**An unset value, null, `0`, `"0"` and `""` are no identifier for a `create`, in every
language.** It then leaves the identifier field out of the write, so every store generates
one. MySQL generates one for a null and for a zero, and PostgreSQL stores a zero and
rejects a null, so a value that reaches the store gives a different result in each. A
`create` can never store one of these values as an identifier.

**`create` converts an identifier from the store to the type of the identifier
property.** Some stores report every identifier as text.

**`delete` and `forceDelete` are separate because the intent differs.** An
application that marks records deleted still occasionally needs one gone, and a
caller that means that says so rather than passing a flag.

---

## The manager

The manager is the component contract. It owns what is not about one entity:

| Operation            | Does                                         |
| -------------------- | -------------------------------------------- |
| `createRepository`   | returns the repository for an entity         |
| `createQueryBuilder` | returns the builders, one per statement kind |
| `prepare`            | prepares a statement                         |
| `query`              | runs one                                     |
| `beginTransaction`   | opens a transaction                          |
| `inTransaction`      | reports whether one is open                  |
| `ensureTransaction`  | opens one only if none is open               |
| `commit`             | commits                                      |
| `rollback`           | abandons                                     |
| `lastInsertId`       | reports the identifier the store generated   |

**`createQueryBuilder` reads as one expression with the kind beside it.**
`createQueryBuilder().insert()` is the call: the operation returns the builders,
and the kind chosen from it is the builder. A caller never holds the thing in
between.

**`ensureTransaction` exists because transactions do not nest.** A method that
needs a transaction cannot know whether its caller already opened one, and
opening a second either fails or silently commits early depending on the store.
Asking to be _in_ one rather than to _start_ one is the operation that composes.

---

## Structure

The component has nine main subcomponents. Four of them are the layers: `Repository/`,
`QueryBuilder/`, `Statement/` and `Manager/`.

| Subcomponent    | Holds                                                       |
| --------------- | ----------------------------------------------------------- |
| `Repository/`   | the per-entity read and write surface                       |
| `QueryBuilder/` | one builder per statement kind, and the factory for them    |
| `Statement/`    | a prepared statement, and its result                        |
| `Manager/`      | the component contract, the base, and one class per store   |
| `Schema/`       | tables, columns, indexes, constraints, and migrations       |
| `Entity/`       | the record contracts an application's own records implement |
| `Registry/`     | the entity metadata the component reads                     |
| `Data/`         | the component config, one per store, and the query parts    |
| `Middleware/`   | the stages a persistence operation passes through           |

`Constant/`, `Enum/`, `Factory/`, `Provider/` and `Throwable/` hold what their
names say, as in every component.

### A caller may stop at any layer

[Four layers, each hiding the next](#four-layers-each-hiding-the-next) lists the layers
and says when a caller reaches for each one.

Each layer is built from the one below, so dropping a layer is giving up
convenience rather than leaving the component.

### `Data/` holds the query's parts as well as the configs

| Directory          | Holds                                    |
| ------------------ | ---------------------------------------- |
| `Data/Where/`      | one condition                            |
| `Data/WhereGroup/` | conditions grouped, and how they combine |
| `Data/Join/`       | one join, and what it joins on           |

A condition is a data object rather than a string, so a builder composes
conditions and a port cannot misspell an operator.

### `Entity/` declares, `Registry/` describes

An entity declares what it is: its properties, and the contracts it opts into.
The registry holds what the component needs to know _about_ an entity, keyed by
the entity class. An entity carries none of that itself.

### Order

| In                        | The order is                                            |
| ------------------------- | ------------------------------------------------------- |
| the layers                | the repository, the builder, the statement, the manager |
| a repository's operations | the reads, then the writes, then the deletes            |
| the query parts           | the conditions, the groups, then the joins              |
| the throwables            | the contract, the two bases, then the concrete ones     |

---

## Using it

### Configure it

The component config names the **default store**, and each store gets its own
config contract ([`COMPONENT_CONFIG.md`](../../convention/COMPONENT_CONFIG.md)).

### Register each entity's metadata

A service provider registers an entity's metadata in the `Registry` before
anything resolves a repository for that entity. The `Registry` infers nothing, so an
unregistered entity fails rather than falling back.

### Work through a repository

Resolve the manager, ask it for the repository for your entity, and work there.
Dropping to a builder or a statement is a decision to make per query, not a
default.

### Write changes, not whole records

Update through the changed-only form, so a write touches the columns this caller
changed. That is the difference between two processes editing one record safely
and one silently undoing the other. A later `update` also writes what an earlier write
changed. Read the record again first when another process can change it.

### Wrap a multi-record change in a transaction

Any unit of work that writes more than once wraps it, and uses the ensure form so
it composes with a caller that already opened one.

### Keep statements out of application code

A hand-written statement names tables and columns, so it breaks when the schema
moves and it does not port between stores. Where one is genuinely needed, put it
behind a repository method so exactly one place knows it exists.

### Migrate the schema, do not edit it

The schema subcomponent describes tables, columns, indexes and constraints as
data, and a migration is the unit that changes them. A schema edited by hand in
one environment is a schema that differs between environments.

---

## Permitted variation

| Variation                             | Reason                                                |
| ------------------------------------- | ----------------------------------------------------- |
| which stores have an adapter          | each ecosystem has its own drivers                    |
| the statement dialect                 | each store has its own, which is why a builder exists |
| how a prepared value is bound         | each driver names its own binding mechanism           |
| whether a store generates identifiers | some do, and some take one the application supplies   |

The layers, the entity contracts, the repository surface and the manager's
operations do not vary.
