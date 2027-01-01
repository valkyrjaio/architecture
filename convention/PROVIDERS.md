# Providers

Providers are the mechanism by which Valkyrja's framework and application code is wired together. They register
container bindings, routes, CLI commands, and event listeners. This document covers the provider type hierarchy, the
naming convention, and the contracts each provider type must satisfy.

---

## Provider Type Hierarchy

The component provider contracts return the leaf provider contracts. Each contract has a distinct responsibility:

```
ComponentProviderContract              — top-level aggregator per component
  ├── getComponentProviders()          — declares dependencies on other components
  ├── ServiceProviderContract          — container bindings (publishers map)
  └── ListenerProviderContract         — event listeners

Http/Application/Provider/Contract/ComponentProviderContract    — extends ComponentProviderContract
  └── HttpRouteProviderContract                                 — HTTP routes and controllers

Cli/Application/Provider/Contract/ComponentProviderContract     — extends ComponentProviderContract
  └── CliRouteProviderContract                                  — CLI commands and controllers

Grpc/Application/Provider/Contract/ComponentProviderContract    — extends ComponentProviderContract
Queue/Application/Provider/Contract/ComponentProviderContract   — extends ComponentProviderContract
```

The shared `ComponentProviderContract` lives in `Application/Provider/Contract`. Each protocol's contract lives in that
protocol's `Application` subcomponent, and carries the same name.

A `ComponentProvider` groups the leaf providers for a given component. It is the entry point the application config
references. The leaf providers are the ones that register things.

---

## ComponentProviderContract

The top-level aggregator. One per component. The shared contract declares the three operations that every component
has.

```php
// PHP
interface ComponentProviderContract
{
    public function getComponentProviders(ApplicationContract $app): array;
    public function getContainerProviders(ApplicationContract $app): array;
    public function getEventProviders(ApplicationContract $app): array;
}
```

Each protocol has its own contract. The protocol contract extends the shared contract and adds one getter for the
protocol's route providers. The protocol contract has the shared contract's name, so the port qualifies the shared one:

```php
// PHP
namespace Valkyrja\Http\Application\Provider\Contract;

use Valkyrja\Application\Kernel\Contract\ApplicationContract;
use Valkyrja\Application\Provider\Contract\ComponentProviderContract as ParentComponentProviderContract;

interface ComponentProviderContract extends ParentComponentProviderContract
{
    public function getHttpProviders(ApplicationContract $app): array;
}
```

| Contract                                                        | Adds                  |
| --------------------------------------------------------------- | --------------------- |
| `Http/Application/Provider/Contract/ComponentProviderContract`  | `getHttpProviders()`  |
| `Cli/Application/Provider/Contract/ComponentProviderContract`   | `getCliProviders()`   |
| `Grpc/Application/Provider/Contract/ComponentProviderContract`  | `getGrpcProviders()`  |
| `Queue/Application/Provider/Contract/ComponentProviderContract` | `getQueueProviders()` |

**A component implements only the protocol contracts for which it returns routes.** A component that declares no
routes implements the shared contract alone. No component returns an empty list for a protocol that it does not serve.

Every method must return a simple list literal. Do not use conditional logic, variables, or loops. Sindri reads these
lists from AST.

**`getComponentProviders()`** — returns the component providers this component depends on. The framework ensures all
listed components are fully registered before this component's providers are registered. This removes the burden of
manually ordering providers in the app config.

```php
namespace Valkyrja\Http\Provider;

use Valkyrja\Application\Kernel\Contract\ApplicationContract;
use Valkyrja\Http\Application\Provider\Contract\ComponentProviderContract;

class HttpComponentProvider implements ComponentProviderContract
{
    public function getComponentProviders(ApplicationContract $app): array
    {
        return [
            new ContainerComponentProvider(),  // HTTP depends on Container
            new EventComponentProvider(),      // HTTP depends on Event
        ];
    }

    public function getContainerProviders(ApplicationContract $app): array
    {
        return [
            new HttpServiceProvider(),
        ];
    }

    public function getEventProviders(ApplicationContract $app): array
    {
        return [
            new HttpRoutingListenerProvider(),
        ];
    }

    public function getHttpProviders(ApplicationContract $app): array
    {
        return [
            new UserHttpRouteProvider(),
        ];
    }
}
```

