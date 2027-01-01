# AGENTS.md — Kotlin (Layer 2)

Per-language guide for the **Kotlin** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file records the Kotlin
**deltas**. The documents in `component/` and `convention/` are the reference;
build from those, adapting to
Kotlin idiom.

> **`project-template-kotlin`** must mirror
> [`project-template-java`](https://github.com/valkyrjaio/project-template-java)
> very closely — same layout, packages, and provider contracts — swapping in
> Kotlin idiom only where it clearly wins (`data class`, `object`,
> Gradle Kotlin DSL). It is the structural source of truth every other Kotlin
> repo is scaffolded from (canonical rule: §3.9). Do not hand-assemble repos.
>
> Kotlin is "nearly free from Java" and shares the JVM runtime, package root, and
> provider contracts. Read [`java/AGENTS.md`](../java/AGENTS.md) alongside this
> file; Kotlin follows it except where noted. Record a Kotlin-only decision here.

---

## Read before you start

| Before you                                   | Read                               |
| -------------------------------------------- | ---------------------------------- |
| add a class, a method or an overridable step | [`CONVENTIONS.md`](CONVENTIONS.md) |
| write a test, or close a coverage gap        | [`TESTING.md`](TESTING.md)         |
| change a CI tool, or read one of its errors  | [`CI_TOOLS.md`](CI_TOOLS.md)       |

---

## Layout & naming

- **New repositories:** scaffold each one from `project-template-kotlin`, the source of truth for the
  structure.
- **Package root:** `io.valkyrja`, with a lowercase package for each component, as in Java.
- **Kinds:** a contract is an `interface` named `*Contract`. The registration data and the configs are
  a `data class`. A route, a parameter and a listener are an `open class`.
- **Every file** starts with the license header.
- **Detail:** [`CONVENTIONS.md`](CONVENTIONS.md).

### Exceptions

All exceptions are **unchecked** (Kotlin has no checked exceptions). The root is the
interface `ThrowableContract`, and a component contract such as `ContainerThrowable`
extends it. The bases are abstract, and each one implements the root:

- `ValkyrjaRuntimeException : RuntimeException`
- `ValkyrjaInvalidArgumentException : IllegalArgumentException` (parity name, native
  root)

```kotlin
abstract class ValkyrjaInvalidArgumentException(message: String? = null, cause: Throwable? = null) :
    IllegalArgumentException(message, cause), ThrowableContract {
    override fun getTraceCode(): String = ThrowableFactory.getTraceCode(this)
}
```

The suffix is `*Exception`, as in Java, because both ports share their native roots.

Then abstract `Component*` → concrete `Component<Specific>Exception`. Only a concrete
exception is thrown. `Throwable` is a class in Kotlin, so the root cannot extend it, and
a `catch` cannot name the root. Catch `RuntimeException`, and test for the root:

```kotlin
try {
    notifier.send(message)
} catch (exception: RuntimeException) {
    if (exception !is ThrowableContract) {
        throw exception // not a Valkyrja exception
    }
}
```

Detail: [`THROWABLES.md`](../../convention/THROWABLES.md).

### Method names

The in-place form is for a mutable object only, so use the `get` form for a `String`, a number and a
`Boolean`. A `with` method returns the type of its contract.

[`CONVENTIONS.md`](CONVENTIONS.md#method-names) gives the reasons and the examples.

### Overridable steps

Write `open` on the class and on every step, because Kotlin closes both by default. A companion object
holds no step.

[`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps) has the detail.

---

## Structure taxonomy

Konsist enforces the taxonomy. Segments are lowercase packages. `abstract_` and `enum_` take an underscore, for
parity with Java. Kotlin has no `trait` segment, and a contract never has a method with a body.

[`CONVENTIONS.md`](CONVENTIONS.md#structure-taxonomy) gives each segment.

---

## Tests

- **Location:** the JUnit build, in `io.valkyrja.tests.{unit,functional,fixtures}`, as in Java.
- **Naming:** a test class is named `*Test`, and a double `*Fixture`.
- **Coverage: 100% (line and branch), never dropping.** Every code branch has a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## CI tools

Gradle builds the port, and each tool runs from its own `.github/ci/<tool>/`. The limits on a method
are 25 lines and a complexity of 10. [`CI_TOOLS.md`](CI_TOOLS.md) names each tool, and it says why
the port has it.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate: ktlint/Spotless → detekt → Konsist → Semgrep → JUnit + Kover (100%).

---

See also [`java/AGENTS.md`](../java/AGENTS.md),
[`java/PROVIDER_CONTRACTS.md`](../java/PROVIDER_CONTRACTS.md).
