# AGENTS.md — Kotlin (Layer 2)

Per-language guide for the **Kotlin** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file records the Kotlin
**deltas**. The documents in `component/` and `convention/` are the reference;
build from those, adapting to
Kotlin idiom.

> **Brand-new port — no Kotlin repos exist yet.** The **first task** is to create
> **`project-template-kotlin`**, which will **mirror
> [`project-template-java`](https://github.com/valkyrjaio/project-template-java)
> very closely** — same layout, packages, and provider contracts — swapping in
> Kotlin idiom only where it clearly wins (`data class`, `object`,
> Gradle Kotlin DSL). Once it exists it is the structural source of truth every
> other Kotlin repo is scaffolded from (canonical rule: §3.9). Until then there is
> **no** structural source of truth — do not hand-assemble repos.
>
> **Provisional.** Kotlin is "nearly free from Java" and shares the JVM runtime,
> package root, and provider contracts. Until a Kotlin decision doc exists, the
> **Java guide is the interim reference** — read [`java/AGENTS.md`](../java/AGENTS.md)
> alongside this file; Kotlin follows it except where noted. Record Kotlin-only
> decisions here as they are made.

---

## Layout & naming

- **New repos** are scaffolded from **`project-template-kotlin`** (once created —
  see the note above) — the source of truth for repo/file/class structure
  (canonical rule: §3.9).
- **Package root:** `io.valkyrja` (shared with Java; JVM interop). Components map
  to lowercase packages exactly as Java.
- **Contracts:** `interface` named `*Contract`. **Abstract** → `abstract class`;
  **enums** → `enum class`; immutable data objects → `data class` (the
  Java-record equivalent).
- **Open classes and overridable steps** follow
  [`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#kotlin).
- **No traits.** Share behavior via `abstract class` or interface default
  methods.
- Every file starts with the license header.

### Exceptions

All exceptions are **unchecked** (Kotlin has no checked exceptions). Framework
base `ValkyrjaInvalidArgumentException : IllegalArgumentException` (parity name,
native root), then abstract `Component*` → concrete
`Component<Specific>Exception`. Detail: [`THROWABLES.md`](../../convention/THROWABLES.md).

---

## Structure taxonomy

The cross-language taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)) is enforced by
**Konsist** (Kotlin's ArchUnit analog). Segments are **lowercase** packages, same
as Java: `contract`, `provider`, `factory`, `constant`, `exception`, `throwable`,
`type`, `model`, `entity`, `security`, `command`.

Kotlin nuances:

- **Reserved words → trailing underscore, for JVM/Java parity.** Use
  **`abstract_`** and **`enum_`** as package segments (matching Java, since the two
  share packages). `abstract`/`enum` are Kotlin soft-keywords and could be
  backtick-escaped, but `_` keeps parity with the Java port. The
  `STRUCTURE.md` _name_ rules still hold (no `Abstract`/`Enum` in the class
  name).
- **No traits** — no `trait` segment.
- **Attributes → annotations** in an `annotation` package.
- Name suffixes match `STRUCTURE.md` (`*Contract`, `*ServiceProvider`,
  `*Exception`, …).

---

## Tests

- **Layout:** mirror the Java port — tests in the JUnit CI build under
  `io.valkyrja.tests.{unit,functional,fixtures}`, parallel packages, class names
  `<Class>Test`; reusable doubles in `io.valkyrja.tests.fixtures.*`, suffixed
  `*Fixture`.
- **Framework:** JUnit 5; **MockK** for idiomatic Kotlin mocking (Mockito also
  interops).
- **Coverage:** **Kover** (or JaCoCo) — **100% (line and branch), never
  dropping**; every code branch has a test.

---

## Build & CI tools (Gradle)

Build system is **Gradle (Kotlin DSL)** on the JVM (Java 21). Each tool runs from
`.github/ci/<tool>/` as in the Java port.

| Role                     | Tool                  | Notes                                                                  |
| ------------------------ | --------------------- | ---------------------------------------------------------------------- |
| Formatting               | ktlint (via Spotless) | Kotlin official style                                                  |
| Static analysis / style  | detekt                | Kotlin static analysis                                                 |
| Limits on a method       | detekt                | `LongMethod`, `CyclomaticComplexMethod`                                |
| Dead code                | detekt                | `UnusedPrivateClass`, `UnusedPrivateFunction`, `UnusedPrivateProperty` |
| Security analysis        | Semgrep               | scans the source for insecure patterns                                 |
| Architecture enforcement | Konsist               | ArchUnit analog                                                        |
| Automated migration      | OpenRewrite           | shared with Java                                                       |
| Testing + coverage       | JUnit 5 + Kover       | 100% line and branch                                                   |

- **Build tool (`sindri-kotlin`):** a Cli application, as in Java. It parses Kotlin
  source, reads the config, the provider tree and the route annotations, and writes the
  cache data classes. Dev-only; the framework has zero AST/build deps. The Java
  `sindri` cannot do this work, because its parser reads Java source only.

  These alternatives are rejected:
  - **KSP (Kotlin Symbol Processing).** KSP gives the tool each declaration with its
    types resolved, in the same build step as the compiler. It gives no function body,
    so the tool cannot read the list that a provider method returns.
  - **An annotation processor.** It cannot read the source of a framework provider, and
    it cannot write an existing data class again. The
    [Java notes](../java/README.md) give the full comparison.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate: ktlint/Spotless → detekt → Konsist → Semgrep → JUnit + Kover (100%).

---

Interim reference: [`java/AGENTS.md`](../java/AGENTS.md),
[`java/PROVIDER_CONTRACTS.md`](../java/PROVIDER_CONTRACTS.md). Kotlin appears in
[`PORTS.md`](../../convention/PORTS.md) as a future JVM port.
