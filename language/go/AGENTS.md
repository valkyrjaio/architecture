# AGENTS.md — Go (Layer 2)

Per-language guide for the **Go** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file records the Go
**deltas**. The documents in `component/` and `convention/` are the reference;
build from those, adapting to
Go idiom. Authoritative port detail: [`README.md`](README.md),
[`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md).

---

## Read before you start

| Before you                            | Read                                             |
| ------------------------------------- | ------------------------------------------------ |
| write a test, or close a coverage gap | [`TESTING.md`](TESTING.md)                       |
| add a provider, a route or a listener | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repos** are scaffolded from **`project-template-go`** — the source of
  truth for repo/file/class structure (canonical rule: §3.9).
- **Module path:** `github.com/valkyrjaio/valkyrja-go/vN`, where `vN` is the
  current year major (see [`PACKAGE_NAMING.md`](../../convention/PACKAGE_NAMING.md)).
  Components map to lowercase packages (`container`, `http`, `cli`, `event`,
  `application`),
  with a `contract` sub-package for interfaces and a `data` sub-package for
  data structs.
- **Contracts:** Go `interface` types, structural (no `implements`). The
  **name keeps the `*Contract` suffix** (`ContainerContract`, `RouterContract`,
  `ServiceProviderContract`) but the type lives in a `contract` package rather
  than a suffixed namespace.
- **One file per contract.** Each contract gets its own file, and the file
  name is the type name in snake case. A reader finds a contract by its file
  name, as in PHP, Java and TypeScript. The package doc comment goes in
  `doc.go`.

  ```go
  // Wrong — one file holds several contracts.
  // http/contract/middleware_contract.go
  type RouteMatchedMiddlewareContract interface { /* … */ }
  type RouteNotMatchedMiddlewareContract interface { /* … */ }
  ```

  ```go
  // Right — each contract has its own file.
  // http/contract/route_matched_middleware_contract.go
  type RouteMatchedMiddlewareContract interface { /* … */ }

  // http/contract/route_not_matched_middleware_contract.go
  type RouteNotMatchedMiddlewareContract interface { /* … */ }
  ```

- **Providers:** exported structs with receiver methods implementing the provider
  contracts; the cache-optional design calls those interface methods directly on
  the provider structs at bootstrap.
- **Binding keys:** string constants (no `::class` equivalent), in `const`
  blocks in the `constant` package. Each constant is the type name with the suffix
  `ServiceID` (`ContainerContractServiceID`). A component package sits directly under the module path, so no Go
  directory carries the framework name. The key replaces the module prefix with
  `valkyrja`, writes a dot between each segment, and drops the `Contract`
  segment because the type name ends in `Contract` already
  (`valkyrja.http.routing.dispatcher.RouterContract`). The type name keeps its
  PascalCase spelling. A Go import path is slash-separated, so the key is a
  convention and not literal Go syntax. The key is language-specific:
  TypeScript spells the same binding
  `Valkyrja.Http.Routing.Dispatcher.RouterContract`.
- Every file starts with the license header.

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

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. Go exports a name by its first letter, so an
exported method starts with a capital: `IsValidPath`, `GetParsedPath`, `WithPath`.

- **Keep the `Get` prefix.** The idiom of Go drops it, as in `x.Name()`. The prefix carries meaning here, because
  `GetParsedPath` and `ParsePath` are different operations.
- **A method that can fail returns an `error`**, because Go has no exceptions. `IsValidPath` returns a `bool` only:

  ```go
  // ValidatePath reports a path that is not valid.
  ValidatePath(path string) error

  // InvalidatePath reports a path that is valid.
  InvalidatePath(path string) error

  // IsValidPath checks whether the path is valid.
  IsValidPath(path string) bool

  // GetParsedPath returns a parsed copy of the path.
  GetParsedPath(path string) (string, error)
  ```

- **The in-place form takes a pointer**, so it can change a value of any type: `ParsePath(path *string) error`.
- **A `With` method returns the type of its contract.** Go has no type for "the type of this value", and a method of an
  embedded struct does not know the struct that embeds it. A more specific contract cannot declare the method again with
  its own type, because Go rejects the duplicate method. So a struct that embeds another struct declares each `With`
  method itself, and returns its own type as the contract. A caller then asserts the more specific contract.

### Overridable steps

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) says which class is open and which step an application replaces.

Go has no inheritance. An outer struct embeds a base struct, and it can declare
a method with the same name. The base never calls that method, because its
receiver is always the base.

So a base struct reaches its steps through a **steps contract**:

- The steps contract is an interface that lists each step. Its name is
  `<Struct>StepsContract`, and it lives in the `contract` package.
- The base struct holds the steps contract in a field named `self`. The
  constructor sets `self` to the base struct.
- The base struct calls each step through `self`.
- `SetSelf` replaces `self`. The constructor of the outer struct calls it.

```go
// Right — the base calls each step through self, so an override runs.
type SlackNotifierStepsContract interface {
	GetText(message string) string
	Send(text string) error
}

func (n *SlackNotifier) Notify(message string) error {
	return n.self.Send(n.self.GetText(message))
}
```

```go
// Right — the outer struct installs itself, and it replaces one step.
type OrdersNotifier struct{ *SlackNotifier }

func NewOrdersNotifier(webhookURL string) *OrdersNotifier {
	notifier := &OrdersNotifier{NewSlackNotifier(webhookURL)}
	notifier.SetSelf(notifier)

	return notifier
}

func (n *OrdersNotifier) GetText(message string) string {
	return "[orders] " + n.SlackNotifier.GetText(message)
}
```

Warning: every step is exported. An outer struct in another package can declare
an unexported method with the same name, and Go ignores it without an error.

Warning: an outer struct that does not call `SetSelf` compiles, and its override
never runs. Test each override through the public method that uses the step.

Warning: call `SetSelf` in the constructor only. A later call is a data race
when goroutines share the struct.

Only a service and an entry point have a steps contract. A `with` method copies
the struct, and the copy still holds the `self` of the original. An application
replaces a data object with its own implementation of the contract.

---

## Structure taxonomy

The cross-language taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)) applies
loosely — Go's model diverges the most. Segments are **lowercase**
packages: `contract`, `provider`, `data`, `factory`, `constant`, `security`,
`command`.

Go nuances:

- **Reserved words can't be package names.** `type`, `const`, `func`, `map`,
  `range`, `interface`, `return` are Go keywords — never use them as a package
  segment. The `Type\` segment is the package `type_`.
- **No abstract classes, enums, or traits.** Enums are `const` blocks; shared
  behavior is struct embedding; there are no `abstract`/`enum`/`trait` segments.
- **Overridable steps** use a steps contract, which
  [`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) defines.
