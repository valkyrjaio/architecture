# Valkyrja Throwables & Exception Hierarchy

## Naming Convention

### The Single Rule

> **Prepend only as many parent names as the class name needs to collide with nothing a caller sees
> beside it.**

This rule is recursive and applies at every level of the hierarchy.

### The Suffix Convention

The `*` in `ComponentName*` represents a language-native suffix. The suffix is chosen per language to match what major
frameworks in that ecosystem use:

| Language   | Suffix       | Major frameworks                                 |
| ---------- | ------------ | ------------------------------------------------ |
| PHP        | `*Exception` | Laravel, Symfony                                 |
| Java       | `*Exception` | Spring                                           |
| Kotlin     | `*Exception` | same roots as Java                               |
| Scala      | `*Exception` | same roots as Java                               |
| Python     | `*Exception` | FastAPI, Django, NestJS-equivalent               |
| TypeScript | `*Exception` | NestJS                                           |
| Go         | `*Error`     | idiomatic Go — `*Exception` does not exist in Go |

Go is the only port that uses `*Error`. The Go standard library itself uses no suffix at all (`io.EOF`,
`os.ErrNotExist`) but `*Error` is more conventional for custom framework error types than `*Exception` which is entirely
foreign to Go.

The **stem** is always identical across all ports — `ContainerInvalidReference`, `HttpRoutingNotFound`,
`HttpRequestInvalidMethod`.
Only the suffix differs for Go. Cross-port legibility is preserved at the stem level which is the meaningful part.

**Examples across ports:**

| PHP / Java / Python / TypeScript     | Go                               |
| ------------------------------------ | -------------------------------- |
| `ContainerInvalidReferenceException` | `ContainerInvalidReferenceError` |
| `HttpRoutingNotFoundException`       | `HttpRoutingNotFoundError`       |
| `HttpRequestInvalidMethodException`  | `HttpRequestInvalidMethodError`  |
| `ValkyrjaRuntimeException`           | `ValkyrjaRuntimeError`           |

### The Four Levels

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

**Sub-subcomponent examples** (using PHP/Java/Python/TypeScript suffix):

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

Go uses `*Error` suffix throughout: `HttpMessageRuntimeError`, `HttpRequestRuntimeError`,
`HttpStreamRuntimeError` etc.

---

## Abstract Enforcement

Every base and categorical exception is **abstract**. The language enforces this where it can.

- **PHP** — `abstract class` prevents `new ValkyrjaRuntimeException()`
- **Java** — `abstract class` is a compile-time error if instantiated directly
- **Python** — an abstract base does not prevent it, because an exception class skips the check of `ABC`. The constructor of
  each base can raise an error
- **TypeScript** — `abstract class` is a compile-time TypeScript error
- **Go** — a struct can always be created, so the rule holds by review

No abstract exception should ever appear in a `throw` / `raise` statement. Only concrete specific exceptions are thrown.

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

The `*Exception` suffix applies to PHP, Java, Python, and TypeScript. Go uses `*Error` throughout.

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

