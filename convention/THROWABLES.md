# Valkyrja Throwables & Exception Hierarchy

## Naming Convention

### The Single Rule

> **Prepend only as many parent names as the class name needs to collide with nothing a caller sees
> beside it.**

This rule is recursive and applies at every level of the hierarchy.

### The Suffix Convention

The `*` in `ComponentName*` is a suffix. A port uses the suffix that the major frameworks of its language use, which is
`*Exception`. **Go is the exception, and it uses `*Error`**, because `*Exception` is foreign to Go.

| Language       | Suffix       | The choice rests on                                                                                                                                        |
| -------------- | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **PHP**        | `*Exception` | the built-in classes, Laravel and Symfony                                                                                                                  |
| **Java**       | `*Exception` | the built-in classes and Spring                                                                                                                            |
| **Kotlin**     | `*Exception` | the same native classes as Java                                                                                                                            |
| **Scala**      | `*Exception` | the same native classes as Java                                                                                                                            |
| **Python**     | `*Exception` | FastAPI, as in `HTTPException`. The built-in classes mostly use `*Error`                                                                                   |
| **TypeScript** | `*Exception` | NestJS, as in `HttpException`. The built-in classes use `*Error`                                                                                           |
| **Go**         | `*Error`     | the common name of an error type. The standard library names an error value with no suffix or with the `Err` prefix, such as `io.EOF` and `os.ErrNotExist` |

The **stem** is the same in every port, such as `ContainerInvalidReference`, `HttpRoutingNotFound` and
`HttpRequestInvalidMethod`. A reader of one port therefore recognizes the throwable of another port.

| `*Exception`                         | `*Error`, in Go                  |
| ------------------------------------ | -------------------------------- |
| `ContainerInvalidReferenceException` | `ContainerInvalidReferenceError` |
| `HttpRoutingNotFoundException`       | `HttpRoutingNotFoundError`       |
| `HttpRequestInvalidMethodException`  | `HttpRequestInvalidMethodError`  |
| `ValkyrjaRuntimeException`           | `ValkyrjaRuntimeError`           |

### The Levels

| Level                 | Convention                     | Notes                                                      |
| --------------------- | ------------------------------ | ---------------------------------------------------------- |
| Framework base        | `Valkyrja*`                    | abstract · extends language root                           |
| Component             | `ComponentName*`               | abstract · always present · extends `Valkyrja*`            |
| Subcomponent (unique) | `SubComponent*`                | name collides with nothing a caller catches it beside      |
| Subcomponent (shared) | `ParentComponentSubComponent*` | name collides somewhere (e.g. Routing in Http, Cli, Queue) |

### The Recursive Rule Applied

At every depth, ask one question: **does this name collide with anything a caller
sees beside it?**

- **No** → use the name as-is, stop
- **Yes** → prepend the immediate parent name, ask again

This terminates naturally as soon as the name collides with nothing.

Judge the collision against every name a caller imports beside the throwable, not
against the framework alone. A caller catches a throwable next to throwables of
other components and next to the classes of its own application, and a port that
flattens a package into one namespace puts those names in one place. A bare name
that reads as a component of its own therefore takes the parent prefix, even where
the framework holds that name once.

**Sub-subcomponent examples:**

- `Http\Message` — `Message` is shared with gRPC → `HttpMessageRuntimeException`
- `Http\Message\Request` — `Request` reads as a component of its own →
  `HttpRequestRuntimeException`
- `Http\Message\Response` — `Response` reads as a component of its own →
  `HttpResponseRuntimeException`
- `Http\Message\Uri` — `Uri` reads as a component of its own → `HttpUriRuntimeException`
- `Http\Message\Stream` — `Stream` is not unique (filesystem/queue/gRPC) → `HttpStreamRuntimeException`
- `Http\Message\Header` — `Header` is not unique (email/queue/gRPC) → `HttpHeaderRuntimeException`
- `Http\Message\File` — renamed to `UploadedFile` (unique, removes ambiguity with filesystem) →
  `UploadedFileRuntimeException`