- **Contracts by structure, not suffix-in-namespace** — interfaces live in
  `contract` packages and keep the `*Contract` name.
- **An analyzer on `go/analysis` enforces the taxonomy.** This project writes it,
  because no ready linter checks these rules.

---

## Tests

- **Location:** `*_test.go` beside the source. Go has no separate test root.
- **Naming:** a double is named `*Fixture`, in a `fixtures` package that mirrors the source tree.
- **Coverage: 100%, never dropping.** Every code branch has a test. Go reports statements only, so
  a green gate does not show a branch without a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## Build & CI tools

- **Build tool (`sindri-go`):** uses `go/packages` + `go/ast` + `go/analysis` to
  walk the provider tree and generate the cache data struct of each major component. The command
  is `go tool sindri generate`, and an application triggers the command via `go generate`. Dev-only; the framework has zero AST deps.
- **CI:** an analyzer on `go/analysis` checks the architecture, and `golangci-lint` fills the other static roles.

### Why these tools

- **`golangci-lint`** runs many linters with one binary and one configuration file, so it fills several roles:
  - static analysis: `staticcheck`, `govet`, `errcheck` and `revive`
  - limits on a method: `funlen` for the length, and `cyclop` for the complexity
  - security: `gosec`
  - dead code: `unused`, which passes over an exported name, so no tool of the port finds an unused public name
  - format: `gofmt` and `goimports`