The example declares no `getCliProviders()`, because the component declares no CLI routes and does not implement Cli's
`ComponentProviderContract`.

**One ComponentProvider per component.** The application config lists only the ComponentProviders it directly uses —
transitive dependencies are resolved automatically via `getComponentProviders()`:

```php
class AppConfig implements ConfigContract
{
    public static function getProviders(): array
    {
        return [
            new HttpComponentProvider(),   // Container and Event loaded automatically
            new AppComponentProvider(),    // application-defined
        ];
    }
}
```

---

## ServiceProviderContract

Registers container bindings. Returns a map of binding key to publisher method reference.

```php
// PHP
interface ServiceProviderContract
{
    public function publishers(): array;
}
```

```java
// Java
public interface ServiceProviderContract {
    Map<Class<?>, Consumer<ContainerContract>> publishers();
}
```

```go
// Go
type ServiceProviderContract interface {
Publishers() map[string]func (ContainerContract)
}
```

```python
# Python
class ServiceProviderContract(ABC):
    @staticmethod
    @abstractmethod
    def publishers() -> dict[str, Callable[[ContainerContract], None]]: ...
```

```typescript
// TypeScript
interface ServiceProviderContract {
    publishers(): Record<string, (c: ContainerContract) => void>
}
```

**The `publishers()` map** — keys are binding identifiers, values are method references on the same class. Sindri reads
this from AST and writes each value into the generated `AppContainerData` in the same shape the provider declared it — a
method reference, not a lambda. A port whose language has no compile-time type
reference wraps that reference in a thunk in the generated file, for the import
reason in [`CONTAINER_BINDINGS.md`](CONTAINER_BINDINGS.md). The `provides()` method from
earlier versions is removed — the publishers map is the sole source of truth for what a service provider registers.

> **Cache compatibility:** Bindings registered imperatively inside `getContainerProviders()` (e.g. calling
> `$container->bindSingleton()` directly) are invisible to Sindri and will not appear in the generated cache. All bindings
> intended for cache-based deployments must be declared through service providers returned from `getContainerProviders()`.
> See [`SINDRI.md`](SINDRI.md) for the full explanation.

**The static `make()` factory** — an optional companion pattern for service classes. A publisher normally constructs the
service inline, and the service class carries no registration code. A service class may instead define a static `make()`
factory that receives the container and returns an instance. The publisher then delegates to it:

```php
class UserRepository implements UserRepositoryContract
{
    public static function make(ContainerContract $container, array $arguments = []): static
    {
        return new static($container->getSingleton(DatabaseContract::class));
    }
}

// Publisher delegates to the class's own factory
public static function publishUserRepository(ContainerContract $container): void
{
    $container->setSingleton(
        UserRepositoryContract::class,
        UserRepository::make($container)
    );
}
```

This moves ownership of instantiation into the class. Use it when more than one caller must reuse the construction step.
Otherwise construct the service in the publisher, which is the usual form. Neither form uses
reflection or autowiring.

```php
class HttpServiceProvider implements ServiceProviderContract
{
    public function publishers(): array
    {
        return [
            RouterContract::class     => [self::class, 'publishRouter'],
            MatcherContract::class    => [self::class, 'publishMatcher'],
            MiddlewareContract::class => [self::class, 'publishMiddleware'],
        ];
    }

    public static function publishRouter(ContainerContract $c): void
    {
        $c->setSingleton(RouterContract::class, new Router($c->getSingleton(MatcherContract::class)));
    }

    // ... other publisher methods
}
```

**The container wraps every registration, in every port.** A provider declares a method reference; the container wraps
it so that resolution always invokes something callable and no resolution path needs a conditional. The generated cache
holds the reference in the shape the provider declared it, which is what makes the cached and uncached paths behave
alike. See [`CONTAINER_BINDINGS.md`](CONTAINER_BINDINGS.md).

---

## HttpRouteProviderContract

