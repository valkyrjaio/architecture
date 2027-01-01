# Testing in the Java port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the Java port writes and runs its tests.

---

## The test tree

- **Location:** tests live in the **JUnit CI build**, not the main source tree:
  `.github/ci/junit/src/test/java/io/valkyrja/`. The starter application has a second
  build, `.github/ci/sindri-junit/`. Its tests run against the data classes that
  `sindri` generates.
- **Packages follow the shared taxonomy** under the `tests` root, in a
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

## Names and doubles

- **Framework:** JUnit (`junit-jupiter`) + **Mockito** for stubbing _contracts_;
  port concrete PHP `Fixtures` doubles to real Java classes under
  `io.valkyrja.tests.fixtures.*`.
- **Naming:** concrete test classes are `final` and named `*Test`; everything
  under `fixtures` is `final` and suffixed `*Fixture` (an enum and an interface
  keep their own type naming, which supersedes the fixture marker). A record takes
  the suffix. A type suffix is kept and `Fixture` appended — `PassThroughMiddlewareFixture`,
  matching PHP's `RouteMatchedMiddlewareFixture`.

## The architecture rules of the tests

ArchUnit enforces the test tree, in `TestArchitectureTest`. This rule set is distinct from the
rules for `src`. Those rules report only false positives in the test tree, for these reasons:

- A test can depend on `io.grpc`.
- A unit path mirrors `src`, so it holds `contract` packages.
- A test of the `enum_` package has the name of that package.

## Coverage

- **Coverage:** **JaCoCo — 100% (line and branch), never dropping** — every code
  branch has a test. Exclude only Java-only, non-unit-testable infra (e.g.
  `**/benchmark/**`, some `entry/*` adapters). The list
  `coverageExclusions` in the JUnit build names each one, so the report and the gate
  measure the same classes.
- **Coverage of the entries.** JaCoCo excludes an entry whose `run()` starts a
  blocking, non-daemon server. A test cannot reach full branch coverage there without
  a test JVM that never ends. The tests cover the logic that the entries share
  directly: each protocol's `WorkerApp`, and `GrpcBridge`.
