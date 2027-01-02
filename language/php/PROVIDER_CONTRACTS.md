# Valkyrja Provider Contracts — PHP

## Overview

The PHP provider contracts use instance methods that return provider instances directly:

- `new X()` used in array literals — PHP-Parser's `Expr\New_` AST node carries the class name directly
- Instance methods on `ComponentProviderContract` and each protocol's `ComponentProviderContract` that extends it — the framework instantiates providers and calls methods directly
- `publishers()` is an instance method returning a map of binding key to static callable reference
- `#[Handler]` on annotated controller methods, and the Event component's own `#[Handler]` on annotated listener
  methods — build tool reads attribute argument from AST
- All methods must return simple array literals with no conditional logic

### PHP Works Without Cache

Provider methods return instances directly. The framework traverses the provider tree by direct method calls — no
string lookup, no registry needed. The HTTP application collects HTTP route providers only from the component providers
that implement Http's `ComponentProviderContract`:

```php
use Valkyrja\Http\Application\Provider\Contract\ComponentProviderContract as HttpComponentProviderContract;

// framework bootstrap — direct method calls, no cache needed
foreach ($app->getProviders() as $component) {
    foreach ($component->getContainerProviders($app) as $provider) {
        $providers->register($provider); // direct call ✅
    }
    if (! $component instanceof HttpComponentProviderContract) {
        continue; // the component serves no HTTP routes
    }
    foreach ($component->getHttpProviders($app) as $provider) {
        foreach ($provider->getRoutes() as $route) { // direct call ✅
            $collection->add($processor->route($route));
        }
    }
}
```

`register()` of the provider collection stores each publisher of the `publishers()` map, and the container asks the
collection to run one when something first resolves its id. Never pass a publisher to `bind()`. `bind()` takes a factory that returns the service, and a publisher
returns nothing.

Cache is a cold-start optimization for CGI and serverless deployments. Direct method calls are the
runtime-correct path; the cache eliminates repeated traversal only.

---

## ComponentProviderContract

The aggregator of a component or of a subcomponent. Returns arrays of sub-provider **instances** by category. Build
tool reads return values directly from AST — must be simple array literals with no conditional logic. Each array
element must be a `new X()` expression — Sindri reads `Expr\New_.class` (a `Name` node) to extract the provider class
name.

```php
// package: Valkyrja\Application\Provider\Contract
namespace Valkyrja\Application\Provider\Contract;

use Valkyrja\Application\Kernel\Contract\ApplicationContract;
use Valkyrja\Container\Provider\Contract\ServiceProviderContract;
use Valkyrja\Event\Provider\Contract\ListenerProviderContract;

interface ComponentProviderContract
{
    /**
     * Get the component providers this component depends on.
     * The framework ensures all listed components are fully registered
     * before this component's providers are registered.
     * Must return a simple array literal — no conditional logic.
     * Each element must be a new X() expression.
     *
     * @return array<ComponentProviderContract>
     */
    public function getComponentProviders(ApplicationContract $app): array;

    /**
     * Get the component's container service providers.
     * Must return a simple array literal — no conditional logic.
     *
     * @return array<ServiceProviderContract>
     */
    public function getContainerProviders(ApplicationContract $app): array;

    /**
     * Get the component's event listener providers.
     * Must return a simple array literal — no conditional logic.
     *
     * @return array<ListenerProviderContract>
     */
    public function getEventProviders(ApplicationContract $app): array;
}
```

Each protocol has its own contract in its `Application\Provider\Contract` namespace, under the same name. The protocol
contract extends the shared `ComponentProviderContract` and adds one getter. A `use` alias qualifies the shared contract.
The Cli, Grpc and Queue contracts have the same shape as the HTTP contract:

```php
// package: Valkyrja\Http\Application\Provider\Contract
namespace Valkyrja\Http\Application\Provider\Contract;

use Valkyrja\Application\Kernel\Contract\ApplicationContract;
use Valkyrja\Application\Provider\Contract\ComponentProviderContract as ParentComponentProviderContract;
use Valkyrja\Http\Routing\Provider\Contract\HttpRouteProviderContract;

interface ComponentProviderContract extends ParentComponentProviderContract
{
    /**
     * Get the component's HTTP route providers.
     * Must return a simple array literal — no conditional logic.
     *
     * @return array<HttpRouteProviderContract>
     */
    public function getHttpProviders(ApplicationContract $app): array;
}
```