Every throwable carries the root, the two bases included. So one test for
`ThrowableContract` finds everything that the framework raises. Two languages
cannot name a contract in a catch. Java catches a class only, so a caller catches
`RuntimeException` and tests it with `instanceof ThrowableContract`. TypeScript has
no contract at run time, so a caller tests with the guard
`ThrowableContract.instanceOf(error)`. The root is a contract
and not a class
([`THROWABLE.md`](../component/throwable/THROWABLE.md#the-root-is-a-contract-not-a-class)).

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
  failed. The throwable keeps the original failure as its cause, so a reader still finds the original text there. In Go,
  `Error()` returns the message alone, and `Unwrap()` returns the cause.

```php
// Wrong. The text of the driver becomes the message.
throw new ComponentConnectException($driverException->getMessage());

// Right. The message is the same in every port, and the cause holds the text of the driver.
throw new ComponentConnectException('The connection failed.', previous: $driverException);
```

The trace code does not depend on the message ([`THROWABLE.md`](../component/throwable/THROWABLE.md)). A change to a
message therefore changes no trace code.

An application can still use its own text. It throws its own throwables, and it passes its own message where a contract
takes one, as a validation rule does ([Validation](../component/validation/README.md)).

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
```

Go equivalents: `ContainerInvalidPublishCallbackError`, `ContainerInvalidReferenceError`, `ContainerCyclicAliasError`.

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
    └── HttpRequestInvalidMethodException (concrete)

└── HttpResponseRuntimeException (abstract · always present)
    └── HttpResponseInvalidStatusException (concrete)

└── HttpUriRuntimeException (abstract · always present)
    └── HttpUriInvalidPortException (concrete)

└── UploadedFileRuntimeException (abstract · always present)
    └── UploadedFileInvalidMimeException (concrete)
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

## Language Root Mapping

| Concept                  | PHP                         | Java                       | Go                  | Python          | TypeScript |
| ------------------------ | --------------------------- | -------------------------- | ------------------- | --------------- | ---------- |
| Throwable                | `\Throwable`                | `Throwable`                | `error` (interface) | `BaseException` | `Error`    |
| RuntimeException         | `\RuntimeException`         | `RuntimeException`         | `error` (struct)    | `RuntimeError`  | `Error`    |
| InvalidArgumentException | `\InvalidArgumentException` | `IllegalArgumentException` | `error` (struct)    | `ValueError`    | `Error`    |

### Java / Kotlin / Scala Note

Java has no `InvalidArgumentException` — the idiomatic root is `IllegalArgumentException`. Valkyrja names the framework
base `ValkyrjaInvalidArgumentException` for cross-port parity while extending `IllegalArgumentException` under the hood:

```java
// extends java.lang.IllegalArgumentException for language-level catchability
// named ValkyrjaInvalidArgumentException for cross-port parity
public abstract class ValkyrjaInvalidArgumentException
        extends IllegalArgumentException
        implements ThrowableContract {
    @Override
    public String getTraceCode() {
        return ThrowableFactory.getTraceCode(this);
    }
}
```

Kotlin and Scala map 1:1 with Java. All exceptions are unchecked by default in Kotlin — no `throws` declarations needed.

### Go Note

Go has no class hierarchy. The root contract and the two bases are maintained for parity. Go uses `*Error` suffix throughout — `*Exception`
is foreign to the Go ecosystem. The Go standard library uses no suffix (`io.EOF`, `os.ErrNotExist`) but `*Error` is the
most conventional choice for custom framework error types.

```go
// ThrowableContract — exported interface, so a caller can catch the root
type ThrowableContract interface {
	error
	GetTraceCode() string
}

// ValkyrjaRuntimeError — exported struct (*Error suffix in Go)
type ValkyrjaRuntimeError struct {
	valkyrjaError // unexported struct that implements ThrowableContract
}

// ValkyrjaInvalidArgumentError — exported struct
type ValkyrjaInvalidArgumentError struct {
	valkyrjaError
}
```

Component categoricals follow the same `*Error` suffix:

```go
// always present per component — the contract, and a struct for each base
type ContainerThrowable interface {
	ThrowableContract

	// The mark separates this contract from the contract of another component,
	// because Go compares two interfaces by their methods only.
	IsContainerThrowable() bool
}

type ContainerRuntimeError struct {
	ValkyrjaRuntimeError
}

func (e *ContainerRuntimeError) IsContainerThrowable() bool { return true }

type ContainerInvalidArgumentError struct {
	ValkyrjaInvalidArgumentError
}

func (e *ContainerInvalidArgumentError) IsContainerThrowable() bool { return true }

// concrete — exported struct
type ContainerInvalidReferenceError struct {
	ContainerInvalidArgumentError
}
```

Callers use `errors.As` / `errors.Is` as the catch boundary:

```go
var target *ContainerInvalidReferenceError
if errors.As(err, &target) {
	// handle specifically
}
```

Warning: `errors.As` does not match a struct that the error embeds. A target of `*ContainerInvalidArgumentError` never
matches a `*ContainerInvalidReferenceError`. In Go, a caller tests for the concrete error, for the contract of a
component, or for the root.

### Python Note

Each base extends the exception of the language and the root:

```python
# Python catches only a class that extends BaseException, so the root extends Exception.
class ThrowableContract(Exception):
    def get_trace_code(self) -> str:
        return ThrowableFactory.get_trace_code(self)


class ValkyrjaRuntimeException(RuntimeError, ThrowableContract):
    pass


# parity name — extends ValueError for language-level catchability
class ValkyrjaInvalidArgumentException(ValueError, ThrowableContract):
    pass
```

### TypeScript Note

The two bases extend `Error` and implement the root — TypeScript has no distinct `RuntimeError` or `InvalidArgumentError` built-ins:

```typescript
export interface ThrowableContract extends Error {
  getTraceCode(): string;
}

// The guard exists at run time, and the interface does not.
export namespace ThrowableContract {
  export function instanceOf(value: unknown): value is ThrowableContract {
    return value instanceof Error && 'getTraceCode' in value;
  }
}

export abstract class ValkyrjaRuntimeException
  extends Error
  implements ThrowableContract
{
  getTraceCode(): string {
    return ThrowableFactory.getTraceCode(this);
  }
}

export abstract class ValkyrjaInvalidArgumentException
  extends Error
  implements ThrowableContract
{
  getTraceCode(): string {
    return ThrowableFactory.getTraceCode(this);
  }
}
```

No typed throws on function signatures — hierarchy is enforced structurally via `abstract class`, not by the compiler.
Result pattern available as additive opt-in:

```typescript
type Result<T, E extends Error> =
  { success: true; value: T } | { success: false; error: E };

// opt-in alongside standard throw/catch
function tryMake<T>(abstract: string): Result<T, ContainerThrowable> {}
```

---

## Suffix Decision — *Exception vs *Error

The question of whether to use `*Exception` or `*Error` as the class suffix across ports was investigated by examining
what major frameworks in each ecosystem actually use:

- **Go** major frameworks (Gin, Echo, Fiber) — mixed conventions, no `*Exception` anywhere. Go's standard library itself
  uses no suffix or `Err*` prefix for sentinels. `*Error` is the most idiomatic choice for custom framework error types.
- **Python** major frameworks (FastAPI, Django) — predominantly `*Exception`. FastAPI uses `HTTPException`,
  `RequestValidationError`. Python's own library convention (requests, SQLAlchemy) uses `*Error` suffix, creating a
  community split.
- **TypeScript / NestJS** — `*Exception` throughout. NestJS uses `HttpException`, `NotFoundException`,
  `BadRequestException` as its core naming.
- **PHP / Java** — `*Exception` is the universal convention in both ecosystems.

**Decision:** Language-native suffix per port. The major frameworks of PHP, Java, Python and TypeScript use `*Exception`
as their dominant convention. Go is the exception — `*Exception` is entirely foreign there, and `*Error` is the
idiomatic Go choice.

The stem is always identical across all ports (`ContainerInvalidReference`, `HttpRoutingNotFound`) — only the suffix differs for
Go. Cross-port legibility is preserved at the stem level which is the meaningful part.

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
