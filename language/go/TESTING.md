# Testing in the Go port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the Go port writes and runs its tests.

---

## The test tree

- **A test lives beside its source**, in a file `*_test.go`, because Go requires a test in the
  package that it tests. The package of the test is `<name>_test`, which sees the exported names
  only. It is the package itself when a test needs an unexported name.
- **The doubles live in a `fixtures` package** that mirrors the source tree. Each one is named
  `*Fixture`.

## Coverage

`go test` runs the tests, and `make coverage` fails below 100%.

- **Every code branch has a test.** Go reports the coverage of statements, and not of branches.
  Read the code for a branch without a test, because no report names it.
- **Use `make coverage`, and not `go test -cover`.** `go test -cover` reports the coverage and
  passes at any value.
- **The gate leaves the `fixtures` packages out of the main profile.** Go counts the coverage of a
  package from its own tests, so a double that every component uses still reports 0%.
- **The framework must measure the harness of the test vectors in a second profile**, and that
  profile must also reach 100%. The harness is in a `fixtures` package, and it has logic of its own.