A component implements only the protocol contracts for which it returns routes. A component with no routes implements
`ComponentProviderContract` alone.

### AppHttpComponentProvider Implementation

```php
namespace App\Http\Provider;

use App\Provider\UserServiceProvider;
use Valkyrja\Application\Kernel\Contract\ApplicationContract;
use Valkyrja\Http\Application\Provider\Contract\ComponentProviderContract;
use Valkyrja\Http\Application\Provider\HttpApplicationComponentProvider;
use Valkyrja\Session\Provider\SessionComponentProvider;

class AppHttpComponentProvider implements ComponentProviderContract
{
    public function getComponentProviders(ApplicationContract $app): array
    {
        return [
            new HttpApplicationComponentProvider(),  // the components that HTTP needs
            new SessionComponentProvider(),          // the application uses Session
        ];
    }

    public function getContainerProviders(ApplicationContract $app): array
    {
        return [
            new AppHttpServiceProvider(),
            new UserServiceProvider(),
        ];
    }

    public function getEventProviders(ApplicationContract $app): array
    {
        return [
            new AppHttpListenerProvider(),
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

---

## ServiceProviderContract

Container bindings provider. `publishers()` returns a map of binding key to publisher callable reference. The build tool
reads the map from AST and writes each callable reference into the generated class. It never reads the body of the
publisher.

```php
namespace Valkyrja\Container\Provider\Contract;

use Valkyrja\Container\Manager\Contract\ContainerContract;

interface ServiceProviderContract
{
    /**
     * Any custom publishers for services provided by this provider.
     *
     * The map must be a simple array literal — no conditional logic.
     * Each value must be a static callable on the same class.
     * The build tool reads the map from AST and carries each callable
     * reference into the cache.
     *
     * @return array<class-string, callable(ContainerContract): void>
     *
     * Example:
     *   return [
     *       UserRepositoryContract::class => [self::class, 'publishUserRepository'],
     *   ];
     *
     *   public static function publishUserRepository(ContainerContract $container): void
     *   {
     *       $container->setSingleton(
     *           UserRepositoryContract::class,
     *           new UserRepository($container->getSingleton(DatabaseContract::class))
     *       );
     *   }
     */
    public function publishers(): array;
}
```

### UserServiceProvider Implementation

```php
namespace App\Provider;

use Valkyrja\Container\Manager\Contract\ContainerContract;
use Valkyrja\Container\Provider\Contract\ServiceProviderContract;
use App\Repository\UserRepository;
use App\Repository\Contract\UserRepositoryContract;
use App\Service\Contract\DatabaseContract;

class UserServiceProvider implements ServiceProviderContract
{
    /**
     * Build tool reads this map from AST and carries each callable
     * reference into the cache.
     */
    public function publishers(): array
    {
        return [
            UserRepositoryContract::class => [self::class, 'publishUserRepository'],
        ];
    }

    /**
     * No annotation needed — method is discovered via publishers() map.
     */
    public static function publishUserRepository(ContainerContract $container): void
    {
        $container->setSingleton(
            UserRepositoryContract::class,
            new UserRepository($container->getSingleton(DatabaseContract::class))
        );
    }
}
```

---

## HttpRouteProviderContract

HTTP route provider. The sources: annotated controller classes (scanned for `#[Handler]`) and explicit route object
definitions.

```php
namespace Valkyrja\Http\Routing\Provider\Contract;

use Valkyrja\Http\Routing\Data\Contract\RouteContract;

interface HttpRouteProviderContract
{
    /**
     * Get a list of attributed controller or action classes.
     * Build tool scans each class for #[Handler] attributes.
     * Returns empty array if using explicit routes only.
     * Must return a simple array literal — no conditional logic.
     *
     * @return array<class-string>
     */
    public function getControllerClasses(): array;

    /**
     * Get a list of explicit route definitions.
     * Routes are complete data structures — they carry request methods, path, name,
     * dynamic segment constraints, middleware, and handler together.
     * Must return a simple array literal — no conditional logic.
     *
     * @return array<RouteContract>
     */
    public function getRoutes(): array;
}
```

### UserHttpRouteProvider Implementation

