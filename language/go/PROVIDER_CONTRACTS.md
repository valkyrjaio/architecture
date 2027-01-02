# Valkyrja Provider Contracts — Go

## Overview

Go provider contracts differ from PHP/Java in several important ways:

- No annotations. The build tool reads from AST the literal that each provider method returns
- No `::class` / `.class` — string constants used for all class references
- Publisher methods can be struct methods OR package-level functions — build tool handles both
- No abstract classes. Interfaces enforce the contract, and struct embedding shares an implementation
- All methods return simple slice/map literals — no conditional logic
- `GetControllerClasses()` and `GetListenerClasses()` are **absent** — Go has no annotations, so annotated class
  scanning is not possible. Including these methods would imply capability that does not exist.

### Go Works Without Cache

Go interface methods are called directly on provider structs at runtime — no reflection, no string lookup, no registry
needed. The framework traverses the provider tree by direct method calls. The HTTP application collects HTTP route
providers only from the component providers that implement the `ComponentProviderContract` of the
`http/application/provider/contract` package, which a type assertion checks:

```go
// framework bootstrap: direct method calls, no cache needed
for _, componentProvider := range componentProviders {
	for _, serviceProvider := range componentProvider.GetContainerProviders(app) {
		// Register defers each publisher to the first resolution of its key.
		if err := providers.Register(serviceProvider); err != nil {
			return err
		}
	}

	// httpAppContract is http/application/provider/contract.
	httpComponentProvider, ok := componentProvider.(httpAppContract.ComponentProviderContract)
	if !ok {
		continue // the component serves no HTTP routes
	}

	for _, httpProvider := range httpComponentProvider.GetHttpProviders(app) {
		for _, route := range httpProvider.GetRoutes() { // direct method call ✅
			if err := collection.Add(route); err != nil {
				return err
			}
		}
	}
}
```

The framework collects `componentProviders` from the config, depth first. The framework reads `GetComponentProviders` of
each provider first. The providers of a dependency therefore register before the component that names the dependency.

Cache is a cold-start optimization for CGI and lambda deployments. Go's compiled binary and fast startup mean cache is
less critical here than in other languages, but it is fully supported via `sindri` when needed.

---

## ComponentProviderContract

The aggregator of a component or of a subcomponent. Returns slices of sub-provider interface values. Build tool reads
return values directly from AST — must be simple slice literals with no conditional logic.

```go
// package: github.com/valkyrjaio/valkyrja-go/vN/application/provider/contract
package contract

import appContract "github.com/valkyrjaio/valkyrja-go/vN/application/kernel/contract"

// ComponentProviderContract defines what a component provider must implement.
// All methods must return simple slice literals — no conditional logic permitted.
// The build tool reads these return values directly from AST.
type ComponentProviderContract interface {
	// GetComponentProviders returns the component providers this component depends on.
	// The framework ensures all listed components are fully registered
	// before this component's providers are registered.
	GetComponentProviders(app appContract.ApplicationContract) []ComponentProviderContract
	// GetContainerProviders returns the component's container service providers.
	GetContainerProviders(app appContract.ApplicationContract) []ServiceProviderContract

	// GetEventProviders returns the component's event listener providers.
	GetEventProviders(app appContract.ApplicationContract) []ListenerProviderContract
}
```

Each protocol has its own contract in its `application/provider/contract` package, under the same name. The protocol
contract embeds the shared `ComponentProviderContract`, which an import alias qualifies, and adds one getter. The Cli,
Grpc and Queue contracts have the same shape as the HTTP contract:

```go
// package: github.com/valkyrjaio/valkyrja-go/vN/http/application/provider/contract
package contract

import (
	appContract "github.com/valkyrjaio/valkyrja-go/vN/application/kernel/contract"
	appProviderContract "github.com/valkyrjaio/valkyrja-go/vN/application/provider/contract"
	httpContract "github.com/valkyrjaio/valkyrja-go/vN/http/routing/provider/contract"
)

// ComponentProviderContract defines a component provider that declares HTTP routes.
type ComponentProviderContract interface {
	appProviderContract.ComponentProviderContract

	// GetHttpProviders returns the component's HTTP route providers.
	GetHttpProviders(app appContract.ApplicationContract) []httpContract.HttpRouteProviderContract
}
```

