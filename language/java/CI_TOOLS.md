# CI tools in the Java port

[`CI_TOOLS.md`](../../convention/CI_TOOLS.md) says what the gate of every port must check, and it
compares the tools of the ports. This document names the tools of the Java port, and it says why the
port has each one, how to run it, and how to configure it.

---

## Run a tool

Gradle builds the port, with the Kotlin DSL. Each tool runs from its own `.github/ci/<tool>/` through a
delegated task. The root `build.gradle.kts` has the exact names of the tasks. Gradle keeps the
dependencies in its own cache, outside the repository, so `.gitignore` names no dependency directory.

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

### The tools check the tests too

Spotless, ArchUnit, Error Prone, Checkstyle and SpotBugs cover **both** `src` and the JUnit test tree.
Each CI build compiles the tests as well as `src`, and the `source-paths` input of the `tools` job in
`.github/workflows/ci.yml` names both paths. These exceptions are deliberate:

- **NullAway checks `src` only.** The tests pass `null` on purpose, to reach the defensive guards of
  the framework that normal input cannot reach. With NullAway on the tests, the port would have to
  delete the tests that hold the branch coverage at 100%. Every other Error Prone check applies to
  the tests.
- **SpotBugs uses a separate filter for the tests** (`spotbugs-exclude-test.xml`). So an idiom of JUnit
  or of a fixture that this filter excludes never loosens the analysis of the framework.

Java has **no** gap in the type checks to close. `javac` compiles the tests before they run, so a test
without types cannot exist. Do not copy the reasoning of TypeScript here. That gap exists because
Vitest removes the types and does not check them.

## Why these tools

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

## Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the
limits: 25 lines, and a complexity of 10.

**Checkstyle** allows 150 lines by default, and it counts the line of each brace. Set `max` to 27.
Set `countEmpty` to `false`, which leaves out each blank line, each line comment and each block
comment. Its `CyclomaticComplexity` allows 10 by default.

## The gate

**Every check green, all tests pass, coverage 100% (line and branch).**
`./gradlew ci` runs the full gate: `spotlessCheck` → `archunit` → `errorprone` →
`checkstyle` → `spotbugs` → `junit` (JaCoCo 100%). Use `./gradlew spotlessApply` to auto-format.
