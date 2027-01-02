# Conventions in the Java port

The documents in [`convention/`](../../convention/) hold the rules that every port shares. This
document says how the Java port writes them: where a file lives, what a method is named, how a step
stays open, and how each segment is spelled.

---

## Layout

The `project-template-java` repository is the source of truth for the structure of a repository, a file and a class.
Scaffold each new repository from it.

- **The package root is `io.valkyrja`.** The build tool `sindri` uses `io.sindri`. A component is
  `io.valkyrja.<component>`, such as `container`, `http`, `cli`, `grpc`, `event`, `application` and
  `throwable`.
- **A sub-package holds one concern:** `.contract` holds the interfaces, `.manager`, `.dispatcher`
  and the like hold the implementations, and `.provider`, `.data` and `.attribute` hold what they
  name.
- **The source is in `src/main/java/io/valkyrja/<component>/`.** A contract is named `*Contract`, and
  the concrete implementation takes the bare name (`Router`, `Container`).
- **The Java version is the minimum** that
  [`VERSION_SUPPORT.md`](../../convention/VERSION_SUPPORT.md) gives for the version line. The port
  uses the virtual threads of Project Loom for concurrency.
- **Every file starts with the license header**, and its encoding is UTF-8.
- **JSpecify `@Nullable` marks each type that can be null.** A type without it is never null, and
  NullAway enforces this.
- **`@Override` marks each override.** An override has no doc comment, because Javadoc then shows the one of the
  contract.

### Unique provider names

A provider has the same name in every port, and the name is unique in the framework. The generated cache of Java does not
need that, because it writes the full name of each provider. A hand-written file does, because one file cannot import two
classes with the same simple name.
[`PROVIDERS.md`](../../convention/PROVIDERS.md#the-forcing-function) gives the rule.

### Records

The registration data of a component (`ContainerData`, `EventData`, `HttpRoutingData`) and the
application configs are **records**. A compact constructor copies each collection, so a caller cannot
change the record later.

A route, a parameter and a listener are open classes instead. An application can extend them, and
Java does not let a class extend a record.

### Bindings

A binding takes a `BiFunction<ContainerContract, Map<String, Object>, T>` factory. The factory
receives the container and the arguments of the caller. `publishers()` of a provider maps each
`.class` token to a `Consumer<ContainerContract>` method reference, and that publisher runs on the
first resolution. Neither form uses reflection.

## Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is camelCase.

- **The in-place form is for a mutable object only.** Java passes the reference by value, and a `String`, a number and a
  `boolean` cannot change. Use the `get` form for them:

  ```java
  // Wrong — the caller's string does not change.
  void parsePath(String path);

  // Right
  String getParsedPath(String path);
  ```

- **A `with` method returns the type of its contract.** Java has no type for "the class of this object". A more specific
  contract declares the method again with its own type, because Java permits an override to return a subtype.
- **The stream of an HTTP message has the byte methods.** A `String` holds characters and not bytes, so
  the contract adds them ([`HTTP.md`](../../projects/valkyrja/http/HTTP.md#the-stream)):

  ```java
  byte[] getBytes();

  int writeBytes(byte[] bytes);
  ```

## Overridable steps

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) says which class is open and which step an application replaces.

A static method in a subclass hides the static method of the base. A call inside
the base class still runs the method of the base. So a step that an application
replaces is never a static method. Mark each override `@Override`, because the
compiler then rejects a static method that only hides.

```java
// Wrong — OrdersNotifier.getText() hides this method, and send() never calls it.
protected static String getText(String message)
```

```java
// Right — an instance method, so the call reaches the override.
protected String getText(String message)
```

The steps of an entry point follow the same rule:

```java
// Right — run() is an instance method, so it reaches each step of OrdersApp.
new OrdersApp().run(new Config());
```

## Structure taxonomy

**ArchUnit** enforces the shared taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)), in the
`archunit` build of the CI. It is the Java analog of PHPArkitect.

A segment is a **lowercase** package: `contract`, `provider`, `factory`, `constant`, `exception`,
`throwable`, `type`, `model`, `entity`, `security`, `command`, `attribute`. The suffix of a name is
the one of `STRUCTURE.md` (`*Contract`, `*ServiceProvider`, `*Exception`, `*Factory`).

- **A reserved word takes a trailing underscore.** `abstract` and `enum` are keywords, so they cannot
  be package names. The segments are `abstract_` and `enum_`. The rules for a _name_ still hold: the
  name of an abstract class must not contain `Abstract`, and the name of an enum must not contain
  `Enum`.
- **Java has no trait**, so there is no `trait` segment. Share behavior through an abstract class. A
  contract never declares a `default` method
  ([`CONTRACTS.md`](../../convention/CONTRACTS.md#what-a-contract-is)).
- **An attribute is an annotation** (`@interface`), and it lives in the `attribute` package.
- **The handler element of a route attribute holds the class and the method name**
  ([`ATTRIBUTES.md`](../../convention/ATTRIBUTES.md)). An annotation element takes a constant only, so
  it holds no callable. The element has the name of the field of the route, and its type is the
  convenience annotation. Its default is that annotation with an empty method name and `Void.class`,
  because an element is optional only where it carries a default.
