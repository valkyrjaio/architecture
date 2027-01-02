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

Every exception is **unchecked**, so a method declares no `throws` for it. An entry point can declare the checked
exception that its server raises. The root is the interface `ThrowableContract`, and each component has its own
contract, such as `ContainerThrowable`. `ValkyrjaInvalidArgumentException` extends `IllegalArgumentException`. The
framework bases are abstract, and so are the two bases of each component, such as `ContainerRuntimeException` and
`ContainerInvalidArgumentException`. Throw a concrete `Component<Specific>Exception` only, which extends one of the
two.

A `catch` cannot name the root. [`README.md`](README.md#1-throwables) has the detail, and it shows how to catch the root.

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

- **`sindri`** is a dev-only Cli application that reads source with JavaParser. It needs the `-sources.jar` of the framework
  ([detail](README.md#6-sindri--cache-generation)).
- **Entries:** `App` is the default HTTP entry, a worker on the `HttpServer` of the JDK. The entry of another runtime lives in
  `entry.<runtime>`, and `entry.cgi.CgiApp` serves one request ([detail](README.md#10-entries)).
- **Optional adapters:** declare each runtime SDK as `compileOnly`, in every CI build that compiles `src`
  ([detail](README.md#the-sdk-of-a-runtime-is-optional)).
- **Request data:** use a `LinkedHashMap`, and never the parameter map of the servlet API
  ([detail](README.md#11-request-data)).
- **Route regexes:** native anchors, and no delimiters. Keep both test guards ([detail](README.md#12-route-regexes)).

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md).