Registers HTTP routes, either explicitly via `getRoutes()` or via annotated controller classes via
`getControllerClasses()`.

```php
// PHP
interface HttpRouteProviderContract
{
    public function getControllerClasses(): array;  // a port whose language declares a route on the class
    public function getRoutes(): array;
}
```

```go
// Go — no getControllerClasses(), annotations not supported
type HttpRouteProviderContract interface {
GetRoutes() []RouteContract
}
```

```typescript
// TypeScript — decorators are supported, so it declares getControllerClasses() too
interface HttpRouteProviderContract {
    getRoutes(): RouteContract[]
}
```

**Handler method pointer convention** — route handlers must be static methods on the same provider class, or named by
the handler attribute on an annotated controller ([`ATTRIBUTES.md`](ATTRIBUTES.md)). No inline closures or lambdas in
route definitions.

**Why handlers live on the route, not in a separate list** — an alternative design would have the provider expose a
separate `getHandlers()` method (or similar), leaving each route without a handler at definition time, and rely on the
router or collection to pair routes with handlers later. That approach is rejected for two reasons:

1. **Unnecessary coupling in the collection and the router.** The router and route collection have no reason to
   know about handler wiring. Keeping that logic inside them adds a layer of complexity that belongs nowhere near
   route resolution — handler wiring is purely a registration concern.
2. **Deferred, non-local binding.** When a route carries its handler directly, the relationship is self-evident and
   statically verifiable. Splitting them forces a reader (and any static analyser or build tool) to reconcile two
   separate lists and trust that they stay in sync. The Route object is the natural owner of its handler data; the
   provider is the natural place to write that data in; there is no reason to introduce a third party to join them.

```php
class UserHttpRouteProvider implements HttpRouteProviderContract
{
    public function getControllerClasses(): array
    {
        return [UserController::class, OrderController::class];
    }

    public function getRoutes(): array
    {
        return [
            HttpRoute::get('/users/{id}', [self::class, 'showUser']),
            HttpRoute::post('/users',     [self::class, 'createUser']),
        ];
    }

    public static function showUser(ContainerContract $c, RouteContract $route): ResponseContract
    {
        return $c->getSingleton(UserController::class)->show($route);
    }

    public static function createUser(ContainerContract $c, RouteContract $route): ResponseContract
    {
        return $c->getSingleton(UserController::class)->create($route);
    }
}
```

---

## CliRouteProviderContract

Identical structure to `HttpRouteProviderContract`. CLI commands instead of HTTP routes. Handler returns
`OutputContract` instead of `ResponseContract`.

```php
interface CliRouteProviderContract
{
    public function getControllerClasses(): array;  // a port whose language declares a route on the class
    public function getRoutes(): array;
}
```

---

## ListenerProviderContract

Registers event listeners, either explicitly via `getListeners()` or via annotated listener classes via
`getListenerClasses()`.

```php
// PHP
interface ListenerProviderContract
{
    public function getListenerClasses(): array;  // a port whose language declares a route on the class
    public function getListeners(): array;
}
```

```go
// Go — no getListenerClasses()
type ListenerProviderContract interface {
GetListeners() []ListenerContract
}
```

```php
class UserEventListenerProvider implements ListenerProviderContract
{
    public function getListenerClasses(): array
    {
        return [UserCreatedListener::class];
    }

    public function getListeners(): array
    {
        return [
            Listener::on(UserCreatedEvent::class, [self::class, 'onUserCreated']),
        ];
    }

    public static function onUserCreated(ContainerContract $c, array $args): mixed
    {
        return $c->getSingleton(UserCreatedListener::class)->handle($args['user_id']);
    }
}
```

**Why handlers live on the listener, not in a separate list** — the same rationale applies here as for HTTP routes. A
design where the provider holds a parallel `getHandlers()` list and the event dispatcher pairs listeners with handlers
after the fact adds indirection to the dispatcher and collection that serves no purpose. The listener object is the
natural owner of its handler; keeping the two co-located makes the binding explicit, statically checkable, and trivially
testable without touching the dispatcher at all.

---

## Naming Convention

