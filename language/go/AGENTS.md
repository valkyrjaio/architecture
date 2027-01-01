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

Go has no exceptions — errors are values, and Go uses the **`*Error` suffix**
throughout (not `*Exception`, which is foreign to Go).

- **The root is the exported interface `ThrowableContract`**, which embeds `error`. Each
  component has its own contract that embeds the root, such as `ContainerThrowable`.
- **The error types are exported structs.** `ValkyrjaRuntimeError` and
  `ValkyrjaInvalidArgumentError` are the framework bases. `ContainerInvalidArgumentError`
  embeds a framework base, and `ContainerInvalidReferenceError` embeds the component base.
- **Return only a concrete error.** Go has no abstract type, so the compiler does not
  enforce this rule.
- **Never use a base as the target of `errors.As`.** The function does not match an
  embedded struct. Test for the root, for a component contract, or for the concrete error.
- **Return an error.** Do not `panic` for normal control flow. A service factory, a
  publisher and a handler each return an `error` as the last value.

[`README.md`](README.md#1-throwables--errors) holds the form of each type. Detail:
[`THROWABLES.md`](../../convention/THROWABLES.md).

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
- The coverage must leave out the `fixtures` packages. The framework must measure the harness of the test
  vectors in a second profile, also at 100%.
- Never edit `.golangci.yml` by hand. Change the rule in the package `ci-golangcilint-go`, and release
  the package. Then upgrade the pin with `go get tool`, and run `make config-write`.
- `make header-fix` writes the license header.

**Upgrade a pinned tool with `go get tool`, and never with `go get -u tool`.** `-u` also upgrades the
dependencies of the tool, and the tool can then stop compiling
([`CI_TOOLS.md`](CI_TOOLS.md#upgrade-a-pinned-tool)).

---

## Go-specific notes

- **The query, the form, the cookies and the uploaded files: lists, in an order that a map
  cannot hold.** `url.Values` is a `map[string][]string`, so it holds the list of each name.
  A Go map promises no order, and the collection must keep the names in the order each name
  first appears. [`HTTP.md`](../../component/http/HTTP.md) lists the methods of the
  collection. A Go collection needs these:
  - **A slice of the names beside the map.** The collection appends a name to the slice when
    the name first appears. The slice gives the order, and the map gives the lookup.
  - **An ordered form for every method that takes or returns several names.** `GetAll`,
    `GetOnly`, `GetAllExcept`, `With` and `WithAdded` lose the order with a bare map. An
    `iter.Seq2[string, []string]` and a slice of name and value pairs both keep the order.
  - **Its own pass over the raw source.** `url.ParseQuery`, `Request.Form` and
    `multipart.Form` each return maps, so the order of the names is lost already. Read the
    raw query, the raw form body and the raw `Cookie` header. Read a multipart body part
    by part, with `multipart.Reader`.

  ```go
  // Wrong: the range over a map gives the names in a random order.
  for name, values := range url.Values(params) {
  	write(name, values)
  }

  // Right: the slice holds the order, and the map holds the values.
  for _, name := range c.names {
  	write(name, c.values[name])
  }
  ```

- **Dynamic route regexes: `(?P<name>…)`, anchored, no delimiters, and RE2's
  limits.** Go's `regexp` is **RE2**, not PCRE, which constrains the
  shape:
  - **Named groups are `(?P<name>…)`.** Go 1.22+ also accepts the `(?<name>…)`
    spelling Java and TypeScript emit, but `(?P<name>…)` is the portable form,
    compiles on every toolchain, and matches Python's only option (see
    [`python/AGENTS.md`](../python/AGENTS.md)). Read parameters back with
    `re.SubexpIndex(name)` against `FindStringSubmatch`.
  - **No delimiters, and the anchors are load-bearing.** `regexp.Compile` takes a
    bare pattern; PHP's `/^…$/` compiles but matches nothing, since the slashes
    are literal (PHP needs them because `preg_match` requires them — see
    [`php/AGENTS.md`](../php/AGENTS.md)). Unlike Java's `Matcher.matches()`,
    which implies a full match on its own, Go's `MatchString` _searches_ — so the
    `^` / `$` framing is what makes a route match exactly, not decoration.
    `\/` compiles fine, so `Regex.PATH` carries over unchanged.
  - **No lookahead, lookbehind, or backreferences.** RE2 rejects them outright
    (`(?=` fails with "invalid or unsupported Perl syntax"). Any route-regex
    feature built on them in PHP is unportable to Go, so keep parameter regexes to
    plain character classes, quantifiers, and alternation.

---

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md), and
[`CI_TOOLS.md`](../../convention/CI_TOOLS.md).
