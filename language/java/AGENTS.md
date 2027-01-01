# AGENTS.md — Java (Layer 2)

Per-language guide for the **Java** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file only records the Java
**deltas**. The documents in `component/` and `convention/` are the reference, not
any port; build from those.

---

## Read before you start

| Before you                            | Read                                             |
| ------------------------------------- | ------------------------------------------------ |
| write a test, or close a coverage gap | [`TESTING.md`](TESTING.md)                       |
| add a provider, a route or a listener | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repos** are scaffolded from the **`project-template-java`** repo — the
  source of truth for repo/file/class structure (canonical rule: §3.9).
- **Package root:** `io.valkyrja` (the `sindri` build tool uses `io.sindri`).
  Components map to `io.valkyrja.<component>` (`container`, `http`, `cli`,
  `grpc`, `event`, `application`, `throwable`, …), with sub-packages by
  concern: `.contract` (interfaces), `.manager`/`.dispatcher`/… (impls),
  `.provider`, `.data`, `.attribute`.
- **Source:** `src/main/java/io/valkyrja/<component>/…`. Contracts named
  `*Contract`; the concrete implementation takes the bare name (`Router`,
  `Container`).
- **Java version:** the minimum that
  [`VERSION_SUPPORT.md`](../../convention/VERSION_SUPPORT.md) gives for the version
  line. The port uses the virtual threads of Project Loom for concurrency.
- **Source files:** every file starts with the license header, and the encoding is
  UTF-8.
- **Nullness:** JSpecify `@Nullable` marks each type that can be null. An
  unannotated type is non-null, and NullAway enforces it.