A component implements only the protocol contracts for which it returns routes. A component with no routes implements
`ComponentProviderContract` alone.

### UserComponentProvider Implementation

```go
package provider

import (
	appContract "github.com/valkyrjaio/valkyrja-go/vN/application/kernel/contract"
	appProviderContract "github.com/valkyrjaio/valkyrja-go/vN/application/provider/contract"
	ctnContract "github.com/valkyrjaio/valkyrja-go/vN/container/provider/contract"
	evtContract "github.com/valkyrjaio/valkyrja-go/vN/event/provider/contract"
	httpAppProvider "github.com/valkyrjaio/valkyrja-go/vN/http/application/provider"
	httpContract "github.com/valkyrjaio/valkyrja-go/vN/http/routing/provider/contract"
)

type UserComponentProvider struct{}

func (p *UserComponentProvider) GetComponentProviders(
	app appContract.ApplicationContract,
) []appProviderContract.ComponentProviderContract {
	return []appProviderContract.ComponentProviderContract{
		&httpAppProvider.HttpApplicationComponentProvider{}, // User depends on HTTP
	}
}

func (p *UserComponentProvider) GetContainerProviders(
	app appContract.ApplicationContract,
) []ctnContract.ServiceProviderContract {
	return []ctnContract.ServiceProviderContract{
		&UserServiceProvider{},
		&UserMiddlewareServiceProvider{},
	}
}

func (p *UserComponentProvider) GetEventProviders(
	app appContract.ApplicationContract,
) []evtContract.ListenerProviderContract {
	return []evtContract.ListenerProviderContract{
		&UserListenerProvider{},
	}
}

func (p *UserComponentProvider) GetHttpProviders(
	app appContract.ApplicationContract,
) []httpContract.HttpRouteProviderContract {
	return []httpContract.HttpRouteProviderContract{
		&UserHttpRouteProvider{},
	}
}
```

---

## ServiceProviderContract

Container bindings provider. `Publishers()` returns a map of binding key string to publisher function reference. The
build tool reads the map from AST, and does not read the body of a publisher. A publisher is a method of the provider, or a
package-level function.

The generated file has no receiver `p`. The build tool therefore writes a method reference on a new provider value, such as
`(&userProvider.UserServiceProvider{}).PublishUserRepository`, where `userProvider` is the import alias of
the package. The tool qualifies a package-level function with its package.

```go
// package: github.com/valkyrjaio/valkyrja-go/vN/container/provider/contract
package contract

import ctnContract "github.com/valkyrjaio/valkyrja-go/vN/container/manager/contract"

// ServiceProviderContract defines what a container service provider must implement.
//
// Publishers() returns a map of binding key to publisher function reference.
// The map must be a simple map literal — no conditional logic permitted.
// Each value must be a method reference on the same struct OR a package-level
// function reference. The build tool reads the map from AST, and writes each
// function reference into the generated file.
//
// Example:
//
//	func (p *UserServiceProvider) Publishers() map[string]ctnContract.PublishFunc {
//		return map[string]ctnContract.PublishFunc{
//			constant.UserRepositoryContractServiceID: p.PublishUserRepository,
//			// or a package-level function:
//			// constant.UserRepositoryContractServiceID: PublishUserRepository,
//		}
//	}
type ServiceProviderContract interface {
	// Publishers returns a map of binding key to publisher function reference.
	// Must be a simple map literal — no conditional logic permitted.
	Publishers() map[string]ctnContract.PublishFunc
}
```

A publisher takes the container and returns an `error`:

```go
type PublishFunc func(container ContainerContract) error
```

### UserServiceProvider Implementation

