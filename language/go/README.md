# Go Port — Implementation Notes

> Reference docs, in `convention/`: `THROWABLES.md`, `CONTAINER_BINDINGS.md`,
> `PROVIDERS.md`, `HANDLERS.md`, `DATA_CACHE.md`, `projects/sindri`, `CONTRACTS.md`
> Port order: the dependency tiers in `convention/PORT_PARITY.md`

## Documents

| Document                                         | Holds                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------- |
| [`CONVENTIONS.md`](CONVENTIONS.md)               | the layout, the method names, the overridable steps and the segments |
| [`TESTING.md`](TESTING.md)                       | the test tree, the names, the doubles and the coverage               |
| [`CI_TOOLS.md`](CI_TOOLS.md)                     | the tools, the reason for each one, the settings and the gate        |
| [`RELEASING.md`](RELEASING.md)                   | the major version in the module path, and the release from a git tag |
| [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) | the provider contracts, with full examples                           |
| [`AGENTS.md`](AGENTS.md)                         | the summary that a coding agent reads                                |

---

## Key Language Decisions

- **Module path:** `github.com/valkyrjaio/valkyrja-go/vN`; a component package sits directly under it
- **No annotations** — explicit registration only throughout
- **No `::class` equivalent** — string constants for all binding keys
- **Interfaces** for contracts, **structs** for implementations
- **Struct embedding** for the throwable bases, because Go has no class hierarchy
- **Named function types** for typed handler closures
- **`go/analysis` + `go/ast`** for build tool
- **`go generate`** triggers build tool
- **One static binary** holds the application, so the startup is near-instant, and
  a cache matters less than in the other ports
- **`(T, error)` return pattern** — idiomatic Go, used throughout. A service factory,
  a publisher and a handler each return an `error` too
- **`errors.As` / `errors.Is`** for typed error checking
- Go module system downloads full source — build tool has framework source
  available

---

## 1. Throwables / Errors

**Reference:** `THROWABLES.md`

### The root contract

The root is an exported interface, so a caller in any package can catch it. The root
embeds `error`, so every throwable is an ordinary Go error:

```go
type ThrowableContract interface {
	error

	GetTraceCode() string
}
```

Each component has its own contract, which embeds the root:

```go
type ContainerThrowable interface {
	ThrowableContract

	// The mark separates this contract from the contract of another component.
	IsContainerThrowable() bool
}
```

Warning: a component contract needs the mark. Go compares two interfaces by their
methods only. Without the mark, the contract matches every throwable of the framework.

### The bases

The framework bases are `ValkyrjaRuntimeError` and `ValkyrjaInvalidArgumentError`. Every
port has both, for parity. Each component always has a base of each kind, which embeds
the framework base:

```go
// The unexported struct holds the message, the cause and the trace.
type ValkyrjaInvalidArgumentError struct {
	valkyrjaError
}

type ContainerInvalidArgumentError struct {
	ValkyrjaInvalidArgumentError
}

func (e *ContainerInvalidArgumentError) IsContainerThrowable() bool { return true }

// A concrete error embeds the base of its component.
type ContainerInvalidReferenceError struct {
	ContainerInvalidArgumentError

	id string
}
```

Embedding promotes the methods of the base. Every error therefore satisfies the root, and
the framework bases do too. Every error that embeds a component base satisfies the
contract of that component. An error that embeds a framework base directly declares the
mark itself.

**Return only a concrete error.** Go has no abstract type, and another package can write
`ContainerRuntimeError{}`. The compiler does not enforce the rule, so review does.

These forms do not work:

- **An unexported field in each base, to prevent construction.** The field stops another
  package from setting the field. The field does not stop an empty struct literal.
- **An unexported interface for the root and for the component bases.** Another package
  cannot name an unexported interface, so a caller has no root to catch.

### Naming convention

- Shared subcomponents: `HttpRoutingRuntimeError`,
  `CliRoutingRuntimeError`
- Unique subcomponents: `UploadedFileRuntimeError`. A name that reads as a
  component of its own takes the prefix even so, so the Request subcomponent gives
  `HttpRequestRuntimeError`
- The `*Error` suffix, and never `*Exception`, which is foreign to Go. The standard
  library names an error value with no suffix or with the `Err` prefix, such as `io.EOF`
  and `os.ErrNotExist`. For an error type, `*Error` is the usual form, as in
  `os.PathError`

### The message and the cause

`Error()` returns the message alone, and `Unwrap()` returns the cause. The message is the
same in every port, and the text of the cause is not. A caller reads the cause with
`errors.Unwrap`, and `errors.Is` and `errors.As` also find it.

### Error checking

A caller tests for the root, for the contract of a component, or for a concrete error:

