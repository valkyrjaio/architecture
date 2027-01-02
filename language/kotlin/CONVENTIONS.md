# Conventions in the Kotlin port

The documents in [`convention/`](../../convention/) hold the rules that every port shares. This
document says how the Kotlin port writes them: where a file lives, what a method is named, how a step
stays open, and how each segment is spelled.

---

## Layout

The `project-template-kotlin` repository is the source of truth for the structure of a repository, a file and a class.
Scaffold each new repository from it.

- **The package root is `io.valkyrja`**, which the port shares with Java, because both run on the JVM.
  A component is a lowercase package, exactly as in Java.
- **A provider has the name that it has in Java**, because the two ports share their packages. The name
  is unique in the framework ([`PROVIDERS.md`](../../convention/PROVIDERS.md#the-forcing-function)).
- **Every file starts with the license header.**
- **An override has no doc comment**, because Dokka then shows the one of the contract.

| Kind                                  | Form in Kotlin                                         |
| ------------------------------------- | ------------------------------------------------------ |
| a contract                            | `interface`, named `*Contract`                         |
| an abstract class                     | `abstract class`                                       |
| an enum                               | `enum class`                                           |
| the registration data and the configs | `data class`, which is the equivalent of a Java record |
| a route, a parameter and a listener   | `open class`                                           |

A route, a parameter and a listener are open, because an application can extend them and a data class
is always closed.

## Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is camelCase.

- **The in-place form is for a mutable object only.** A parameter is read-only, and a `String`, a number and a `Boolean`
  cannot change. Use the `get` form for them.
- **A `with` method returns the type of its contract.** Kotlin has no type for "the class of this object". A more specific
  contract declares the method again with its own type, because Kotlin permits an override to return a subtype.
- **The stream of an HTTP message has the byte methods.** A `String` holds characters and not bytes, so
  the contract adds them ([`HTTP.md`](../../projects/valkyrja/http/HTTP.md#the-stream)):

  ```kotlin
  fun getBytes(): ByteArray

  fun writeBytes(bytes: ByteArray): Int
  ```

## Overridable steps

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) says which class is open and which step an application replaces.

A Kotlin class and its methods are closed until each one says `open`. Write
`open` on the class and on every step. A method marked `override` is the
exception: it stays open until it says `final`. A companion object holds no
overridable step.

```kotlin
// Right — the class and the step are both open.
open class SlackNotifier : NotifierContract {
    protected open fun getText(message: String): String = message
}
```

## Structure taxonomy

**Konsist** enforces the shared taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)). It is the
Kotlin analog of ArchUnit.

A segment is a **lowercase** package, as in Java: `contract`, `provider`, `factory`, `constant`,
`exception`, `throwable`, `type`, `model`, `entity`, `security`, `command`, `attribute`. The suffix of
a name is the one of `STRUCTURE.md` (`*Contract`, `*ServiceProvider`, `*Exception`).

- **The segments are `abstract_` and `enum_`, for parity with Java.** Both words are modifiers in
  Kotlin, so each one is a valid name of a package there. Java reserves both, and the two ports share
  their packages. The rules for a _name_ still hold: no class name contains `Abstract` or `Enum`.
- **Kotlin has no trait**, so there is no `trait` segment. Share behavior through an `abstract class`.
  Kotlin permits a body on a method of an interface, and a contract never has one
  ([`CONTRACTS.md`](../../convention/CONTRACTS.md#what-a-contract-is)).
- **An attribute is an annotation** in an `attribute` package, as in Java.