All provider implementations — framework and application-defined — must be **uniquely named across the entire framework
**. The naming rule has the same recursive shape as the throwable naming rule, and its test is framework-wide
uniqueness: prepend parent component (and subcomponent if needed) names until the name is unique. A throwable asks a
wider question, because a caller catches one beside throwables of other components.

### The Forcing Function

The generated data class of each major component references providers from multiple components in a single generated
file. Identical class names across components produce namespace
collisions that prevent compilation. Unique names are a hard requirement, not a style preference.

**Why this wasn't a problem in PHP:** PHP callables in the cache used fully qualified class names —
`\Valkyrja\Http\Provider\HttpServiceProvider::publishRouter`. No import statement required, no collision possible. Two
classes named `ServiceProvider` in different namespaces coexist without conflict because the FQN distinguishes them.

Other languages do not support this:

- **Java** — `import` statements at the top of the file; two classes with the same simple name require aliasing or FQN
  usage throughout, which is non-idiomatic
- **Go** — package-qualified names (`http.ServiceProvider` vs `container.ServiceProvider`) would work but Go's
  convention is to use the unqualified name after import, which collides
- **Python** — `from app.http.provider import ServiceProvider` and `from app.container.provider import ServiceProvider`
  in the same generated file is a straight name collision — one overwrites the other
- **TypeScript** — same as Python; named imports collide on the simple name

Unique class names across the framework eliminate the collision entirely — no aliasing, no FQN workarounds, no
language-specific hacks. The convention that PHP could get away without now becomes a hard requirement for the
multi-language ports.

**Cross-application and package collisions:** The naming convention solves collisions within the framework but does not
prevent collisions between the framework and application code, or between third-party packages. If a developer's
application class name collides with a package class name in the generated file, that is the developer's responsibility
to resolve — the same way any import conflict in their codebase is theirs to fix. Sindri generates the best output it
can from what it reads and aggregates. The developer is responsible for ensuring the generated file is valid.

### The Pattern

```
ComponentName + Type + Provider
```

Where `Type` is one of:

- `Component` — top-level aggregator (one per component)
- `Service` — container bindings
- `HttpRoute` — HTTP route definitions
- `CliRoute` — CLI route definitions
- `GrpcRoute` — gRPC route definitions
- `QueueRoute` — Queue route definitions
- `Listener` — event listener definitions

For shared subcomponents, prepend until the name is unique across the framework:

```
HttpRouting + HttpRoute + Provider = HttpRoutingHttpRouteProvider
```

### The Uniqueness Rule

> Is this name unique across the entire framework? If no, prepend the immediate parent name and ask again.

```
ServiceProvider           — not unique (every component has one)
HttpServiceProvider       — unique ✅

RouteProvider             — not unique (HTTP and CLI both have routes)
HttpRouteProvider         — unique ✅

MiddlewareProvider        — not unique (HTTP and CLI could both have middleware)
HttpMiddlewareProvider    — unique ✅
```

### Framework Provider Names

```
HttpComponentProvider               top-level HTTP aggregator
HttpServiceProvider                 HTTP container bindings
HttpRouteProvider                   HTTP route definitions
HttpListenerProvider                HTTP-related event listeners

ContainerComponentProvider          top-level Container aggregator
ContainerServiceProvider            Container bindings

EventComponentProvider              top-level Event aggregator
EventServiceProvider                Event container bindings
EventListenerProvider               Event listeners

CliComponentProvider                top-level CLI aggregator
CliServiceProvider                  CLI container bindings
CliRouteProvider                    CLI route definitions
```

For shared subcomponents where the subcomponent name alone is not unique, both parent and subcomponent prefix are
required:

```
HttpRoutingHttpRouteProvider        HTTP routing subcomponent routes
HttpRoutingListenerProvider         HTTP routing subcomponent listeners
```

A bridge ([`BIFROST.md`](../component/bifrost/BIFROST.md)) takes the names of both of its components:

```
CliHttpComponentProvider            the bridge from Cli to Http
```

### Application-Defined Providers

Application providers follow the same rule. A developer extending the HTTP service provider prefixes with their
application or feature name:

```
AppHttpServiceProvider              application-level HTTP service override
UserHttpRouteProvider               user feature HTTP routes
OrderHttpRouteProvider              order feature HTTP routes
UserEventListenerProvider           user feature event listeners
```

Never:

```
HttpServiceProvider     — conflicts with the framework class
ServiceProvider         — ambiguous across the entire codebase
RouteProvider           — ambiguous (HTTP? CLI?)
```

### The neutral name

A document or a test vector that names a framework provider for every port uses its **neutral name**. The neutral name
is the class name without its `Type` and `Provider` parts, in kebab case:

| Class                         | Type        | Neutral name  |
| ----------------------------- | ----------- | ------------- |
| `HttpServerComponentProvider` | `Component` | `http-server` |
| `HttpServerServiceProvider`   | `Service`   | `http-server` |
| `CliHttpCliRouteProvider`     | `CliRoute`  | `cli-http`    |

Two providers of one component have the same neutral name. The list that holds the name gives the type.

---

## The Provider Table

One table states what each framework component provider lists, so that no port drifts from the others. The table is
[`provider.component-provider.provider-lists.json`](https://github.com/valkyrjaio/forseti/blob/master/component/application/vectors/provider.component-provider.provider-lists.json),
and [`VECTORS.md`](https://github.com/valkyrjaio/forseti/blob/master/component/application/VECTORS.md) defines how a port tests it.

- **A row states every list, and an empty list is stated too.** The row states `null` for a protocol contract that the
  component does not implement.
- **A component lists each component that its bindings need.** A component that only a non-default adapter needs is
  suggested, and the list leaves it out. It is required when the application uses that adapter, so the application adds
  the component together with the adapter.
- **A component that only a default middleware needs is in the protocol's application row.** The application's config
  names the middleware, so the subcomponent that ships the middleware does not list it.
- **In the table, an optional component is only in the row of another optional component.** A port that has the component
  can also list it elsewhere, and its test ignores that name.

A change to a list starts in the table. Every port then changes with it.

---

## Build Tool Requirements

All provider list methods must satisfy the build tool contract — simple literals, no conditional logic:

```
✅ Simple list/array literal
✅ Class references (::class / .class / ClassName / string constants)
✅ Method pointer references ([self::class, 'method'])
✅ Route/Listener constructor calls with literal arguments

❌ Conditional logic (if / switch / ternary)
❌ Variable references
❌ Loops or variable accumulation
❌ Inline closures or lambdas as route handlers
❌ A static factory call (the tool resolves a class reference or a constructor call, nothing else)
```

If any provider method violates this contract Sindri skips the entry silently, so the binding is simply absent from the generated class. The application still
runs without cache — the provider tree is traversed at runtime instead.

---

## Provider Registration Flow

```
AppConfig.getProviders()
  → [HttpComponentProvider, AppComponentProvider]

HttpComponentProvider.getComponentProviders()
  → [ContainerComponentProvider, EventComponentProvider]
  — framework ensures these are registered first

HttpComponentProvider.getContainerProviders()
  → [HttpServiceProvider, HttpMiddlewareProvider]

HttpComponentProvider.getHttpProviders()   // HttpComponentProvider implements Http's ComponentProviderContract
  → [UserHttpRouteProvider, OrderHttpRouteProvider]

HttpComponentProvider.getEventProviders()
  → [HttpRoutingListenerProvider]

HttpServiceProvider.publishers()
  → { RouterContract::class => [self::class, 'publishRouter'], ... }

UserHttpRouteProvider.getRoutes()
  → [HttpRoute::get('/users/{id}', [self::class, 'showUser']), ...]

UserHttpRouteProvider.getControllerClasses()   // where the language declares a route on the class
  → [UserController::class, ...]
```

A protocol application reads a protocol getter only from the component providers that implement that protocol's
component provider contract. The HTTP application calls `getHttpProviders()` on each provider that implements Http's
`ComponentProviderContract`, and passes over every other provider.

At runtime (no cache) — the framework traverses this tree on every boot.
With cache — Sindri traverses this tree once at build time and writes the data classes. The framework loads the
data classes directly, skipping the tree entirely.
