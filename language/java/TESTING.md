# Testing in the Java port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the Java port writes and runs its tests.

---

## The test tree

- **The tests live in the JUnit build**, and not in the main source tree:
  `.github/ci/junit/src/test/java/io/valkyrja/`. The starter application has a second build,
  `.github/ci/sindri-junit/`. Its tests run against the data classes that `sindri` generates.
- **The packages follow the shared taxonomy** under the `tests` root, in a package that is parallel
  to the source:

  | Package                             | Holds                                                   |
  | ----------------------------------- | ------------------------------------------------------- |
  | `io.valkyrja.tests.unit.<ns>`       | the unit tests, named `<Class>Test`                     |
  | `io.valkyrja.tests.functional.<ns>` | the functional tests                                    |
  | `io.valkyrja.tests.fixtures.<ns>`   | the reusable doubles and marker types, named `*Fixture` |

  Another repository uses its own root, such as `io.sindri.tests.unit.*`.

- **Never leave out the `tests` segment.** A Java package is a global identifier. Without the
  segment, the name of a fixture package looks like the name of a framework package.
- **Test through the public API where you can.** When a test needs package-private access, put only
  that test in the source package. Nothing else may live outside `io.valkyrja.tests.*`.

## Names and doubles

- **JUnit (`junit-jupiter`) runs the tests, and Mockito makes the stub of a _contract_.** Port a
  concrete double of the PHP `Fixtures` to a real Java class under `io.valkyrja.tests.fixtures.*`.
- **A concrete test class is `final`**, and it is named `*Test`.
- **Each class under `fixtures` is `final`, and it has the suffix `Fixture`.** A record takes the
  suffix too. An enum and an interface keep the name of their kind instead.
- **A double keeps its type suffix, and `Fixture` follows it.** `PassThroughMiddlewareFixture` is an
  example, and it matches `RouteMatchedMiddlewareFixture` in PHP.

## The architecture rules of the tests

ArchUnit enforces the test tree, in `TestArchitectureTest`. This rule set is distinct from the
rules for `src`. Those rules report only false positives in the test tree, for these reasons:

- A test can depend on `io.grpc`.
- A unit path mirrors `src`, so it holds `contract` packages.
- A test of the `enum_` package has the name of that package.

## Coverage

JaCoCo measures the coverage. It must be 100% (line and branch), and it never drops. Every code
branch has a test.

- **Exclude only infrastructure that Java alone has, and that no unit test can reach**, such as `**/benchmark/**` and some
  `entry/*` adapters. The list `coverageExclusions` in the JUnit build names each one, so the report
  and the gate measure the same classes.
- **The list excludes an entry whose `run()` starts a blocking, non-daemon server.** A test reaches
  full branch coverage there only in a test JVM that never ends. Test the logic that the entries
  share directly: the `WorkerApp` of each protocol, and `GrpcBridge`.
