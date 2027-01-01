# CI tools in the Go port

[`CI_TOOLS.md`](../../convention/CI_TOOLS.md) says what the gate of every port must check, and it
compares the tools of the ports. This document names the tools of the Go port, and it says why the
port has each one, how to run it, and how to configure it.

---

## Run a tool

- **An analyzer on `go/analysis` checks the architecture**, and `golangci-lint` fills the other static
  roles. `make ci` runs them all.
- **The build tool `sindri-go`** uses `go/packages`, `go/ast` and `go/analysis` to walk the provider
  tree, and it generates the cache data struct of each major component. The command is
  `go tool sindri generate`, and an application runs it through `go generate`. The tool is for
  development only, and the framework has no AST dependency.
- **Each tool module is isolated.** The lint tools share `.github/ci/lint/`, the analyzer of the
  architecture has `.github/ci/architecture/`, and Gremlins has `.github/ci/gremlins/`. Each module has a committed `go.sum`, and a `tool` directive
  pins each tool. The module cache of Go is global, so Go installs nothing in the repository and
  `.gitignore` names no directory of a tool.
- **A `Makefile` at the root holds the tasks**, because Go has no scripts block.

## Why these tools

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
that it disables. So a new linter of an upgrade runs at once.

**Disable a lint rule that rejects a name of the framework, and never rename.** The names are the same in every
port. So the configuration disables these rules of `revive`:

- `get-return`, because an accessor keeps its `Get` prefix
- `exported`, because `contract.ContainerContract` repeats the name of its package

Warning: list a formatter, such as `gofmt`, in the `formatters` section. `golangci-lint` reports an error for a
formatter under `linters`.

## Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the
limits: 25 lines, and a complexity of 10.

**`funlen`** counts blank lines, so Go is stricter. Set `lines` to 25, and set `ignore-comments`.
`cyclop` checks the complexity. The package `ci-golangcilint-go` must set both linters to the limits.

## The gate

**Every check green, all tests pass, coverage 100%.** Run the full gate with `make ci`,
from the root `Makefile`:

| Step           | Does                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------ |
| `tidy-check`   | fails when `go.mod` or `go.sum` is not tidy                                                                  |
| `config-check` | fails when `.golangci.yml` differs from the shared configuration                                             |
| `header-check` | fails when a Go file has no license header, or the wrong one                                                 |
| `fmt-check`    | fails when `gofmt` or `goimports` finds a difference                                                         |
| the analyzer   | checks the architecture, on `go/analysis`                                                                    |
| `lint`         | runs `golangci-lint`                                                                                         |
| `coverage`     | runs the tests, and fails below 100% statement coverage in any profile ([`TESTING.md`](TESTING.md#coverage)) |

- **The ruleset must require one check for each of the jobs** `golangci-lint`, `Architecture` and `Test`.
- **Use `make coverage`, not `go test -cover`.** `go test -cover` reports the coverage and
  passes at any value.
- **Never edit `.golangci.yml` by hand.** `valkyrjalint` writes the file from the package
  `ci-golangcilint-go`. Change the rule in that package and release the package. Upgrade the
  pin with `go get tool`, then run `make config-write`.
- **Run `make header-fix` to write the license header.** The target takes the name of the
  package from `.github/ci/copyright-header/config`.

## Upgrade a pinned tool

**Upgrade a tool with `go get tool`, and never with `go get -u tool`.**

An isolated tool module, `.github/ci/lint/go.mod`, pins `golangci-lint` and `valkyrjalint`. It is the
analog of the `.github/ci/<tool>/composer.json` of each tool in PHP. Run both tools through
`go tool -modfile=…`, so that their dependencies never mix with the ones of the framework.
`go get tool` uses the `tool` meta-pattern, without `-u`.

- **`-u` upgrades every dependency of the tool, and not only the tool.** Go can then select a version
  that the authors of the tool never built against, and the pinned tool stops compiling. Without
  `-u`, each declared tool still moves to its latest release. Its dependencies come from the `go.mod`
  of _that release_, which is exactly what it means to pin a tool.
- **Go does not see a breaking release that keeps its module path.** The import compatibility rule of
  Go is a convention, and nothing enforces it. `go-header` v1.0.0 wrote its API again: it removed
  `Configuration`, `WithTemplate`, `WithValues` and `Target`, and `New` takes `*Settings`. It kept the
  same module path, with no `/v2` as a signal. So `-u` put it into a golangci-lint v2.12.2 that
  requires v0.5.0, and the lint job failed with compile errors before one linter ran.
- **Compile errors inside `$GOMODCACHE` are the sign**, and not lint findings. An error at
  `…/golangci-lint/v2@vX/pkg/golinters/<name>/…` means that an indirect dependency is too new for the
  tool. Our code is not the cause, and it imports no package of a linter, so no change to our code
  fixes the error. Pin the dependency to the version that the tool requires, and wait for a release of
  the tool that uses the new API. `go get tool` then selects it.
- **A module that is not a tool keeps `go get -u ./...`.** That module _is_ the code under test, so the
  upgrade of its dependencies is the purpose.

The reusable workflows enforce this
([`_go-update-dependencies.yml`](https://github.com/valkyrjaio/.github/blob/26.x/.github/workflows/_go-update-dependencies.yml)).
`_go-check-outdated-dependencies.yml` does the same upgrade on purpose, so that the two never
disagree. Change both together. Otherwise the check reports every tool module as outdated, for an
upgrade that the other workflow never makes.
