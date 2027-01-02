# Throwable

The Throwable component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike. The protos in
[`projects/gleipnir/throwable`](../../gleipnir/throwable/ThrowableContract.gleipnir) define the shape of each contract.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

Throwable owns the **root of every failure the framework raises**, and the handler
that catches what nothing else did.

It is a tier-one component: every other component declares its own throwables
under this root, so this one depends on nothing and everything depends on it.

The naming rules for a component's own throwables are in
[`THROWABLES.md`](../../../convention/THROWABLES.md). This document is the component;
that one is the convention every component follows.

---

## Hierarchy

| Subcomponent | Holds                                                    |
| ------------ | -------------------------------------------------------- |
| `Contract`   | the root throwable contract                              |
| `Exception`  | the abstract bases every concrete throwable extends      |
| `Factory`    | the support that derives the trace code from a throwable |
| `Handler`    | the handler contract, and one class per adapter          |

There is no `Data` and no `Provider` subcomponent. Nothing configures the
component. The entry point installs the handler. See
[Install the handler once, at the entry point](#install-the-handler-once-at-the-entry-point).

---

## Structure

Every class a port builds, where it sits, and what it does.

| Class                                                 | Is                                                       |
| ----------------------------------------------------- | -------------------------------------------------------- |
| `Contract/ThrowableContract`                          | the root every throwable the framework raises implements |
| `Exception/Abstract/ValkyrjaInvalidArgumentException` | the base for a failure the caller caused                 |
| `Exception/Abstract/ValkyrjaRuntimeException`         | the base for a failure at run time                       |
| `Factory/ThrowableFactory`                            | derives the trace code from a throwable                  |
| `Handler/Contract/ThrowableHandlerContract`           | the handler contract                                     |
| `Handler/Abstract/ThrowableHandler`                   | the base a handler extends, where the port wants one     |
| `Handler/<Integration>ThrowableHandler`               | one class per handler the port ships                     |

The root is `ThrowableContract`, not a name prefixed with the framework. A
contract carries the `Contract` suffix in every port, and the suffix is what says
the type is implemented rather than instantiated
([`CONTRACTS.md`](../../../convention/CONTRACTS.md)).

The bases are `ValkyrjaRuntimeException` and `ValkyrjaInvalidArgumentException`.
They carry the name of the framework, because a base without it hides the exception
of the language that has the same name.

The bases sit under `Abstract/`, because the structure taxonomy places an
abstract class there and a reader looks for it there
([`STRUCTURE.md`](../../../convention/STRUCTURE.md)).

There is no `Data` and no `Provider` subcomponent, and no `Enum`.

### Order

| In                           | The order is                                            |
| ---------------------------- | ------------------------------------------------------- |
| the bases                    | the caller's failure, then the run-time failure         |
| a component's own throwables | the contract, the bases it adds, then the concrete ones |

---

## The root is a contract, not a class

**Every throwable the framework raises implements one root contract.** A caller
tests for that contract to mean "a failure from this framework", and catches the
language's own type to mean "any failure at all".

A root class instead of a contract would force every throwable to inherit from
it, which a language with single inheritance cannot do while also extending the
language's own base.

### The root is named `ThrowableContract`

It carries the `Contract` suffix, as every contract in every port does.

A name that read as the language's own throwable with the framework's name in
front of it would be consistent with one language's built-in interface. That
consistency is worth having in a framework for one language. This framework has
several, so the suffix every port shares is worth more than a resemblance one
language's reader would recognize.

**Whether the root contract itself extends the language's throwable type depends
on the language.** Where that type is an interface, the contract extends it and a
catch on the contract is checked by the compiler. Where it is a class, a contract
cannot extend it, so the contract stands alone and the abstract bases carry the
inheritance instead. Python is an exception: its `except` accepts only a class that
extends `BaseException`, so the root extends `Exception`.

Beneath the root sit **these abstract bases**, and the split is the one every
language already makes:

| Base                     | Means                                                |
| ------------------------ | ---------------------------------------------------- |
| runtime failure          | something went wrong while running                   |
| invalid argument failure | the caller passed something the method cannot accept |

Each extends the language's own equivalent and implements the root contract, so a
caller catching the language's invalid-argument type still catches the
framework's.

**Each base is abstract, and only concrete throwables are raised.** An abstract base
exists to be caught, never to be thrown — throwing one says nothing about what
failed.

---

## The handler

The handler is what catches a throwable nothing else did. It declares one
operation, **`enable`**, which installs it as the handler for the process.

`enable` takes one argument, which says whether to show the details of a failure to the user. It is off by default. A setting
that only one language has, such as the error level of PHP, belongs to the handler of that language, because the contract
names nothing that another language cannot express.

One operation is all it has, because a handler is not called — it is installed,
and the runtime calls it. Anything a caller invokes deliberately belongs in the
`ThrowableCaught` stage instead
([`LIFECYCLE.md`](../../../convention/LIFECYCLE.md)).

**A handler is the last resort, not the error path.** A failure a protocol can
answer is answered at its `ThrowableCaught` stage, which can turn it into a response. The
handler catches what escaped that, which means a failure before the pipeline
started or inside the machinery that runs it.

---

## The trace code

The component derives a **trace code** from a throwable: a short, stable value
computed from the throwable's type and the code path to the throw. The root
contract declares `getTraceCode`, which returns the code of that throwable. The
factory derives the code of any throwable.

It exists so the same failure gets the same code every time it happens, and two
different failures get different codes. That makes a code safe to show a person
and safe to search a log for — which is the pair of properties a message does not
have, because a message carries values that differ per occurrence.

**A trace code is not a secret and not an identifier.** It does not identify an
occurrence, only a shape, so two reports with one code are the same bug. It is
not a secret, so the component hashes for a short stable value rather than for
secrecy.

The code is a hash of the throwable's type, the place of the throw, and the
frames of the trace, rendered as lowercase hex. Where the frames hold the place of
the throw, the port adds nothing for it. The hash is **MD5**, so every port
produces a code of 32 characters and one alphabet.

**The message is never part of the hash.** Some languages print the message in
the trace. A port in such a language takes only the frames from the trace. It
finds the frames by their position, and never by a search for the message,
because a message can hold a line break or the text of a frame.

**The arguments of a call are never part of the hash.** They differ per
occurrence, as a message does, so one failure would get many codes. A port in a
language that prints the arguments in the trace builds the text of each frame
without them.

**A code is comparable within a port, not across ports.** Each port writes a
frame in its own way, so the same logical failure hashes differently in two ports.
A reader searches one port's records for a code; a reader comparing two ports
compares the throwable's type and message instead.

A component that puts a code in its output states that the code is a port's own
([`LOG.md`](../log/LOG.md) records one with each throwable).

---

## Using it

### Declare a throwable per failure, under your component's root

A component declares its own root contract and its own abstract bases beneath
these, then one concrete throwable per distinct failure. The recursive naming
rule that keeps those names from colliding with what a caller sees beside them is in
[`THROWABLES.md`](../../../convention/THROWABLES.md).

### Throw a concrete throwable, catch an abstract one

The thrower names the exact failure. The catcher names the category it can handle.
That is the whole reason the hierarchy has levels.

### Catch the narrowest contract that covers what you can handle

Catching the root contract catches every framework failure, including ones this
caller cannot do anything about. Catch a component's own contract to handle that
component's failures.

Warning: a component contract does **not** bound a catch to the framework when a
marker contract extends it. A component whose throwables carry a marker an
application may also apply catches the application's too, which
[`QUEUE.md`](../queue/QUEUE.md) describes for its non-retryable marker.

### Install the handler once, at the entry point

The handler is installed by the entry point before the pipeline starts, so a
failure in the bootstrap is caught. Installing it later leaves exactly the window
that most needs it uncovered.

---

## Permitted variation

| Variation                               | Reason                                                    |
| --------------------------------------- | --------------------------------------------------------- |
| the language base each abstract extends | each language names its own runtime and argument types    |
| whether the contract is an interface    | a language without interfaces uses its nearest equivalent |
| which handler integrations ship         | each ecosystem has its own error reporters                |

The root, the abstract bases, the handler's one operation and the trace code
do not vary.
