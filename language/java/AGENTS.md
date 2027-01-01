# AGENTS.md — Java (Layer 2)

Per-language guide for the **Java** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file only records the Java
**deltas**. The documents in `component/` and `convention/` are the reference, not
any port; build from those.

---

## Read before you start

| Before you                                   | Read                                             |
| -------------------------------------------- | ------------------------------------------------ |
| add a class, a method or an overridable step | [`CONVENTIONS.md`](CONVENTIONS.md)               |
| write a test, or close a coverage gap        | [`TESTING.md`](TESTING.md)                       |
| change a CI tool, or read one of its errors  | [`CI_TOOLS.md`](CI_TOOLS.md)                     |
| publish a package or a Gradle plugin         | [`RELEASING.md`](RELEASING.md)                   |
| add a provider, a route or a listener        | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repositories:** scaffold each one from `project-template-java`, the source of truth for the
  structure.
- **Package root:** `io.valkyrja.<component>`, in `src/main/java/`. `sindri` uses `io.sindri`.
- **Source files:** UTF-8, with the license header.
- **Nullness:** `@Nullable` of JSpecify marks a type that can be null. NullAway enforces it.
- **Overrides:** `@Override`.
- **Records:** the registration data and the configs are records, and their constructor copies each
  collection. A route, a parameter and a listener are open classes.
- **Bindings:** a factory takes the container and the arguments of the caller. It uses no reflection.
- **Detail:** [`CONVENTIONS.md`](CONVENTIONS.md).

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

The in-place form is for a mutable object only, so use the `get` form for a `String`, a number and a
`boolean`. A `with` method returns the type of its contract.

[`CONVENTIONS.md`](CONVENTIONS.md#method-names) gives the reasons and the examples.

### Overridable steps

A step is a `protected` instance method, and never a static one. A static method in a subclass only
hides the method of the base, so the base never calls it. A step of an entry point is `public`.

[`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps) has the detail.

---

## Structure taxonomy

ArchUnit enforces the taxonomy. Segments are lowercase packages. `abstract` and `enum` are keywords, so the
segments are `abstract_` and `enum_`. Java has no `trait` segment, and a contract never declares a
`default` method. An attribute is an annotation in the `attribute` package.

[`CONVENTIONS.md`](CONVENTIONS.md#structure-taxonomy) gives each segment.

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

## CI tools

Each tool is a Gradle task. The root `build.gradle.kts` has the names. A method has at most 25 lines
and a complexity of 10. [`CI_TOOLS.md`](CI_TOOLS.md) names each tool, and it says why the port has
it.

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