- **The analyzer on `go/analysis`** is a check that this project writes, because no ready linter reads the structure
  taxonomy. It checks the name, the package and the kind of each type, and the direction of the imports.
- **No tool does an automated migration.** The language and the standard library stay compatible with older code, so the
  port has little to migrate.
- **Gremlins** does the mutation testing.

The package `ci-golangcilint-go` holds the configuration. It enables every linter, and it gives the reason for each linter
that it disables. So a new linter of an upgrade runs at once. The package must set `funlen` and `cyclop` to the limits in
[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity).

### Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the limits.

**`funlen`** counts blank lines, so Go is stricter. Set `lines` to 25, and set
`ignore-comments`.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100%.** Run the full gate with `make ci`,
from the root `Makefile`:

| Step           | Does                                                             |
| -------------- | ---------------------------------------------------------------- |
| `tidy-check`   | fails when `go.mod` or `go.sum` is not tidy                      |
| `config-check` | fails when `.golangci.yml` differs from the shared configuration |
| `header-check` | fails when a Go file has no license header, or the wrong one     |
| `fmt-check`    | fails when `gofmt` or `goimports` finds a difference             |
| the analyzer   | checks the architecture, on `go/analysis`                        |
| `lint`         | runs `golangci-lint`                                             |
| `coverage`     | runs the tests, and fails below 100% statement coverage          |

- **Use `make coverage`, not `go test -cover`.** `go test -cover` reports the coverage and
  passes at any value.
- **Never edit `.golangci.yml` by hand.** `valkyrjalint` writes the file from the package
  `ci-golangcilint-go`. Change the rule in that package and release the package. Upgrade the
  pin with `go get tool`, then run `make config-write`.
- **Run `make header-fix` to write the license header.** The target takes the name of the
  package from `.github/ci/copyright-header/config`.

### Pinned tool modules: upgrade with `go get tool`, never `go get -u tool`

An isolated tool module, `.github/ci/lint/go.mod`, pins golangci-lint and
`valkyrjalint`. It is the analog of PHP's per-tool `.github/ci/<tool>/composer.json`. Run
both via `go tool -modfile=…`, so that their dependency graph never mixes with the
framework's.
That module is upgraded with **`go get tool`** — the `tool` meta-pattern with no
`-u`.

- **`-u` upgrades the tool's whole transitive graph, not just the tool.** MVS is
  then free to select a dependency the tool's authors never built against, and
  the pinned tool stops compiling. Without `-u`, each declared tool still moves
  to its latest release, but its dependencies are resolved from _that release's_
  own `go.mod` — which is exactly what pinning a tool means.
- **A same-path breaking release is invisible to the toolchain.** Go's import
  compatibility rule is a convention, not an enforced constraint: `go-header`
  v1.0.0 rewrote its API (`Configuration`, `WithTemplate`, `WithValues`, `Target`
  removed; `New` takes `*Settings`) while keeping the same module path, with no
  `/v2` to signal it. Nothing stopped `-u` from pulling it into a golangci-lint
  v2.12.2 that requires v0.5.0, and the lint job died with compile errors before
  running a single linter.
- **The tell: compile errors inside `$GOMODCACHE`, not lint findings.** Errors
  pointing at `…/golangci-lint/v2@vX/pkg/golinters/<name>/…` mean an indirect
  dependency outran the tool. That is not a problem with our code, and there is
  no local lever to fix it — we import no linter's packages, so there is no call
  site of ours to port. Pin the offending dependency back to what the tool
  requires and wait for an upstream release that adopts the new API;
  `go get tool` then picks it up on its own.
- **Non-tool modules keep `go get -u ./...`** — there the module being upgraded
  _is_ the code under test, so upgrading its graph is the point.

The reusable workflows enforce this
([`_go-update-dependencies.yml`](https://github.com/valkyrjaio/.github/blob/26.x/.github/workflows/_go-update-dependencies.yml)).
`_go-check-outdated-dependencies.yml` deliberately performs the very same upgrade
so the two can never disagree — change them in lockstep, or the check reports
every tool module as perpetually outdated for an upgrade the updater will not
make.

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
