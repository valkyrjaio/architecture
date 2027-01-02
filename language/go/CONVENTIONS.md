# Conventions in the Go port

The documents in [`convention/`](../../convention/) hold the rules that every port shares. This
document says how the Go port writes them: where a file lives, what a method is named, how a step
stays open, and how each segment is spelled.

---

## Layout

The `project-template-go` repository is the source of truth for the structure of a repository, a file and a class.
Scaffold each new repository from it.

- **The module path is `github.com/valkyrjaio/valkyrja-go/vN`**, where `vN` is the current year major
  ([`PACKAGE_NAMING.md`](../../convention/PACKAGE_NAMING.md)).
- **No `src/` directory.** Each component package sits at the root of the repository, because an import path then
  holds no `src` segment.
- **A component is a lowercase package** (`container`, `http`, `cli`, `event`, `application`). Its
  `contract` sub-package holds the interfaces, and its `data` sub-package holds the data structs.
- **A provider is an exported struct** whose methods implement the provider contract. The bootstrap
  calls those methods on the struct directly, because the cache is optional.
- **Every file starts with the license header.**
- **A doc comment belongs to the method of the contract.** An implementation does not repeat it.

### Unique provider names

Each component has a package `provider`, and Go rejects two imports of one package name in a file. So the
generated file gives each import an alias, and the unique name of the type tells a reader which provider it is.
[`PROVIDERS.md`](../../convention/PROVIDERS.md#the-forcing-function) gives the rule.

### Contracts

A contract is a Go `interface`. Go checks it by structure, so no type says `implements`. The name
keeps the suffix `Contract` (`ContainerContract`, `RouterContract`, `ServiceProviderContract`), and
the type lives in a `contract` package.

**One file per contract.** Each contract gets its own file, and the file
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

### Binding keys

A binding key is a string constant, because Go has no equivalent of `::class`. The constants are in
`const` blocks in the `constant` package. Each constant is the name of the type with the suffix
`ServiceID` (`ContainerContractServiceID`).

- **The key starts with `valkyrja`**, which replaces the module prefix. A component package sits
  directly under the module path, so no Go directory carries the name of the framework.
- **A dot separates the segments.** A Go import path uses slashes, so the key is a convention and not
  the syntax of Go.
- **The key drops the `Contract` segment**, because the name of the type ends in `Contract` already.
  The name keeps its PascalCase spelling: `valkyrja.http.routing.dispatcher.RouterContract`.
- **The key is specific to the language.** TypeScript writes the same binding as
  `Valkyrja.Http.Routing.Dispatcher.RouterContract`.

## Method names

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
- **The stream of an HTTP message has no `GetBytes` and no `WriteBytes`.** A `string` holds any byte, so `GetContents` and `Write`
  keep every byte ([`HTTP.md`](../../projects/valkyrja/http/HTTP.md#the-stream)).

## Overridable steps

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

## Structure taxonomy

The shared taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)) applies loosely, because the
model of Go differs the most. An analyzer on `go/analysis` enforces it. This project writes the
analyzer, because no ready linter checks these rules.

A segment is a **lowercase** package: `contract`, `provider`, `data`, `factory`, `constant`,
`security`, `command`.

- **A keyword cannot be the name of a package.** Never use `type`, `const`, `func`, `map`, `range`,
  `interface` or `return` as a segment. The `Type\` segment is the package `type_`.
- **Go has no abstract class, no enum and no trait**, so it has no such segments. An enum is a `const`
  block, and shared behavior is an embedded struct.
- **An overridable step uses a steps contract** ([Overridable steps](#overridable-steps)).
- **An interface lives in a `contract` package**, and it keeps the name `*Contract`.
