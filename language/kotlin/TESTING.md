# Testing in the Kotlin port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the Kotlin port writes and runs its tests.

---

## The test tree

The tree is the one of the [Java port](../java/TESTING.md#the-test-tree). The tests live in the
JUnit build, in parallel packages under `io.valkyrja.tests.{unit,functional,fixtures}`. A test
class is named `<Class>Test`. A reusable double lives in `io.valkyrja.tests.fixtures`, and it is
named `*Fixture`.

## Tools

- **JUnit** runs the tests.
- **MockK** makes the doubles of a contract, for idiomatic Kotlin. Mockito works with Kotlin too.
- **Kover** measures the coverage, and JaCoCo can do it too. Every code branch has a test. The
  coverage is 100% (line and branch), and it never drops.