- `Http\Routing` — `Routing` is shared with Cli and Queue → `HttpRoutingRuntimeException`
- `Cli\Routing` — shared, different parent → `CliRoutingRuntimeException`
- `Bifrost\Cli\Http` — a bridge takes the names of both of its components → `CliHttpRuntimeException`

---

## Abstract Enforcement

**Each kind of problem has an exception of its own.** So the name of the exception that was thrown says what went wrong, and
a person who reads it knows where to look. A base exception names no problem, so nobody can throw one.

Every base and categorical exception is **abstract**. The language enforces this where it can. Python and Go do not:

| Language       | The construction of an abstract exception                                                                      |
| -------------- | -------------------------------------------------------------------------------------------------------------- |
| **PHP**        | fails at run time                                                                                              |
| **Java**       | does not compile                                                                                               |
| **Kotlin**     | does not compile                                                                                               |
| **Scala**      | does not compile                                                                                               |
| **TypeScript** | does not compile                                                                                               |
| **Python**     | succeeds, because an exception class skips the check of `ABC`. The constructor of each base can raise an error |
| **Go**         | succeeds, because Go has no abstract type. Review enforces the rule                                            |

No abstract exception appears in a statement that throws. Only a concrete, specific exception is thrown.

---

## Always-Present Component Categoricals

Every component ships with the following abstract exceptions regardless of whether they are currently used:

```
ComponentInvalidArgumentException  (abstract)
ComponentRuntimeException          (abstract)
```

**Why always present even if unused:**

- First-party components can add specific exceptions later without a breaking change
- Third-party package contributors have a clear, consistent extension point from day one
- Ecosystem consistency — every Valkyrja package looks the same regardless of who wrote it
- Adding exceptions is always additive, never structural

Component categorical exceptions are only concretely sub-classed when two or more specific exceptions of that category
exist and a developer might reasonably want to catch them together. A single specific exception extends the framework
base directly, and it implements the contract of its component.

---

## The Full Hierarchy

```
ThrowableContract                                  (contract)
└── ComponentThrowable                             (contract · always present)

Language root (e.g. \RuntimeException)
└── ValkyrjaRuntimeException                       (abstract · implements ThrowableContract)
    └── ComponentRuntimeException                  (abstract · always present · implements ComponentThrowable)
        └── ComponentSpecificException             (concrete · as needed)

Language root (e.g. \InvalidArgumentException)
└── ValkyrjaInvalidArgumentException               (abstract · implements ThrowableContract)
    └── ComponentInvalidArgumentException          (abstract · always present · implements ComponentThrowable)
        └── ComponentSpecificInvalidArgument       (concrete · as needed)
            Exception / Error
```