```go
// Every throwable of the framework.
var throwable ThrowableContract
if errors.As(err, &throwable) {
	log(throwable.GetTraceCode())
}

// Every throwable of the container.
var containerThrowable ContainerThrowable
if errors.As(err, &containerThrowable) {
	log(containerThrowable.Error())
}

// One failure.
var target *ContainerInvalidReferenceError
if errors.As(err, &target) {
	// handle specifically
}
```

Warning: never use a base as the target. Embedding is not inheritance, so `errors.As`
does not match a struct that the error embeds. A target of
`*ContainerInvalidArgumentError` never matches a `*ContainerInvalidReferenceError`.

### Result pattern — idiomatic

```go
// (T, error) return is idiomatic Go, and the framework uses it throughout.
resolved, err := container.Get(UserRepositoryContractServiceID, nil)
if err != nil {
	return nil, err
}
```

A service factory, a publisher and a handler each return an `error` as the last value.
This applies to the handler of a route, of a command and of a listener. Go does not
throw, and each of these functions resolves services. A function with no `error` result
must hide a failed resolution or panic.

---

## 2. Container Bindings

**Reference:** `CONTAINER_BINDINGS.md`

### String constants — required, no ::class equivalent

Each thing that the container resolves needs a string constant. The name of the constant
is the type name with the suffix `ServiceID`:

```go
// <component>/constant/<component>_service_id.go
package constant

const (
	ContainerContractServiceID      = "valkyrja.container.manager.ContainerContract"
	RouterContractServiceID         = "valkyrja.http.routing.dispatcher.RouterContract"
	UserRepositoryContractServiceID = "app.repository.UserRepositoryContract"
)
```

### Closure-based bindings

A service factory takes the container and the arguments of the caller. The factory returns
the service and an `error`:

```go
type ServiceFactory func(container ContainerContract, arguments []any) (any, error)
```

The container returns `any`, so the caller asserts the type. Write the assertion with two
results, because an assertion with one result panics on a wrong type:

```go
func getDatabase(c ContainerContract) (DatabaseContract, error) {
	resolved, err := c.GetSingleton(DatabaseContractServiceID)
	if err != nil {
		return nil, err
	}

	database, isDatabase := resolved.(DatabaseContract)
	if !isDatabase {
		return nil, NewAppInvalidServiceError(DatabaseContractServiceID)
	}

	return database, nil
}
```

```go
newUserRepository := func(c ContainerContract, arguments []any) (any, error) {
	database, err := getDatabase(c)
	if err != nil {
		return nil, err
	}

	return NewUserRepository(database), nil
}

// A new instance for each resolution.
container.Bind(UserRepositoryContractServiceID, newUserRepository)

// One instance for the life of the container.
container.BindSingleton(UserRepositoryContractServiceID, newUserRepository)
```

---

## 3. Provider Contracts

**Reference:** `PROVIDER_CONTRACTS.md`, and `PROVIDERS.md` in `convention/`

### ComponentProviderContract

```go
type ComponentProviderContract interface {
	GetComponentProviders(app ApplicationContract) []ComponentProviderContract
	GetContainerProviders(app ApplicationContract) []ServiceProviderContract
	GetEventProviders(app ApplicationContract) []ListenerProviderContract
}

// package http/application/provider/contract
type ComponentProviderContract interface {
	appProviderContract.ComponentProviderContract
	GetHttpProviders(app ApplicationContract) []HttpRouteProviderContract
}
```

The `ComponentProviderContract` in the `application/provider/contract` package
of Cli, Grpc and Queue embeds the shared contract the same way, and each adds the getter for its protocol. A component implements only the
protocol contracts for which it returns routes. The framework checks each
component with a type assertion.

### The protocol application

The application contract of a protocol is an interface that embeds the shared
`ApplicationContract`. The struct of the protocol embeds the one shared application
struct, because Go has no inheritance. The construction step of the protocol wraps
the shared struct in the protocol struct before the boot binds it. The shared boot
takes the shared contract, and the protocol reader sits on the protocol contract
only.

The application finds the components of its protocol with a type assertion. Go reads
the method set of the value, so a provider implements a protocol contract by
declaring the getter. An import alias tells two types of the same name apart.

Go has no abstract segment, so the default entry and the protocol's
`Entry/Abstract/App` are in one package, and they cannot both be `App`. The abstract
one is the unexported struct `app`, and each default entry and `WorkerApp` embed it.
An application in another package cannot embed `app`, so it embeds `App` or
`WorkerApp`.

### ServiceProviderContract

```go
type PublishFunc func(container ContainerContract) error

type ServiceProviderContract interface {
	Publishers() map[string]PublishFunc
}
```

Warning: write the named type `PublishFunc` in the signature of `Publishers`. A map of
`func(ContainerContract) error` is another type. A provider that returns one does not
satisfy the contract.

Publisher functions can be **struct methods OR package-level functions** — build
tool handles both:

