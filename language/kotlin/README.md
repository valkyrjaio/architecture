# Kotlin Port — Implementation Notes

The documents in `component/` and `convention/` govern, and Kotlin is measured against them as every port is.

Kotlin builds on the Java port. Both run on the JVM, and they share the package root, the packages and the provider contracts.
So the [notes of the Java port](../java/README.md) also hold for Kotlin, except where a Kotlin document says something else.
This document and the ones below say where Kotlin differs.

## Documents

| Document                           | Holds                                                                |
| ---------------------------------- | -------------------------------------------------------------------- |
| [`CONVENTIONS.md`](CONVENTIONS.md) | the layout, the method names, the overridable steps and the segments |
| [`TESTING.md`](TESTING.md)         | the test tree, the tools and the coverage                            |
| [`CI_TOOLS.md`](CI_TOOLS.md)       | the tools, the build tool and the settings                           |
| [`AGENTS.md`](AGENTS.md)           | the summary that a coding agent reads                                |

The provider contracts are those of Java ([`PROVIDER_CONTRACTS.md`](../java/PROVIDER_CONTRACTS.md)).

---

## Key Language Decisions

- **The template mirrors the template of Java** very closely, with the same layout, packages and provider contracts. Use a
  Kotlin idiom only where it clearly wins, such as a `data class`, an `object` or the Kotlin DSL of Gradle.
- **A `data class` takes the place of a Java record**, for the registration data and the configs.
- **`sindri-kotlin` parses Kotlin source.** The `sindri` of Java reads Java source only
  ([`CI_TOOLS.md`](CI_TOOLS.md#the-build-tool)).
- **Every exception is unchecked**, because Kotlin has no checked exception.

---

## 1. Throwables

**Reference:** [`THROWABLES.md`](../../convention/THROWABLES.md)

The hierarchy is the one of the [Java port](../java/README.md#1-throwables). The root is the interface `ThrowableContract`, and a
component contract such as `ContainerThrowable` extends it. The bases are abstract, and each one implements the root:

- `ValkyrjaRuntimeException` extends `RuntimeException`.
- `ValkyrjaInvalidArgumentException` extends `IllegalArgumentException`. It keeps the parity name, and it extends the native
  root.

```kotlin
abstract class ValkyrjaInvalidArgumentException(message: String? = null, cause: Throwable? = null) :
    IllegalArgumentException(message, cause), ThrowableContract {
    override fun getTraceCode(): String = ThrowableFactory.getTraceCode(this)
}
```

Each component then has its abstract `Component*` exceptions. Only a concrete `Component<Specific>Exception` is thrown. The
suffix is `*Exception`, as in Java, because both ports share their native roots.

### Catch the root

`Throwable` is a class in Kotlin, so the root cannot extend it, and a `catch` cannot name the root. Catch `RuntimeException`,
and test for the root:

```kotlin
try {
    notifier.send(message)
} catch (exception: RuntimeException) {
    if (exception !is ThrowableContract) {
        throw exception // not a Valkyrja exception
    }
}
```