- **Open classes and overridable steps** follow
  [`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md).
- **Style:** mark each override `@Override`.
- **Records:** the registration data of a component (`ContainerData`, `EventData`,
  `HttpRoutingData`) and the application configs are **records**. A compact
  constructor copies each collection, so a caller cannot change the record later. A
  route, a parameter and a listener are open classes instead. An application can
  extend them, and Java does not let a class extend a record.
- **Bindings:** a binding takes a
  `BiFunction<ContainerContract, Map<String, Object>, T>` factory. The factory
  receives the container and the arguments of the caller. A provider's `publishers()`
  maps each `.class` token to a `Consumer<ContainerContract>` method reference, and
  that callback runs on the first resolution. Neither form uses reflection.

### Exceptions

All Valkyrja exceptions are **unchecked**: each one extends `RuntimeException`, so a
method declares no `throws` for it. An entry point can still declare the checked
exception that its server raises.

The root is the contract `ThrowableContract`. The bases are abstract, and each one
implements the root:

- `ValkyrjaRuntimeException` extends `java.lang.RuntimeException`.
- `ValkyrjaInvalidArgumentException` extends `java.lang.IllegalArgumentException`. It
  keeps the parity name, and it extends the native root.

Each component then has its own contract, such as `ContainerThrowable`, which extends
the root, and its abstract `Component*` exceptions. Only a concrete
`Component<Specific>Exception` is thrown. The root cannot extend
`java.lang.Throwable`, because that type is a class.
[`README.md`](README.md#catch-the-root) shows how to catch the root.
Detail: [`THROWABLES.md`](../../convention/THROWABLES.md).

### Method names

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

### Overridable steps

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

---

## Structure taxonomy

The cross-language taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)) is enforced by
**ArchUnit** (the PHPArkitect analog, run in the `archunit` CI build). Segments
are **lowercase** packages: `contract`, `provider`, `factory`, `constant`,
`exception`, `throwable`, `type`, `model`, `entity`, `security`, `command`,
`attribute`.

Java nuances:

- **Reserved words → trailing underscore.** `abstract` and `enum` are Java
  keywords and cannot be package names — use **`abstract_`** and **`enum_`** for
  those segments. The `STRUCTURE.md` _name_ rules still hold (an abstract
  class's name must not contain `Abstract`; an enum's must not contain `Enum`).
- **No traits.** Java has no trait construct, so there is no `trait` segment —
  share behavior via abstract classes. A contract never declares a `default`
  method ([`CONTRACTS.md`](../../convention/CONTRACTS.md#what-a-contract-is)).
- **Attributes → annotations.** The attribute marker is a Java annotation
  (`@interface`). An annotation type lives in the `attribute` package.
- **A route attribute's handler element is the class and the method name**
  ([`ATTRIBUTES.md`](../../convention/ATTRIBUTES.md)). An annotation element
  takes a constant only, so it holds no callable. The element is named for the
  route's field, and it is typed as the convenience annotation. It defaults to
  that annotation with an empty method name and `Void.class`, because an element
  is optional only where it carries a default.
- Name suffixes are identical to `STRUCTURE.md` (`*Contract`, `*ServiceProvider`,
  `*Exception`, `*Factory`, …).

---

## Tests

- **Location:** the JUnit build, `.github/ci/junit/src/test/java/`, and not the main source tree.
- **Packages:** `io.valkyrja.tests.{unit,functional,fixtures}.<ns>`. Never leave out `tests`.
- **Naming:** a test class is `final` and named `*Test`. A double is `final` and named
  `*Fixture`, and it keeps its type suffix (`PassThroughMiddlewareFixture`). An enum or an
  interface keeps the name of its kind.
- **Coverage: 100% (line and branch), never dropping.** Every code branch has a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## Build & CI tools (Gradle)

Build system is **Gradle (Kotlin DSL)**. Each tool runs from its own
`.github/ci/<tool>/` via delegated tasks. Check the root `build.gradle.kts` for
exact task names.

| Role                        | Tool                          | Task                              |
| --------------------------- | ----------------------------- | --------------------------------- |
| Formatting                  | Spotless (Google Java Format) | `spotlessApply` / `spotlessCheck` |
| Architecture enforcement    | ArchUnit                      | `archunit`                        |
| Static analysis + dead code | ErrorProne + NullAway         | `errorprone`                      |
| Limits on a method          | Checkstyle                    | `checkstyle`                      |
| Static analysis + security  | SpotBugs + FindSecBugs        | `spotbugs`                        |
| Automated migration         | OpenRewrite                   | (recipe-based)                    |
| Testing + coverage          | JUnit + JaCoCo                | `junit`                           |
| Mutation testing            | PIT                           | (on a schedule, outside the gate) |

**Scope:** Spotless, ArchUnit, Error Prone, Checkstyle, and SpotBugs all cover
**both** `src` and the JUnit test tree — each CI build compiles the tests as well as `src`, and
the `source-paths` input of the `tools` job in `.github/workflows/ci.yml` names both paths. The deliberate exceptions:

- **NullAway is `src`-only.** The tests pass `null` on purpose to reach the
  defensive guards the framework exists to provide (§3 requires synthetic inputs
  for guards normal input cannot reach), so enforcing it would mean deleting the
  tests that hold branch coverage at 100%. Every other Error Prone check applies
  to the tests.
- **SpotBugs uses a separate filter for the tests**
  (`spotbugs-exclude-test.xml`), so a JUnit or fixture idiom excluded there can
  never loosen the framework's own analysis.

Note that Java has **no** type-checking gap to close: `javac` compiles the tests
as a precondition of running them, so an untyped test cannot exist. Do not port
the TypeScript framing here — that gap exists because Vitest strips types without
checking them.

### Why these tools

- **Error Prone and SpotBugs** overlap in part, and the port needs both. Error Prone runs in the compiler, so it finds an
  error before a class file exists. SpotBugs reads the class files, and it finds other patterns, such as an error of
  concurrency.
- **NullAway** is a check of Error Prone, and **FindSecBugs** is a plugin of SpotBugs. FindSecBugs adds the security
  checks. Neither one is a separate tool.
- **Error Prone finds dead private code only**, with `UnusedMethod`, `UnusedVariable` and `UnusedNestedClass`. Each one is a
  warning by default, so set it to `ERROR`. No tool of the port finds unused public code.
- **Checkstyle** has the limits on a method: `MethodLength` and `CyclomaticComplexity`.
- **OpenRewrite** is the equivalent of Rector. It applies a recipe for an upgrade of the Java version or of a library.
- **PIT** changes the class files, and not the source.

### Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the limits.

**Checkstyle** allows 150 lines by default, and it counts the line of each brace.
Set `max` to 27. Set `countEmpty` to `false`, which leaves out each blank line, each
line comment and each block comment. Its `CyclomaticComplexity` allows 10 by
default.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).**
`./gradlew ci` runs the full gate: `spotlessCheck` → `archunit` → `errorprone` →
`checkstyle` → `spotbugs` → `junit` (JaCoCo 100%). Use `./gradlew spotlessApply` to auto-format.

---

## Java-specific notes

- **Framework source shipping:** Java must publish a `-sources.jar`, because `sindri`
  reads the source of each framework provider. The compiled jar holds no source, so
  the consumer adds the sources jar to the classpath of `sindri`. The framework
  itself never reads source, with or without the cache.
- **`sindri` (build tool)** is a Cli application that reads source with JavaParser. It
  reads the config, the provider tree and the route annotations, and it writes the
  cache data classes. It is a development tool only, and the framework has no
  dependency on a parser or a code generator. [`README.md`](README.md#why-sindri-is-not-an-annotation-processor)
  says why it is not an annotation processor.
- **Runtime entry adapters.** The worker entries for the servlet and embedded
  runtimes live in `io.valkyrja.http.application.entry.<runtime>` and
  `io.valkyrja.grpc.application.entry.<runtime>`. The runtimes are `jetty`, `netty`
  and `tomcat`. Each entry is a thin subclass of that protocol's `WorkerApp`.
- **The default HTTP entry.** `io.valkyrja.http.application.entry.App` serves HTTP on
  the JDK `HttpServer`. That server is part of the JDK, so the entry needs no extra
  dependency. It is therefore the default, and not one more runtime with a directory
  of its own.
- **The query, the form, the cookies and the uploaded files.** The value lists of
  [`HTTP.md`](../../component/http/HTTP.md) match the parameter map of the servlet API,
  which also maps a name to all its values. Do not build a collection from that map,
  because it merges the query and the form. The `Map` contract promises no order, and
  the collection must keep the names in the order each name first appears. So use a
  `LinkedHashMap`, and never `Map.of`, `Map.copyOf` or a `HashMap`.
- **Optional adapters.** Each runtime SDK is declared **`compileOnly`**: `jetty-server`,
  `jetty-ee10-servlet`, `netty-codec-http`, `tomcat-embed-core`, `grpc-api`, and the
  gRPC transports `grpc-servlet-jakarta` and `grpc-netty-shaded`. This is the Gradle form of Composer's
  `suggest`. A `compileOnly` dependency is not transitive, and the published POM does
  not name it. So a consumer pulls only the runtime that it uses, and adds that SDK as
  `implementation` in its own build. Core builds, and a consumer can use it, with no
  runtime on the runtime classpath. Every CI build that compiles `src` must declare
  the same `compileOnly` dependencies.
- **Dynamic route regexes: native anchors, and the test guards.** Java stores the match
  regex of a dynamic route as a Java-native anchored pattern (`^…$`), and not as a
  PCRE-delimited one (`/^…$/`). `java.util.regex.Pattern` takes no delimiters, so it
  would read the slashes as literal characters.

  Java computes that regex in `HttpRouteAttributeReader`, a layer **above** the
  generator. A golden snapshot of the generator therefore cannot reach the production
  path. So Java carries these guards:
  - The golden test gives the dynamic route a regex that the framework `Processor`
    computes.
  - `GenerateDataFromConfigCommandTest` pins the full escaped regex from end to end.

  Keep every guard, also when you line up the test suite with the suite of another
  port. One guard is enough only where the generator computes the regex itself. An
  assertion on a fragment, such as `(?<id>…)` alone, replaces no guard. The
  delimiters on both sides of the fragment can change, and that assertion still
  passes. A dependency update can bring in such a change.

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md).