```go
// struct method
func (p *UserServiceProvider) Publishers() map[string]PublishFunc {
	return map[string]PublishFunc{
		UserRepositoryContractServiceID: p.PublishUserRepository,
		// or package-level:
		// UserRepositoryContractServiceID: PublishUserRepository,
	}
}

func (p *UserServiceProvider) PublishUserRepository(c ContainerContract) error {
	database, err := getDatabase(c)
	if err != nil {
		return err
	}

	c.SetSingleton(UserRepositoryContractServiceID, NewUserRepository(database))

	return nil
}
```

### HttpRouteProviderContract / CliRouteProviderContract

```go
type HttpRouteProviderContract interface {
	// GetControllerClasses intentionally absent — Go has no annotations
	GetRoutes() []RouteContract
}
```

### ListenerProviderContract

```go
type ListenerProviderContract interface {
	// GetListenerClasses intentionally absent — Go has no annotations
	GetListeners() []ListenerContract
}
```

All provider methods must return simple slice/map literals — no conditional
logic.

---

## 4. Handler Signatures

**Reference:** `HANDLERS.md`

### The handler types

A route handler takes the container and the **route**. Only a listener takes a
map, because a listener has no route. See
[`HANDLERS.md`](../../convention/HANDLERS.md).

```go
// HTTP route
type HttpHandlerFunc func(container ContainerContract, route RouteContract) (ResponseContract, error)

// CLI route
type CliHandlerFunc func(container ContainerContract, route RouteContract) (OutputContract, error)

// Event listener
type ListenerHandlerFunc func(container ContainerContract, arguments map[string]any) (any, error)
```

The handler of a gRPC route and the handler of a Queue route have the same form. Each one
returns the outcome of its protocol, and then an `error`.

### The handler lives on the route contract

There is no handler contract per concern. The route contract declares
`GetHandler` and `WithHandler`, and `WithHandler` returns a copy rather than
modifying the route, per
[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md).

### Usage

A handler in a provider list is a method of the provider, and the list holds a reference
to that method. The build tool writes the reference into the generated file, on a new
provider value. The tool cannot write a function literal there:

```go
// HTTP: the route is the second parameter.
func (p *UserHttpRouteProvider) ShowUser(c ContainerContract, r RouteContract) (ResponseContract, error) {
	// getUserController resolves the key and asserts the type, as getDatabase does.
	controller, err := getUserController(c)
	if err != nil {
		return nil, err
	}

	return controller.Show(r)
}

// Listener: a listener has no route, so the handler takes a map.
func (p *UserListenerProvider) HandleUserCreated(c ContainerContract, args map[string]any) (any, error) {
	listener, err := getUserCreatedListener(c)
	if err != nil {
		return nil, err
	}

	// The dispatcher files the event under EventArgumentKey.
	return listener.Handle(args[EventArgumentKey])
}
```

`WithHandler` returns a copy with another handler. A function literal is valid here,
because no tool reads a route that the application registers at run time:

```go
command = command.WithHandler(func(c ContainerContract, r RouteContract) (OutputContract, error) {
	sendEmail, err := getSendEmailCommand(c)
	if err != nil {
		return nil, err
	}

	return sendEmail.Run(r)
})
```

### Reading the route

**A handler reads the route from its argument.** The framework also sets the route on the
container before the handler runs. Code that runs later and does not receive the route
takes it from the container, under `RouteContractServiceID` of its protocol.

Warning: a stage can run without a matched route, such as `ThrowableCaught` after an early
failure. The container then holds no route, and `GetSingleton` returns a
`ContainerInvalidReferenceError`. Call `Has` with the key first:

```go
func (m *RouteLogMiddleware) logRoute(c ContainerContract) error {
	// The stage ran without a matched route.
	if !c.Has(RouteContractServiceID) {
		return nil
	}

	resolved, err := c.GetSingleton(RouteContractServiceID)
	if err != nil {
		return err
	}

	route, isRoute := resolved.(RouteContract)
	if !isRoute {
		return NewAppInvalidServiceError(RouteContractServiceID)
	}

	m.logger.Info(route.GetName())

	return nil
}
```

A handler takes `ServerRequestContract` from the container only, because the request is
never a handler parameter.

---

## 5. No Annotations — Explicit Registration Only

Go has no annotations. There is no `GetControllerClasses()` — routes and
listeners are always registered explicitly via `GetRoutes()` and
`GetListeners()`.

The build tool reads the literal lists that `GetRoutes()` and `GetListeners()` return
from the AST. Each handler in a list is a reference to a named method. The tool writes
that reference into the generated file, on a new provider value.

---

## 6. Build Tool — `sindri` Go

**Reference:** `projects/sindri`

- Separate Go module: `github.com/valkyrjaio/sindri-go/vN`
- Runs as `go tool sindri generate`, with the path to the application config. An
  application puts the command in a `//go:generate` directive, so `go generate`
  triggers it
