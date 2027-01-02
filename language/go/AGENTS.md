# AGENTS.md — Go (Layer 2)

Per-language guide for the **Go** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file records the Go
**deltas**. The documents in `component/` and `convention/` are the reference;
build from those, adapting to
Go idiom. Authoritative port detail: [`README.md`](README.md),
[`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md).

---

## Read before you start

| Before you                                   | Read                                             |
| -------------------------------------------- | ------------------------------------------------ |
| add a class, a method or an overridable step | [`CONVENTIONS.md`](CONVENTIONS.md)               |
| write a test, or close a coverage gap        | [`TESTING.md`](TESTING.md)                       |
| change a CI tool, or read one of its errors  | [`CI_TOOLS.md`](CI_TOOLS.md)                     |
| release the module, or start a major version | [`RELEASING.md`](RELEASING.md)                   |
| add a provider, a route or a listener        | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repositories:** scaffold each one from `project-template-go`, the source of truth for the
  structure.
- **Module path:** `github.com/valkyrjaio/valkyrja-go/vN`. A component is a lowercase package
  directly under it.
- **Contracts:** an `interface` named `*Contract`, in a `contract` package. Each contract has its own
  file, named for the type in snake case.
- **Binding keys:** a string constant `<Type>ServiceID` in the `constant` package, such as
  `valkyrja.http.routing.dispatcher.RouterContract`. The key has no `contract` segment.
- **Every file** starts with the license header.
- **Detail:** [`CONVENTIONS.md`](CONVENTIONS.md).

### Errors (not exceptions)

An error is a value, and its type ends in `*Error`. The root is the interface `ThrowableContract`, which embeds `error`, and
each component has its own contract, such as `ContainerThrowable`.

- **Return an error**, and do not `panic` for normal control flow. A service factory, a publisher and a handler each return an
  `error` as the last value.
- **Return only a concrete error.** The compiler does not enforce this rule.
- **Never use a base as the target of `errors.As`.** The function does not match an embedded struct. Test for the root, for a
  component contract, or for the concrete error.

[`README.md`](README.md#1-throwables--errors) has the detail.

### Method names

Keep the `Get` prefix. A method that can fail returns an `error`. The in-place form takes a pointer. A
`With` method returns the type of its contract, and a struct that embeds another struct declares each
`With` method itself.

[`CONVENTIONS.md`](CONVENTIONS.md#method-names) gives the reasons and the examples.

### Overridable steps

Go has no inheritance, so a base struct calls each step through its steps contract, in the field
`self`.

Warning: export every step, and call `SetSelf` in the constructor of the outer struct. Without either
one the code compiles, and the override never runs.

[`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps) has the detail.

---

## Structure taxonomy

An analyzer of this project enforces the taxonomy. Segments are lowercase packages, and the `Type\` segment is
`type_`. Go has no `abstract`, `enum` or `trait` segment.

[`CONVENTIONS.md`](CONVENTIONS.md#structure-taxonomy) gives each segment.

---

## Tests

- **Location:** `*_test.go` beside the source. Go has no separate test root.
- **Naming:** a double is named `*Fixture`, in a `fixtures` package that mirrors the source tree.
- **Coverage: 100%, never dropping.** Every code branch has a test. Go reports statements only, so
  a green gate does not show a branch without a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## CI tools

Run each tool through the root `Makefile`. The limits on a method are 25 lines and a complexity of 10,
and `funlen` counts blank lines too. [`CI_TOOLS.md`](CI_TOOLS.md) names each tool, and it says why the
port has it.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100%.** Run the full gate with `make ci`,
from the root `Makefile`: `tidy-check` → `config-check` → `header-check` → `fmt-check` → the
analyzer → `lint` → `coverage` (100% of the statements).

- Use `make coverage`, and not `go test -cover`, which passes at any value.
- The coverage must leave out the `fixtures` packages, so a fixture must hold no logic of its own. The
  package `ci-forseti-go` runs the test vectors, and it measures its own coverage.
- Never edit `.golangci.yml` by hand. Change the rule in the package `ci-golangcilint-go`, and release
  the package. Then upgrade the pin with `go get tool`, and run `make config-write`.
- `make header-fix` writes the license header.

**Upgrade a pinned tool with `go get tool`, and never with `go get -u tool`.** `-u` also upgrades the
dependencies of the tool, and the tool can then stop compiling
([`CI_TOOLS.md`](CI_TOOLS.md#upgrade-a-pinned-tool)).

---

## Go-specific notes

- **Request data:** a Go map promises no order. Keep a slice of the names beside the map, and read the raw source
  ([detail](README.md#9-request-data)).
- **Route regexes:** `(?P<name>…)`, with anchors and no delimiters. Never use a lookahead, a lookbehind or a backreference,
  because RE2 rejects them ([detail](README.md#10-route-regexes)).

---

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md), and
[`CI_TOOLS.md`](../../convention/CI_TOOLS.md).
