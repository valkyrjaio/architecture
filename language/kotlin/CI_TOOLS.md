# CI tools in the Kotlin port

[`CI_TOOLS.md`](../../convention/CI_TOOLS.md) says what the gate of every port must check, and it
compares the tools of the ports. This document names the tools of the Kotlin port, and it says why the
port has each one, how to run it, and how to configure it.

---

## Run a tool

Gradle builds the port, with the Kotlin DSL. It runs on the JVM, with the minimum Java version of the
Java port. Each tool runs from `.github/ci/<tool>/`, as in the Java port. Gradle keeps the
dependencies in its own cache, outside the repository, so `.gitignore` names no dependency directory.

| Role                     | Tool                  | Notes                                                                  |
| ------------------------ | --------------------- | ---------------------------------------------------------------------- |
| Formatting               | ktlint (via Spotless) | Kotlin official style                                                  |
| Static analysis / style  | detekt                | Kotlin static analysis                                                 |
| Limits on a method       | detekt                | `LongMethod`, `CyclomaticComplexMethod`                                |
| Dead code                | detekt                | `UnusedPrivateClass`, `UnusedPrivateFunction`, `UnusedPrivateProperty` |
| Security analysis        | Semgrep               | scans the source for insecure patterns                                 |
| Architecture enforcement | Konsist               | ArchUnit analog                                                        |
| Automated migration      | OpenRewrite           | shared with Java                                                       |
| Testing + coverage       | JUnit + Kover         | 100% line and branch                                                   |

## The build tool

`sindri-kotlin` is a Cli application, as in Java. It parses Kotlin source, reads the config, the
provider tree and the route annotations, and writes the cache data classes. The tool is for
development only, and the framework has no AST dependency and no build dependency. The Java `sindri`
cannot do this work, because its parser reads Java source only.

These alternatives are rejected:

- **KSP (Kotlin Symbol Processing).** KSP gives the tool each declaration with its
  types resolved, in the same build step as the compiler. It gives no function body,
  so the tool cannot read the list that a provider method returns.
- **An annotation processor.** It cannot read the source of a framework provider, and
  it cannot write an existing data class again. The
  [Java notes](../java/README.md) give the full comparison.

## Why these tools

- **detekt finds dead private code only**, so no tool of the port finds unused public code.
- **OpenRewrite and JUnit** are the tools of the Java port. OpenRewrite reads Kotlin source, and JUnit runs the compiled
  tests.

## Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the
limits: 25 lines, and a complexity of 10.

**detekt** allows more by default. Set `allowedLines` to 25, and `allowedComplexity` to 10.

## The gate

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate: ktlint/Spotless → detekt → Konsist → Semgrep → JUnit + Kover (100%).