- Uses `go/ast` from the standard library, and `go/packages` and `go/analysis` from
  `golang.org/x/tools`
- Go module system downloads full source — no special source shipping policy
  needed
- Package paths from the application config class map directly to directory
  paths
- Generated files use `text/template` + `go/format` for clean output
- `go generate` → `go build` — single effective compile pass

### Build tool flow

```
AppConfig → component providers
        ↓
go/packages.Load() → source files
        ↓
go/ast → read the lists of GetRoutes() / GetListeners() and the map of Publishers()
        ↓
Extract handler and publisher references + parameter data
        ↓
Resolve imports to fully qualified package paths
        ↓
Run ProcessorContract for regex compilation
        ↓
text/template → generate AppHttpRoutingData, AppContainerData etc.
        ↓
go/format → format generated source
        ↓
go build compiles with generated files
```

---

## 7. Concurrency

- Goroutines serve requests concurrently in one process. A Go server is a
  persistent runtime. The server runs on `WorkerApp`, and goroutines take the place of
  worker processes
- Each request gets a child container, because every goroutine shares the parent. A
  service that one request registers must not reach the next request
- The entry resolves the route collection in the parent container before the entry accepts
  requests. A singleton that a child resolves first stays in that child, so each request
  would build the collection again. The collection stays in memory for the life of the
  process
- A cache data file shortens the cold start of a CGI or Lambda application

---

## 8. Contracts

### A contract is an `interface`

Go has no `implements`. A type satisfies a contract when it has each method of the contract. The compiler checks the type
at the place that uses it as the contract.

```go
type ChannelContract interface {
	Send(message string) (int, error)
	Close() error
}

type MailChannel struct {
	sent int
}

func (c *MailChannel) Send(message string) (int, error) {
	c.sent++

	return 1, nil
}

func (c *MailChannel) Close() error { return nil }
```

**State the contract of a type with an assertion.** Without it, a missing method is an error at the code that uses the
type, or no error when nothing uses the type yet. With it, the error is beside the type.

```go
var _ ChannelContract = (*MailChannel)(nil)
```

A type satisfies each contract whose methods it has, so it can satisfy many at the same time.

### A contract embeds a contract

```go
type QueuedChannelContract interface {
	ChannelContract

	Flush() error
}
```

### An embedded struct shares an implementation

Go has no abstract class. A struct embeds another struct, and Go promotes the methods of the embedded struct:

```go
type channelState struct {
	ready bool
}

func (s *channelState) IsReady() bool { return s.ready }

type MailChannel struct {
	channelState

	sent int
}
```

Warning: a method of the embedded struct never calls a method that the outer struct declares. A base struct that has
overridable steps uses a steps contract ([`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps)).

---

## 9. Request Data

The query, the form, the cookies and the uploaded files are collections that hold a list of values for each name, and they
keep the names in the order each name first appears ([`HTTP.md`](../../projects/valkyrja/http/HTTP.md)). `url.Values` is a
`map[string][]string`, so it holds the list of each name. A Go map promises no order, so a collection needs these:

- **A slice of the names beside the map.** The collection appends a name to the slice when the name first appears. The slice
  gives the order, and the map gives the lookup.
- **An ordered form for every method that takes or returns several names.** `GetAll`, `GetOnly`, `GetAllExcept`, `With` and
  `WithAdded` lose the order with a bare map. An `iter.Seq2[string, []string]` and a slice of name and value pairs both keep
  it.
- **Its own pass over the raw source.** `url.ParseQuery`, `Request.Form` and `multipart.Form` each return maps, so the order
  of the names is lost already. Read the raw query, the raw form body and the raw `Cookie` header. Read a multipart body part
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

---

## 10. Route Regexes

The `regexp` package of Go is **RE2**, and not PCRE, which limits the form of a route regex:

- **A named group is `(?P<name>…)`.** Go 1.22 and later also accept `(?<name>…)`, which Java and TypeScript write. The form
  `(?P<name>…)` compiles on every toolchain, and it is the only form of Python. Read a parameter with `re.SubexpIndex(name)`
  against `FindStringSubmatch`.
- **The pattern has no delimiters.** `regexp.Compile` takes a bare pattern. The `/^…$/` of PHP compiles and matches nothing,
  because the slashes are literal characters. `\/` is a valid escape, so `Regex.PATH` is the same as in PHP.
- **The pattern must have its anchors.** `MatchString` searches, so only `^` and `$` make a route match exactly. In Java,
  `Matcher.matches()` implies a full match.
- **Never use a lookahead, a lookbehind or a backreference.** RE2 rejects them: `(?=` fails with "invalid or unsupported Perl
  syntax". Keep the regex of a parameter to character classes, quantifiers and alternation.