```go
package provider

import (
	"app/repository"
	"app/repository/constant"
	ctnContract "github.com/valkyrjaio/valkyrja-go/vN/container/manager/contract"
)

type UserServiceProvider struct{}

// Publishers returns the map of binding key to publisher function reference.
// Build tool reads this map from AST, and writes each function reference into
// the generated file.
func (p *UserServiceProvider) Publishers() map[string]ctnContract.PublishFunc {
	return map[string]ctnContract.PublishFunc{
		constant.UserRepositoryContractServiceID: p.PublishUserRepository,
	}
}

// PublishUserRepository publishes the UserRepository binding.
// No annotation needed — discovered via Publishers() map.
func (p *UserServiceProvider) PublishUserRepository(c ctnContract.ContainerContract) error {
	// getDatabase resolves the key of the database and asserts the type.
	database, err := getDatabase(c)
	if err != nil {
		return err
	}

	c.SetSingleton(
		constant.UserRepositoryContractServiceID,
		repository.NewUserRepository(database),
	)

	return nil
}

// Package-level function alternative. The build tool reads this form too.
// Useful for complex logic that doesn't need receiver state.
func PublishUserRepository(c ctnContract.ContainerContract) error {
	database, err := getDatabase(c)
	if err != nil {
		return err
	}

	c.SetSingleton(
		constant.UserRepositoryContractServiceID,
		repository.NewUserRepository(database),
	)

	return nil
}
```