```php
namespace App\Http\Provider;

use Valkyrja\Container\Manager\Contract\ContainerContract;
use Valkyrja\Http\Message\Response\Contract\ResponseContract;
use Valkyrja\Http\Routing\Data\Contract\RouteContract;
use Valkyrja\Http\Routing\Data\Route;
use Valkyrja\Http\Routing\Provider\Contract\HttpRouteProviderContract;
use App\Http\Controller\UserController;
use App\Http\Controller\OrderController;

class UserHttpRouteProvider implements HttpRouteProviderContract
{
    public function getControllerClasses(): array
    {
        return [
            UserController::class,
            OrderController::class,
        ];
    }

    /**
     * Handler is a callable on this same class.
     * Sindri carries the callable reference into the cache, and never reads the handler method body.
     */
    public function getRoutes(): array
    {
        return [
            new Route(path: '/orders', name: 'orders.index', handler: [self::class, 'indexOrders']),
        ];
    }

    /** Handler method lives on the same class — all imports self-contained. */
    public static function indexOrders(ContainerContract $c, RouteContract $route): ResponseContract
    {
        return $c->getSingleton(OrderController::class)->index();
    }
}
```

A path with a dynamic segment takes a `DynamicRoute`, which adds the parameters. An empty `regex` is correct here,
because the framework derives the regex of the whole path from the parameters:

```php
new DynamicRoute(
    path: '/orders/{id}',
    name: 'orders.show',
    regex: '',
    parameters: [new Parameter(name: 'id', regex: '[0-9]+')],
    handler: [self::class, 'showOrder'],
)
```

---

## Annotated Controller — PHP

`#[Handler]` lives on the **implementation method** and carries a callable reference — class + method name. The handler
may live on the controller, the route provider, or any other class. The attribute names the class, so the build tool
needs no rule for where the handler is.

**Handler on the same controller:**

```php
namespace App\Http\Controller;

use Valkyrja\Container\Manager\Contract\ContainerContract;
use Valkyrja\Http\Message\Enum\RequestMethod;
use Valkyrja\Http\Message\Request\Contract\ServerRequestContract;
use Valkyrja\Http\Message\Response\Contract\ResponseContract;
use Valkyrja\Http\Routing\Attribute\Parameter;
use Valkyrja\Http\Routing\Attribute\Route;
use Valkyrja\Http\Routing\Attribute\Route\Handler;
use Valkyrja\Http\Routing\Data\Contract\DynamicRouteContract;
use Valkyrja\Http\Routing\Data\Contract\RouteContract;
use App\Service\Contract\UserServiceContract;

class UserController
{
    public function __construct(
        protected UserServiceContract $userService,
    ) {
    }

    #[Route(path: '/users/{id}', name: 'users.show', requestMethods: [RequestMethod::GET])]
    #[Parameter(name: 'id', regex: '[0-9]+')]
    #[Handler([UserController::class, 'showHandler'])]
    public function show(string $id): ResponseContract
    {
        return $this->userService->findById($id)->toResponse();
    }

    #[Route(path: '/users', name: 'users.store', requestMethods: [RequestMethod::POST])]
    #[Handler([UserController::class, 'storeHandler'])]
    public function store(ServerRequestContract $request): ResponseContract
    {
        // actual implementation
    }

    // Sindri carries the reference to this method into the cache, and never reads the body.
    // A path with a dynamic segment gives the handler a DynamicRouteContract.
    public static function showHandler(ContainerContract $c, RouteContract $route): ResponseContract
    {
        /** @var DynamicRouteContract $route */
        return $c->getSingleton(self::class)->show($route->getParameter('id')->getValue());
    }

    public static function storeHandler(ContainerContract $c, RouteContract $route): ResponseContract
    {
        // The request is in the container only.
        return $c->getSingleton(self::class)->store($c->getSingleton(ServerRequestContract::class));
    }
}
```

**Handler on the route provider:**

```php
class UserController
{
    // #[Handler] points to the route provider — Sindri carries the reference into the cache
    #[Route(path: '/users/{id}', name: 'users.show', requestMethods: [RequestMethod::GET])]
    #[Parameter(name: 'id', regex: '[0-9]+')]
    #[Handler([UserHttpRouteProvider::class, 'showUser'])]
    public function show(string $id): ResponseContract
    {
        // actual implementation
    }
}

class UserHttpRouteProvider implements HttpRouteProviderContract
{
    // The imports of this file serve this method. The controller needs none of them.
    public static function showUser(ContainerContract $c, RouteContract $route): ResponseContract
    {
        /** @var DynamicRouteContract $route */
        return $c->getSingleton(UserController::class)->show($route->getParameter('id')->getValue());
    }
}
```

