# AGENTS.md — Java (Layer 2)

Per-language guide for the **Java** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file only records the Java
**deltas**. The documents in `component/` and `convention/` are the reference, not
any port; build from those.

---

## Layout & naming

- **New repos** are scaffolded from the **`project-template-java`** repo — the
  source of truth for repo/file/class structure (canonical rule: §3.9).
- **Package root:** `io.valkyrja` (the `sindri` build tool uses `io.sindri`).
  Components map to `io.valkyrja.<component>` (`container`, `http`, `cli`,
  `dispatch`, `event`, `application`, `throwable`, …), with sub-packages by
  concern: `.contract` (interfaces), `.manager`/`.dispatcher`/… (impls),
  `.provider`, `.data`, `.annotation`.
- **Source:** `src/main/java/io/valkyrja/<component>/…`. Contracts named
  `*Contract`; the concrete implementation takes the bare name (`Router`,
  `Container`).
- **Java version:** 21 (Project Loom virtual threads). Every file starts with the
  license header; UTF-8 enforced; JSpecify nullness annotations (`@Nullable` /
  `@NonNull`) for static analysis.
- **Open classes and overridable steps** follow
  [`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#java).
- **Style:** overrides `@Override`; framework data
  classes are **records** (compact constructors for defensive copying); deferred
  bindings are `Function<ContainerContract, ?>` lambdas — no reflection;
  `@Provides(Contract.class)` marks provider methods (runtime retention).

### Exceptions

All Valkyrja exceptions are **unchecked** (extend `RuntimeException`), no `throws`
declarations. Framework base `ValkyrjaInvalidArgumentException extends
java.lang.IllegalArgumentException` (keeps the parity name, extends the native
root). Then abstract `Component*` → concrete `Component<Specific>Exception`.
Detail: [`THROWABLES.md`](../../convention/THROWABLES.md).

---

## Structure taxonomy

The cross-language taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)) is enforced by
**ArchUnit** (the PHPArkitect analog, run in the `archunit` CI build). Segments
are **lowercase** packages: `contract`, `provider`, `factory`, `constant`,
`exception`, `throwable`, `type`, `model`, `entity`, `security`, `command`.

Java nuances:

- **Reserved words → trailing underscore.** `abstract` and `enum` are Java
  keywords and cannot be package names — use **`abstract_`** and **`enum_`** for
  those segments. The `STRUCTURE.md` _name_ rules still hold (an abstract
  class's name must not contain `Abstract`; an enum's must not contain `Enum`).
- **No traits.** Java has no trait construct, so there is no `trait` segment —
  share behavior via abstract classes or interface `default` methods.
- **Attributes → annotations.** The attribute marker is a Java annotation
  (`@interface`); annotation types live in an `annotation` package.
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

- **Location:** tests live in the **JUnit CI build**, not the main source tree:
  `.github/ci/junit/src/test/java/io/valkyrja/`.
- **Packages mirror the PHP taxonomy** under the `tests` root (§6), in a
  **parallel** package (prefer testing through the public API):
  - `io.valkyrja.tests.unit.<ns>` — unit tests, `<Class>Test`
  - `io.valkyrja.tests.functional.<ns>` — functional tests
  - `io.valkyrja.tests.fixtures.<ns>` — reusable concrete doubles / marker types,
    named `*Fixture`
  - (use the repo's own root where applicable, e.g. `io.sindri.tests.unit.*`)
- The `tests` segment is not optional. A Java package is a global identifier, so
  without it a fixture package is indistinguishable by name from a framework one.
- If a test genuinely needs package-private access, place just that test in the
  source package instead — it stays outside `io.valkyrja.tests.*` by necessity,
  and it is the only thing that may.
- **Framework:** JUnit 5 (`junit-jupiter`) + **Mockito** for stubbing _contracts_;
  port concrete PHP `Fixtures` doubles to real Java classes under
  `io.valkyrja.tests.fixtures.*`.
- **Naming:** concrete test classes are `final` and named `*Test`; everything
  under `fixtures` is `final` and suffixed `*Fixture` (enums, interfaces, and
  records keep their own type naming, which supersedes the fixture marker). A
  type suffix is kept and `Fixture` appended — `PassThroughMiddlewareFixture`,
  matching PHP's `RouteMatchedMiddlewareFixture`.
- **Enforcement:** ArchUnit, in `TestArchitectureTest` — a rule set distinct from
  the `src` rules, which do not apply to the test tree and produce only false
  positives if pointed at it (tests legitimately depend on `io.grpc`, unit paths
  mirror `src` into `contract` packages, and a test of the `enum_` package is
  named for it).
- **Coverage:** **JaCoCo — 100% (line and branch), never dropping** — every code
  branch has a test. Exclude only Java-only, non-unit-testable infra (e.g.
  `**/benchmark/**`, some `entry/*` adapters).

---

## Build & CI tools (Gradle)

Build system is **Gradle (Kotlin DSL)**. Each tool runs from its own
`.github/ci/<tool>/` via delegated tasks. Check the root `build.gradle.kts` for
exact task names.

| Role                        | Tool                          | Task                              |
| --------------------------- | ----------------------------- | --------------------------------- |
| Formatting                  | Spotless (Google Java Format) | `spotlessApply` / `spotlessCheck` |
| Architecture enforcement    | ArchUnit                      | `archunit`                        |
| Static analysis + dead code | ErrorProne + NullAway         | (compile-time)                    |
| Limits on a method          | Checkstyle                    | `checkstyle`                      |
| Static analysis + security  | SpotBugs + FindSecBugs        | (bytecode)                        |
| Automated migration         | OpenRewrite                   | (recipe-based)                    |
| Testing + coverage          | JUnit 5 + JaCoCo              | `junit`                           |

**Scope:** Spotless, ArchUnit, Error Prone, Checkstyle, and SpotBugs all cover
**both** `src` and the JUnit test tree — each CI build compiles the tests as well as `src`, and
each job's `files:` filter watches both paths. Two deliberate exceptions:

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

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).**
`./gradlew ci` runs the full gate: `spotlessCheck` → `archunit` → ErrorProne →
`checkstyle` → SpotBugs → `junit` (JaCoCo 100%). Use `./gradlew spotlessApply` to auto-format.

---

## Java-specific notes

- **Framework source shipping:** Java must publish a `-sources.jar` as a required
  build dependency (the cache-optional runtime needs source available).
- **`sindri` (build tool)** uses the Trees API + JavaPoet as an annotation
  processor to read `@Handler`/`@Provides` and generate the cache data
  classes. Dev-only; the framework has zero AST/build deps.
- **Runtime entry adapters.** The worker entries for the servlet / embedded
  runtimes live in `io.valkyrja.http.application.entry.<runtime>` and
  `io.valkyrja.grpc.application.entry.<runtime>` (`jetty`, `netty`, `tomcat`,
  plus the built-in JDK `exchange`), each a thin subclass of that protocol's
  `WorkerApp`. Their runtime SDKs (jetty-server, netty-codec-http,
  tomcat-embed-core, the grpc-servlet / grpc-netty transports) are declared
  **`compileOnly`** — the **"optional adapter" philosophy** (the Gradle analog of
  PHP's Composer `suggest`): non-transitive, absent from the published POM, so a
  consumer pulls only the runtime it actually uses and adds that SDK's
  `implementation` in its own build. Core still builds and is consumable with none
  of them on the runtime classpath; the JDK `HttpServer` (`exchange`) needs no extra
  dependency and is the zero-dependency default. Every CI build that compiles `src`
  therefore also declares these `compileOnly`. Adapters whose `run()` starts a
  blocking, non-daemon server are excluded from JaCoCo (they can't reach full branch
  coverage without hanging the test JVM); the reusable logic they build on
  (each protocol's `WorkerApp`, and `GrpcBridge`) is covered directly.
- **Dynamic route regexes: native anchors, and two test guards.** Java stores a
  dynamic route's match regex as a Java-native anchored pattern (`^…$`), not the PHP
  reference's PCRE-delimited `/^…$/` — `java.util.regex.Pattern` takes no delimiters
  and would read those slashes as literal characters. TypeScript made the same move;
  PHP keeps its delimiters. The consequence for `sindri` is structural: Java
  precomputes that regex in `HttpRouteAttributeReader`, a layer **above** the
  generator, whereas PHP and TypeScript compute it inside
  `AstHttpDataFileGenerator` by calling the framework `Processor`. A
  generator-level golden snapshot therefore sits on the production path in those
  ports but cannot reach it in Java. Java consequently carries **two** guards where
  the others carry one — its golden feeds the dynamic route a `Processor`-computed
  regex, and `GenerateDataFromConfigCommandTest` additionally pins the full escaped
  regex end-to-end. **This asymmetry is deliberate**; do not collapse it into
  parity when lining the ports' test suites up side by side. A fragment assertion
  (matching only `(?<id>…)`) is not a substitute for either: it survives the
  framing changing on both sides of it, which is exactly how a delimiter change
  once rode through a dependency bump unnoticed.

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md).