[`README.md`](README.md#closure-based-bindings) holds the body of `getDatabase`.

---

## HttpRouteProviderContract

HTTP route provider. Go has no annotations, so the contract declares `GetRoutes()` only. Routes are complete data
structures. Each one carries the path, the name, the request methods, the constraints, the middleware, and the handler
together.

```go
// package: github.com/valkyrjaio/valkyrja-go/vN/http/routing/provider/contract
package contract

import dataContract "github.com/valkyrjaio/valkyrja-go/vN/http/routing/data/contract"

// HttpRouteProviderContract defines what an HTTP route provider must implement.
type HttpRouteProviderContract interface {
	// GetRoutes returns a list of explicit route definitions.
	// Routes are complete data structures — they carry path pattern, name,
	// request methods, dynamic segment constraints, middleware, and handler together.
	// They cannot be expressed as a publisher-style map without losing
	// the metadata the router needs to build its dispatcher index.
	// Must be a simple slice literal — no conditional logic permitted.
	GetRoutes() []dataContract.RouteContract
}
```

### UserHttpRouteProvider Implementation

```go
package provider

import (
	ctnContract "github.com/valkyrjaio/valkyrja-go/vN/container/manager/contract"
	"github.com/valkyrjaio/valkyrja-go/vN/http/message/constant"
	msgContract "github.com/valkyrjaio/valkyrja-go/vN/http/message/response/contract"
	"github.com/valkyrjaio/valkyrja-go/vN/http/routing/data"
	dataContract "github.com/valkyrjaio/valkyrja-go/vN/http/routing/data/contract"
)

type UserHttpRouteProvider struct{}

func (p *UserHttpRouteProvider) GetRoutes() []dataContract.RouteContract {
	return []dataContract.RouteContract{
		// No request method, so the route answers HEAD and GET.
		&data.Route{
			Path:    "/users",
			Name:    "users.index",
			Handler: p.IndexUsers,
		},
		&data.Route{
			Path:           "/users",
			Name:           "users.store",
			Handler:        p.StoreUser,
			RequestMethods: []constant.RequestMethod{constant.RequestMethodPost},
		},
	}
}

func (p *UserHttpRouteProvider) IndexUsers(
	c ctnContract.ContainerContract,
	route dataContract.RouteContract,
) (msgContract.ResponseContract, error) {
	// getUserController resolves the key of the controller and asserts the type.
	controller, err := getUserController(c)
	if err != nil {
		return nil, err
	}

	return controller.Index(route)
}

// StoreUser has the same form as IndexUsers.
```

**Write the route struct itself in the list, with named fields.** A route has no constructor function. Go has no named
argument and no default argument, so a constructor would need every field, in one order. A struct literal names each field,
and it leaves out each field that keeps its default.

- **A field that is left out takes the default of the route.** The getter returns the default. For example,
  `GetRequestMethods` returns HEAD and GET when `RequestMethods` is empty.
- **The path, the name and the handler are required.** The compiler does not report a missing field. The route collection
  must therefore return an error when one of them is missing. Sindri reads the literal and does not run the
  collection, so Sindri must check these fields itself, and must stop when one is missing.
- **The zero value of each optional field must mean the default.** A `bool` that is left out is `false`. A field whose default is
  true therefore states the opposite, and the getter keeps the name and the value that the contract gives.
- **Each struct declares every field itself.** A literal cannot name a field that an embedded struct promotes. So
  `data.DynamicRoute` does not embed `data.Route`, and a dynamic route has the same flat form.
- **No function call builds a route.** The build tool reads the struct literal from AST, and resolves no function call. A
  helper for one request method, such as `data.Get(...)`, therefore stops the build tool.

A Cli, gRPC or Queue route and an event listener have the same form:

```go
&data.Listener{
	EventID: constant.UserCreatedEventID,
	Name:    "users.created.welcome",
	Handler: p.SendWelcome,
}
```

---

## CliRouteProviderContract

```go
// package: github.com/valkyrjaio/valkyrja-go/vN/cli/routing/provider/contract
package contract

import dataContract "github.com/valkyrjaio/valkyrja-go/vN/cli/routing/data/contract"

// CliRouteProviderContract defines what a CLI route provider must implement.
type CliRouteProviderContract interface {
	// GetRoutes returns a list of explicit CLI route definitions.
	// Must be a simple slice literal — no conditional logic permitted.
	GetRoutes() []dataContract.RouteContract
}
```

---

## ListenerProviderContract

```go
// package: github.com/valkyrjaio/valkyrja-go/vN/event/provider/contract
package contract

import dataContract "github.com/valkyrjaio/valkyrja-go/vN/event/data/contract"

// ListenerProviderContract defines what an event listener provider must implement.
type ListenerProviderContract interface {
	// GetListeners returns a list of explicit listener definitions.
	// Listeners are complete data structures — they carry event id, name,
	// and handler together. Cannot be expressed as a key/body map without
	// losing the metadata the event dispatcher requires.
	// Must be a simple slice literal — no conditional logic permitted.
	GetListeners() []dataContract.ListenerContract
}
```

---

## Build Tool Contract

Any method or function the build tool reads must return a single flat literal with no logic:

```go
// ✅ simple slice of route objects, each handler a method reference
return []dataContract.RouteContract{
	&data.Route{Path: "/users", Name: "users.index", Handler: p.IndexUsers},
}

// ✅ simple map with method reference
return map[string]PublishFunc{
	UserRepositoryContractServiceID: p.PublishUserRepository,
}

// ✅ simple map with package-level function reference
return map[string]PublishFunc{
	UserRepositoryContractServiceID: PublishUserRepository,
}

// ❌ conditional logic
if condition {
	return []dataContract.RouteContract{...}
}

// ❌ variable accumulation
routes := []dataContract.RouteContract{}
routes = append(routes, ...)
return routes
```

---

## Handler Method Pointer Convention

Each handler is an exported **method on the provider struct** that defines the route or the listener. Go has no static
method, so a method of the provider takes its place. This is the same pattern used by `Publishers()` in service providers.
Only a publisher can also be a package-level function.

**Why:** Sindri writes a reference to the handler into the generated file, and cannot write a function body there. The
reference names the provider type, so Sindri searches no other type for the method. The tool needs no conflict detection
and no registry. Another package can name an exported identifier only. An unexported handler or publisher therefore cannot
appear in a generated file of another package.

Declare each handler in the file of its provider. Go permits a method in another file of the package, so review enforces
this rule.

```
✅ Exported method reference on the same provider struct
✅ Package-level function — publishers only

❌ Inline closures or lambdas in route/listener definitions
❌ Unexported handlers and publishers
❌ Handler methods on a different struct
```

---

## Design Note — Why Routes Cannot Use a Publisher-Style Map

An early consideration was expressing routes the same way as container bindings — a map of route identifier to handler
function, with the build tool reading function bodies directly, eliminating the need for `GetRoutes()` entirely. This
was rejected because routes are multi-dimensional data structures, not simple key→publisher pairs.

A route carries these fields in addition to the handler:

- the path, the name and the request methods
- the middleware of each stage
- an optional request struct and an optional response struct
- for a dynamic route, the regex and the parameters, each with its constraint and its default

One struct literal holds these fields together. Decomposing the literal into a key/function-body map would lose all
metadata the router needs to build its dispatcher index and compile route regexes.

The same reasoning applies to listeners. A listener carries the event id and the name alongside the handler. These cannot
be expressed as a flat key/body map without losing the data the event dispatcher requires.

Container bindings by contrast are simple key→publisher pairs. The binding key IS the complete identity. This is why
`Publishers()` works as a map but `GetRoutes()` must return complete route objects.
