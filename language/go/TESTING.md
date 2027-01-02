# Testing in the Go port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the Go port writes and runs its tests.

---

## The test tree

- **A test lives beside its source**, in a file `*_test.go`, as the convention of Go is. The package
  of the test is `<name>_test`, which sees the exported names only. A test that needs an unexported
  name uses the package of the source instead.
- **The doubles live in a `fixtures` package** that mirrors the source tree. Each one is named
  `*Fixture`.

## Coverage

`go test` runs the tests, and `make coverage` fails below 100%.

- **Every code branch has a test.** Go reports the coverage of statements, and not of branches.
  Read the code for a branch without a test, because no report names it.
- **The gate of the template must pass without a statement**, because the template holds constants only.
  `go tool cover` reports 0.0% there, so `make coverage` counts the functions before it compares the
  number.
- **The gate of the framework must fail in that case**, because a profile without a function measured
  nothing.
- **The gate must leave the `fixtures` packages out of the coverage.** Go counts the coverage of a package
  from its own tests, so a double that every component uses still reports 0%.
- **A fixture must hold only what serves a test**: a double, the setup of a test, or an assertion. No report
  names a line of a fixture that no test runs. Put a shared test tool in a package that has its own tests.
  `ci-forseti-go` is such a package, and it runs the test vectors.