---

## CliRouteProviderContract

```php
namespace Valkyrja\Cli\Routing\Provider\Contract;

use Valkyrja\Cli\Routing\Data\Contract\RouteContract;

interface CliRouteProviderContract
{
    /** @return array<class-string> */
    public function getControllerClasses(): array;

    /** @return array<RouteContract> */
    public function getRoutes(): array;
}
```

---

## GrpcRouteProviderContract and QueueRouteProviderContract

Both contracts have the shape of `CliRouteProviderContract`. Each one returns the `RouteContract` of its own protocol:

- `Valkyrja\Grpc\Routing\Provider\Contract\GrpcRouteProviderContract`
- `Valkyrja\Queue\Routing\Provider\Contract\QueueRouteProviderContract`

---

## ListenerProviderContract

```php
namespace Valkyrja\Event\Provider\Contract;

use Valkyrja\Event\Data\Contract\ListenerContract;

interface ListenerProviderContract
{
    /** @return array<class-string> */
    public function getListenerClasses(): array;

    /** @return array<ListenerContract> */
    public function getListeners(): array;
}
```

---

## Build Tool Contract

Any method the build tool reads must return a single flat literal with no logic:

```php
// ✅ simple array of instances
return [new AppHttpServiceProvider(), new UserServiceProvider()];

// ✅ simple map with callable reference
return [UserRepositoryContract::class => [self::class, 'publishUserRepository']];

// ✅ simple array of route objects
return [new Route(path: '/users', name: 'users.index', handler: [self::class, 'indexUsers'])];

// ❌ conditional logic
if ($condition) { return [new UserServiceProvider()]; }

// ❌ variable accumulation
$routes = []; $routes[] = $route; return $routes;

// ❌ inline closures as route handlers
return [new Route(path: '/users', name: 'users.index', handler: static fn ($c, $route) => new Response())];

// ❌ a static factory call in place of a constructor
return [OrderRoutes::index()];
```

The build tool does not run the method. It reads the class and the arguments of a `new` expression, so a static factory
call gives it nothing to read.

---

## Handler Method Pointer Convention

A handler is a static method, and its place depends on how the route or the listener is declared:

- **In a provider list** — the handler is a **static method on the same class** as the provider. This is the same pattern
  used by `publishers()` in service providers.
- **On an annotated method** — the handler is the static method that the `#[Handler]` attribute names, on any class.

**Why:** Sindri carries a reference to the handler into the generated class. The body of the handler stays in its own
file, with the imports of that file. So Sindri needs no cross-file import aggregation, no conflict detection, and no
registry. Two handlers that import different classes under one short name never meet in the generated class.

A provider list keeps the handler on the same class, so one file holds the route, its handler and the imports of both.

```
✅ In a provider list, a callable on the same class: [self::class, 'methodName']
✅ On an annotated method, a callable on any class: [UserHttpRouteProvider::class, 'showUser']

❌ Inline closures or lambdas in route/listener definitions
❌ In a provider list, a handler method on a different class
```

---

## Design Note — Why Routes Cannot Use a Publisher-Style Map

An early consideration was expressing routes the same way as container bindings — a map of route key to handler callable.
This was rejected because routes are multi-dimensional data structures, not simple key→publisher pairs.

A route carries its request methods, its path, its name, its parameters with their constraints and defaults, its regex,
its middleware for each stage, and its request and response structs — all in addition to the handler. The
`new DynamicRoute(...)` expression populates all of these fields together. Decomposing this into a key/handler map would
lose all metadata the router needs to build its dispatcher index.

The same reasoning applies to listeners. A listener carries its event id and its name alongside the handler. A flat
key/handler map would lose the data the event dispatcher requires.

The key is a second problem. A binding is keyed by the id it produces. The path and the methods of a route are in the
route itself, and the event id of a listener is in the listener itself. So the key is not available until the route or
the listener is built.

Container bindings by contrast are simple key→publisher pairs. This is why `publishers()` works as a map but `getRoutes()`
must return complete route objects.