Every throwable carries the root, the bases included. So one test for `ThrowableContract` finds everything that the
framework raises. The root is a contract and not a class
([`THROWABLE.md`](../projects/valkyrja/throwable/THROWABLE.md#the-root-is-a-contract-not-a-class)).

Java, Kotlin and TypeScript cannot name a contract in a catch. Java and Kotlin catch a class only, and TypeScript has no
contract at run time. A caller there catches a wider type and tests it for the root:

| Language       | How a caller finds the root                                                                 |
| -------------- | ------------------------------------------------------------------------------------------- |
| **PHP**        | names `ThrowableContract` in the `catch`                                                    |
| **Java**       | catches `RuntimeException`, and tests `instanceof ThrowableContract`                        |
| **Kotlin**     | catches `RuntimeException`, and tests `is ThrowableContract`                                |
| **Scala**      | names `ThrowableContract` in a pattern of the `catch`                                       |
| **Python**     | names `ThrowableContract` in the `except`. The contract is a class that extends `Exception` |
| **TypeScript** | catches every error, and tests it with the guard `ThrowableContract.instanceOf(error)`      |
| **Go**         | calls `errors.As` with a target of the type `ThrowableContract`                             |

**Each framework base extends the native exception of its language that has the same meaning.** So a caller that catches the
native exception also catches the throwable of Valkyrja. The stem of the base is the same in every port, also where the
native exception has another name. A language with no such native exception uses its general one.

| Language       | `ThrowableContract` extends                     | `ValkyrjaRuntimeException` extends         | `ValkyrjaInvalidArgumentException` extends |
| -------------- | ----------------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| **PHP**        | `\Throwable`                                    | `\RuntimeException`                        | `\InvalidArgumentException`                |
| **Java**       | nothing, because `Throwable` is a class         | `RuntimeException`                         | `IllegalArgumentException`                 |
| **Kotlin**     | nothing, because `Throwable` is a class         | `RuntimeException`                         | `IllegalArgumentException`                 |
| **Scala**      | `Throwable`, because a trait can extend a class | `RuntimeException`                         | `IllegalArgumentException`                 |
| **Python**     | `Exception`                                     | `RuntimeError`                             | `ValueError`                               |
| **TypeScript** | `Error`                                         | `Error`                                    | `Error`                                    |
| **Go**         | `error`                                         | nothing, because Go has no exception class | nothing, because Go has no exception class |

The section on throwables of each language document shows the declaration and the catch.

---

## Messages

**The same failure gives the same message in every port.** The rule binds the throwables that Valkyrja ships. The
component document must list each message beside the failure that gives it, and a test vector checks the message
([`TEST_VECTORS.md`](TEST_VECTORS.md)). A port copies the text exactly.

- **A value in a message is a placeholder in the document**, such as `The route {name} was not found.` The document
  names each value. Every port writes the value in the same place and in the same form.
- **A message holds no name that only one language has.** A type is named with the word that the document uses, such as
  `string`, and not with the word that the language prints. A class is named with the name that the document gives it,
  without a namespace. A message names no throwable, because Go gives a throwable another suffix.
- **A binding key is the one value whose form differs.** Each language spells the key its own way
  ([`CONTAINER_BINDINGS.md`](CONTAINER_BINDINGS.md)), and the message holds the key as the caller passed it, also where
  the key is a class name. The text around the key is the same in every port.
- **A message holds no secret value**, such as a password, a token or a signing key. A message reaches a log. Name the field, and
  never write its content.
- **Text from outside Valkyrja is not part of a message.** A library, a database and an operating system each write their
  own text, and that text differs between languages, versions and hosts. The message states in Valkyrja's words what
  failed. The throwable keeps the original failure as its cause, so a reader still finds the original text there.

```php
// Wrong. The text of the driver becomes the message.
throw new ComponentConnectException($driverException->getMessage());

// Right. The message is the same in every port, and the cause holds the text of the driver.
throw new ComponentConnectException('The connection failed.', previous: $driverException);
```

The trace code does not depend on the message ([`THROWABLE.md`](../projects/valkyrja/throwable/THROWABLE.md)). A change to a
message therefore changes no trace code.

An application can still use its own text. It throws its own throwables, and it passes its own message where a contract
takes one, as a validation rule does ([Validation](../projects/valkyrja/validation/README.md)).

---

## Catch Boundaries

The hierarchy provides meaningful catch boundaries at every level:

```php
// language-wide — catch all invalid argument exceptions across everything
catch (\InvalidArgumentException $e) {}

// framework-wide — catch anything Valkyrja throws
catch (ThrowableContract $e) {}

// framework category-wide — catch all runtime exceptions from Valkyrja
catch (ValkyrjaRuntimeException $e) {}

// component category-wide — catch all runtime exceptions from Container
catch (ContainerRuntimeException $e) {}

// specific — the most common real-world usage
catch (ContainerInvalidReferenceException $e) {}
```

---

## Concrete Examples

### Container Component

```
ValkyrjaRuntimeException (abstract)
└── ContainerRuntimeException (abstract · always present)
    └── ContainerInvalidPublishCallbackException (concrete)

ValkyrjaInvalidArgumentException (abstract)
└── ContainerInvalidArgumentException (abstract · always present)
    └── ContainerInvalidReferenceException (concrete)
    └── ContainerCyclicAliasException (concrete)
    └── ContainerInvalidSingletonArgumentsException (concrete)
```

### Http — Shared Subcomponent (Routing)

`Routing` exists in each protocol component — prefix required.

```
ValkyrjaRuntimeException (abstract)
└── HttpRoutingRuntimeException (abstract · always present)
    └── HttpRoutingNotFoundException (concrete)

ValkyrjaRuntimeException (abstract)
└── CliRoutingRuntimeException (abstract · always present)
    └── CliRoutingRouteNotMatchedException (concrete)
```

### Http\Message Subcomponents

`Message` is shared with gRPC — prefix required.
`Stream` and `Header` are not unique — prefix required.
`Request`, `Response` and `Uri` each read as a component of their own — prefix required.
`File` renamed to `UploadedFile` — unique, disambiguates from filesystem.

```
ValkyrjaRuntimeException (abstract)
└── HttpMessageRuntimeException (abstract · always present)
    └── HttpMessageNotFoundException (concrete)

└── HttpStreamRuntimeException (abstract · always present)
    └── HttpStreamReadException (concrete)

└── HttpHeaderRuntimeException (abstract · always present)
    └── HttpHeaderInvalidException (concrete)

└── HttpRequestRuntimeException (abstract · always present)

└── HttpResponseRuntimeException (abstract · always present)
    └── HttpResponseInvalidStatusException (concrete)

└── HttpUriRuntimeException (abstract · always present)
    └── HttpUriInvalidPortException (concrete)

└── UploadedFileRuntimeException (abstract · always present)
    └── UploadedFileInvalidMimeException (concrete)

ValkyrjaInvalidArgumentException (abstract)
└── HttpMessageInvalidArgumentException (abstract · always present)
    └── HttpMessageInvalidProtocolVersionException (concrete)

└── HttpRequestInvalidArgumentException (abstract · always present)
    └── HttpRequestInvalidMethodException (concrete)
```

---

## Contributor Decision Tree

1. **Does the subcomponent name collide with anything a caller sees beside it?**
   - Yes → `ParentComponentSubComponent*`
   - No → `SubComponent*`

2. **Does the subcomponent have 2+ exceptions of the same category?**
   - Yes → add abstract `*RuntimeException` / `*InvalidArgumentException`
   - No → extend framework base directly, and implement the contract of the component

3. **Does each throw site need its own exception?**
   - Always yes → concrete, named for the problem, never throw an abstract

---

## Discussion Summary

Two exceptions with the same name in different packages are ambiguous. A class name such as `InvalidArgumentException`
or `RuntimeException` mirrors a language root name. The name alone then does not say which component the exception comes
from.

The first decision was to prefix framework base exceptions with `Valkyrja*` and component exceptions with
`ComponentName*`. This immediately resolved the ambiguity — a `ContainerInvalidReferenceException` is unambiguous in any
context: stack traces, catch blocks, IDE autocomplete, static analysis.

The second decision was to make all base and categorical exceptions abstract. This was driven by the realization that
`ContainerException` as a directly throwable class is too generic to be useful — if you're throwing it, you should be
throwing something more specific that tells you what actually went wrong. A language that enforces an abstract
class prevents the misuse.

The third decision — always present component categoricals — came from thinking about third-party package contributors.
A package extending the Container component should always have `ContainerRuntimeException` available to extend, even if
the core framework hasn't needed it yet. Pre-building the scaffold prevents breaking changes later.

The shared subcomponent naming problem arose because the protocol components share the names Routing, Middleware, and
Server. `RoutingRuntimeException` alone doesn't tell you if you're in HTTP or CLI routing context. The solution —
`HttpRoutingRuntimeException` / `CliRoutingRuntimeException` — was reached by applying the same collision rule
recursively: prepend parent names until the name collides with nothing a caller sees beside it.

The recursive rule was the final unifying principle that made the entire convention self-consistent at any depth.
Rather than a lookup table of special cases, every naming decision at every level answers the same single question: does
this name collide with anything a caller sees beside it? If yes, prepend the immediate parent and ask again.
