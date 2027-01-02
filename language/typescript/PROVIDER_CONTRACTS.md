# Valkyrja Provider Contracts — TypeScript

## Overview

TypeScript provider contracts differ from PHP/Java in several important ways:

- Decorators are supported for routes and listeners, alongside explicit registration
- `new X()` used in array literals — `NewExpression` nodes carry the class name directly
- The methods of a provider contract are instance methods. The framework calls them on the provider instances
- Each publisher and each handler is a static method, because the generated cache calls them on the class
- Publisher methods have no annotation. The build tool reads from AST the map that `publishers()` returns, and never the body of a publisher
- The build tool resolves each import with NodeNext module resolution, and does not read `tsconfig.json`
- All methods return simple array/object literals — no conditional logic

### TypeScript Works Without Cache

Provider methods return instances directly. The framework traverses the provider tree by direct method calls — no
string lookup, no registry needed. The HTTP application collects HTTP route providers only from the component providers
that implement Http's `ComponentProviderContract`. TypeScript has no interface at run time, so a type guard checks for
the protocol getter:

```typescript
import type {ComponentProviderContract} from '@valkyrjaio/valkyrja/Application/Provider/Contract/ComponentProviderContract.ts'
// a value import, because the guard beside the contract exists at run time
import {ComponentProviderContract as HttpComponentProviderContract} from '@valkyrjaio/valkyrja/Http/Application/Provider/Contract/ComponentProviderContract.ts'

// framework bootstrap — direct method calls, no cache needed
for (const component of componentProviders) {
    for (const provider of component.getContainerProviders(app)) { // already an instance ✅
        providers.register(provider) // keeps each publisher until its key resolves ✅
    }
    // a component provider implements Http's contract when it declares the getter
    if (!HttpComponentProviderContract.instanceOf(component)) {
        continue // the component serves no HTTP routes
    }
    for (const provider of component.getHttpProviders(app)) { // already an instance ✅
        for (const route of provider.getRoutes()) { // direct method call ✅
            collection.add(processor.route(route))
        }
    }
}
```

A publisher is not a factory, so the container never binds a publisher as one. A publisher takes the container, and
registers its service there. `providers.register()` therefore keeps the publisher, and the container asks for
it when something first resolves the key.

Cache is a cold-start optimization, not a correctness requirement.

---

## Type Hints

TypeScript has full generic type support for all return types:

| Method                    | Return type                                      | Reasoning                                             |
| ------------------------- | ------------------------------------------------ | ----------------------------------------------------- |
| `getContainerProviders()` | `ServiceProviderContract[]`                      | Provider instances returned directly                  |
| `getEventProviders()`     | `ListenerProviderContract[]`                     | Provider instances returned directly                  |
| `getCliProviders()`       | `CliRouteProviderContract[]`                     | Provider instances returned directly                  |
| `getHttpProviders()`      | `HttpRouteProviderContract[]`                    | Provider instances returned directly                  |
| `getControllerClasses()`  | `Array<new (...args: never[]) => unknown>`       | Controller classes to scan for routing decorators     |
| `getListenerClasses()`    | `Array<new (...args: never[]) => unknown>`       | Listener classes to scan for listener decorators      |
| `getRoutes()`             | `RouteContract[]`                                | Concrete route data objects — fully typed             |
| `getListeners()`          | `ListenerContract[]`                             | Concrete listener data objects — fully typed          |
| `publishers()`            | `Record<string, (c: ContainerContract) => void>` | Maps binding key string to publisher method reference |

The argument type of a listed class is `never[]`, and not `unknown[]`. With `unknown[]`, the compiler rejects a class
whose constructor declares its own parameter types, and a controller usually has such a constructor. The type `never[]`
accepts every public constructor of a concrete class.

`getRoutes()` and `getListeners()` are fully typed as `RouteContract[]` and `ListenerContract[]` — the TypeScript
compiler validates that all returned objects implement the correct contract at compile time.

---

## ComponentProviderContract

The aggregator of a component or of a subcomponent. Returns arrays of sub-provider **instances** by category. Build
tool reads return values directly from AST via TypeScript compiler API — must be simple array literals with no
conditional logic. Each array element must be a `new X()` expression — Sindri reads `NewExpression.expression` to
extract the provider class name.

```typescript
// @valkyrjaio/valkyrja/Application/Provider/Contract/ComponentProviderContract.ts
import type {ApplicationContract} from '@valkyrjaio/valkyrja/Application/Kernel/Contract/ApplicationContract.ts'
import type {ServiceProviderContract} from '@valkyrjaio/valkyrja/Container/Provider/Contract/ServiceProviderContract.ts'
import type {ListenerProviderContract} from '@valkyrjaio/valkyrja/Event/Provider/Contract/ListenerProviderContract.ts'

/**
 * Defines what a component provider must implement.
 * All methods must return simple array literals.
 * No conditional logic permitted — build tool reads these from AST.
 */
export interface ComponentProviderContract {
    /** Get the component providers this component depends on. The framework ensures all listed components are fully registered before this component's providers are registered. */
    getComponentProviders(app: ApplicationContract): ComponentProviderContract[]

    getContainerProviders(app: ApplicationContract): ServiceProviderContract[]

    getEventProviders(app: ApplicationContract): ListenerProviderContract[]
}

// The guard exists at run time, and the interface does not.
export namespace ComponentProviderContract {
    export function instanceOf(value: unknown): value is ComponentProviderContract {
        return typeof value === 'object' && value !== null && 'getComponentProviders' in value
    }
}
```

Each protocol has its own contract in its `Application/Provider/Contract` directory, under the same name. The protocol
contract extends the shared `ComponentProviderContract`, which an import alias qualifies, and adds one getter. The Cli,
Grpc and Queue contracts have the same shape as the HTTP contract:

```typescript
// @valkyrjaio/valkyrja/Http/Application/Provider/Contract/ComponentProviderContract.ts
import type {ApplicationContract} from '@valkyrjaio/valkyrja/Application/Kernel/Contract/ApplicationContract.ts'
import {ComponentProviderContract as ParentComponentProviderContract} from '@valkyrjaio/valkyrja/Application/Provider/Contract/ComponentProviderContract.ts'
import type {HttpRouteProviderContract} from '@valkyrjaio/valkyrja/Http/Routing/Provider/Contract/HttpRouteProviderContract.ts'

export interface ComponentProviderContract extends ParentComponentProviderContract {
    getHttpProviders(app: ApplicationContract): HttpRouteProviderContract[]
}

export namespace ComponentProviderContract {
    export function instanceOf(value: unknown): value is ComponentProviderContract {
        return ParentComponentProviderContract.instanceOf(value) && 'getHttpProviders' in value
    }
}
```

**Each protocol contract must declare its own guard**, which tests for the shared contract and then for the getter of
that protocol. A test for the getter alone is too wide, because the application contract of the protocol declares a getter
of the same name. The HTTP application calls the guard to find the components that serve HTTP routes.

A component implements only the protocol contracts for which it returns routes. A component with no routes implements
`ComponentProviderContract` alone.

### UserComponentProvider Implementation

```typescript
import type {ApplicationContract} from '@valkyrjaio/valkyrja/Application/Kernel/Contract/ApplicationContract.ts'
import type {ComponentProviderContract} from '@valkyrjaio/valkyrja/Application/Provider/Contract/ComponentProviderContract.ts'
import type {ServiceProviderContract} from '@valkyrjaio/valkyrja/Container/Provider/Contract/ServiceProviderContract.ts'
import type {ListenerProviderContract} from '@valkyrjaio/valkyrja/Event/Provider/Contract/ListenerProviderContract.ts'
import type {ComponentProviderContract as HttpComponentProviderContract} from '@valkyrjaio/valkyrja/Http/Application/Provider/Contract/ComponentProviderContract.ts'
import type {HttpRouteProviderContract} from '@valkyrjaio/valkyrja/Http/Routing/Provider/Contract/HttpRouteProviderContract.ts'
import {ContainerComponentProvider} from '@valkyrjaio/valkyrja/Container/Provider/ContainerComponentProvider.ts'
import {EventComponentProvider} from '@valkyrjaio/valkyrja/Event/Provider/EventComponentProvider.ts'
import {UserServiceProvider} from './UserServiceProvider.ts'
import {UserMiddlewareServiceProvider} from './UserMiddlewareServiceProvider.ts'
import {UserListenerProvider} from './UserListenerProvider.ts'
import {UserHttpRouteProvider} from './UserHttpRouteProvider.ts'

export class UserComponentProvider implements HttpComponentProviderContract {

    getComponentProviders(app: ApplicationContract): ComponentProviderContract[] {
        return [
            new ContainerComponentProvider(),  // User depends on Container
            new EventComponentProvider(),       // User depends on Event
        ]
    }

    getContainerProviders(app: ApplicationContract): ServiceProviderContract[] {
        return [
            new UserServiceProvider(),
            new UserMiddlewareServiceProvider(),
        ]
    }

    getEventProviders(app: ApplicationContract): ListenerProviderContract[] {
        return [
            new UserListenerProvider(),
        ]
    }

    getHttpProviders(app: ApplicationContract): HttpRouteProviderContract[] {
        return [
            new UserHttpRouteProvider(),
        ]
    }
}
```

---

## ServiceProviderContract

Container bindings provider. `publishers()` returns a map of binding key string constant to publisher method reference.
The build tool reads the map from AST via the TypeScript compiler API, and resolves each key to its string. The tool
then writes each method reference into the generated file as a call on the class. A publisher needs no annotation,
because the map names the publisher. The tool never reads the body of a publisher.

```typescript
// @valkyrjaio/valkyrja/Container/Provider/Contract/ServiceProviderContract.ts
import type {ContainerContract} from '@valkyrjaio/valkyrja/Container/Manager/Contract/ContainerContract.ts'

/**
 * Defines what a container service provider must implement.
 *
 * publishers() returns a map of binding key to publisher method reference.
 * The map must be a simple object literal — no conditional logic permitted.
 * Each value must be a static method reference on the same class.
 *
 * The build tool reads the publishers map from AST via the TypeScript
 * compiler API, and writes each method reference into the generated file
 * as a call on the class. The generated file has no provider instance.
 *
 * No annotation is needed on publisher methods, because the map names them.
 * The build tool never reads the body of a publisher.
 *
 * Note: TypeScript has no ::class equivalent — string constants are used
 * for all binding keys. See ContainerServiceId files per component.
 *
 * @example
 * publishers(): Record<string, (c: ContainerContract) => void> {
 *     return {
 *         [AppServiceId.UserRepositoryContract]: UserServiceProvider.publishUserRepository,
 *     }
 * }
 *
 * static publishUserRepository(this: void, c: ContainerContract): void {
 *     c.setSingleton(
 *         AppServiceId.UserRepositoryContract,
 *         new UserRepository(c.getSingleton(AppServiceId.DatabaseContract))
 *     )
 * }
 */
export interface ServiceProviderContract {
    /**
     * Return a map of string binding key to publisher static method reference.
     * Must return a simple object literal — no conditional logic permitted.
     * Each value must be a static method reference on the same class.
     */
    publishers(): Record<string, (c: ContainerContract) => void>
}
```

### UserServiceProvider Implementation

```typescript
import type {ContainerContract} from '@valkyrjaio/valkyrja/Container/Manager/Contract/ContainerContract.ts'
import type {ServiceProviderContract} from '@valkyrjaio/valkyrja/Container/Provider/Contract/ServiceProviderContract.ts'
import {UserRepository} from '../Repository/UserRepository.ts'
import {AppServiceId} from '../Constant/AppServiceId.ts'
import type {DatabaseContract} from '../Service/Contract/DatabaseContract.ts'

export class UserServiceProvider implements ServiceProviderContract {

    /**
     * The build tool reads this map from AST via the TypeScript compiler API,
     * then writes each method reference into the generated file.
     */
    publishers(): Record<string, (c: ContainerContract) => void> {
        return {
            [AppServiceId.UserRepositoryContract]: UserServiceProvider.publishUserRepository,
        }
    }

    static publishUserRepository(this: void, c: ContainerContract): void {
        c.setSingleton(
            AppServiceId.UserRepositoryContract,
            new UserRepository(c.getSingleton<DatabaseContract>(AppServiceId.DatabaseContract))
        )
    }
}
```

---

## HttpRouteProviderContract

HTTP route provider. It declares explicit routes, and the controller classes whose routing decorators are scanned.
Routes are complete data structures — they cannot be expressed as a publisher-style map without losing the metadata the
router requires.

```typescript
// @valkyrjaio/valkyrja/Http/Routing/Provider/Contract/HttpRouteProviderContract.ts
import type {RouteContract} from '@valkyrjaio/valkyrja/Http/Routing/Data/Contract/RouteContract.ts'

/**
 * Defines what an HTTP route provider must implement.
 */
export interface HttpRouteProviderContract {
    /**
     * Get the controller classes to scan for routing decorators.
     * Must return a simple array literal — no conditional logic permitted.
     */
    getControllerClasses(): Array<new (...args: never[]) => unknown>

    /**
     * Get a list of explicit HTTP route definitions.
     * Fully typed as RouteContract[] — compiler validates all returned objects.
     * Routes are complete data structures — they carry HTTP method, path pattern,
     * dynamic segment constraints, middleware chain, and handler together.
     * They cannot be expressed as a publisher-style map without losing
     * the metadata the router needs to build its dispatcher index.
     * Must return a simple array literal — no conditional logic permitted.
     */
    getRoutes(): RouteContract[]
}
```

### UserHttpRouteProvider Implementation

```typescript
import {RequestMethod} from '@valkyrjaio/valkyrja/Http/Message/Enum/RequestMethod.ts'
import {Route} from '@valkyrjaio/valkyrja/Http/Routing/Data/Route.ts'
import type {ContainerContract} from '@valkyrjaio/valkyrja/Container/Manager/Contract/ContainerContract.ts'
import type {ResponseContract} from '@valkyrjaio/valkyrja/Http/Message/Response/Contract/ResponseContract.ts'
import type {RouteContract} from '@valkyrjaio/valkyrja/Http/Routing/Data/Contract/RouteContract.ts'
import type {HttpRouteProviderContract} from '@valkyrjaio/valkyrja/Http/Routing/Provider/Contract/HttpRouteProviderContract.ts'
import {AppHttpServiceId} from '../Constant/AppHttpServiceId.ts'
import type {UserController} from '../Controller/UserController.ts'
import type {OrderController} from '../Controller/OrderController.ts'

export class UserHttpRouteProvider implements HttpRouteProviderContract {

    getControllerClasses(): Array<new (...args: never[]) => unknown> {
        return []
    }

    /**
     * Each handler is a static method reference on this same class.
     * Sindri copies each route expression into the generated file.
     */
    getRoutes(): RouteContract[] {
        return [
            new Route('/users', 'users.index', UserHttpRouteProvider.indexUsersHandler, [RequestMethod.GET]),
            new Route('/users', 'users.store', UserHttpRouteProvider.storeUserHandler, [RequestMethod.POST]),
            new Route('/orders', 'orders.index', UserHttpRouteProvider.indexOrdersHandler, [RequestMethod.GET]),
        ]
    }

    /** Handler methods live on the provider class, so the generated file imports one class for them. */
    static indexUsersHandler(this: void, c: ContainerContract, route: RouteContract): ResponseContract {
        return c.getSingleton<UserController>(AppHttpServiceId.UserController).index(route)
    }

    static storeUserHandler(this: void, c: ContainerContract, route: RouteContract): ResponseContract {
        return c.getSingleton<UserController>(AppHttpServiceId.UserController).store(route)
    }

    static indexOrdersHandler(this: void, c: ContainerContract, route: RouteContract): ResponseContract {
        return c.getSingleton<OrderController>(AppHttpServiceId.OrderController).index(route)
    }
}
```

---

## CliRouteProviderContract

```typescript
// @valkyrjaio/valkyrja/Cli/Routing/Provider/Contract/CliRouteProviderContract.ts
import type {RouteContract} from '@valkyrjaio/valkyrja/Cli/Routing/Data/Contract/RouteContract.ts'

/**
 * Defines what a CLI route provider must implement.
 */
export interface CliRouteProviderContract {
    /**
     * Get the command controller classes to scan for routing decorators.
     * Must return a simple array literal — no conditional logic permitted.
     */
    getControllerClasses(): Array<new (...args: never[]) => unknown>

    /**
     * Get a list of explicit CLI route definitions.
     * Must return a simple array literal — no conditional logic permitted.
     */
    getRoutes(): RouteContract[]
}
```

---

## ListenerProviderContract

```typescript
// @valkyrjaio/valkyrja/Event/Provider/Contract/ListenerProviderContract.ts
import type {ListenerContract} from '@valkyrjaio/valkyrja/Event/Data/Contract/ListenerContract.ts'

/**
 * Defines what an event listener provider must implement.
 */
export interface ListenerProviderContract {
    /**
     * Get the listener classes to scan for listener decorators.
     * Must return a simple array literal — no conditional logic permitted.
     */
    getListenerClasses(): Array<new (...args: never[]) => unknown>

    /**
     * Get a list of explicit listener definitions.
     * Fully typed as ListenerContract[] — compiler validates all returned objects.
     * A listener carries its event id, its name, and its handler together.
     * Cannot be expressed as a key/body map without losing
     * the metadata the event dispatcher requires.
     * Must return a simple array literal — no conditional logic permitted.
     */
    getListeners(): ListenerContract[]
}
```

---

## Build Tool Contract

Any method the build tool reads must return a single flat literal with no logic:

```typescript
// ✅ simple array of instances
return [new UserServiceProvider(), new OrderServiceProvider()]

// ✅ simple object literal with a static method reference
return {[AppServiceId.UserRepositoryContract]: UserServiceProvider.publishUserRepository}

// ✅ simple array of route objects
return [
    new Route('/users', 'users.index', UserHttpRouteProvider.indexUsersHandler, [RequestMethod.GET]),
    new Route('/users', 'users.store', UserHttpRouteProvider.storeUserHandler, [RequestMethod.POST]),
]

// ❌ conditional logic
if (condition) {
    return [...]
}

// ❌ variable accumulation
const routes: RouteContract[] = []
routes.push(...)
return routes

// ❌ method calls other than constructors — a static factory is not readable either
return [...this.getBaseRoutes(), ...this.getExtraRoutes()]

// ❌ a bound method, because the generated file has no instance to bind
return [new Route('/users', 'users.index', this.indexUsers.bind(this))]
```

Sindri must stop at an entry that breaks this rule, and name the entry.

A route in the list names only what the generated file can import. The generated file is another module, so that file
cannot reach a constant that the provider file declares and does not export.

---

## Handler Method Pointer Convention

A handler is a **static method on the route provider or the listener provider**. An explicit route names the handler
directly. A controller action names the handler with `@Handler([() => UserHttpRouteProvider, 'indexUsersHandler'])`.
This is the same pattern used by `publishers()` in service providers.

**Why static:** The generated file holds a reference to the handler, and not the body of the handler. The generated file
calls the method on the class, and has no provider instance.

**Why on the provider:** The generated file needs one import for the handlers, the provider class. The controller keeps
methods that take only what they need, and no controller method takes the container. The alternatives are in
[`DECORATORS.md`](DECORATORS.md#3-options-considered).

```
✅ Static method reference on the provider class
✅ The provider class and the method name in @Handler, on a controller action

❌ Inline closures or lambdas in route/listener definitions
❌ A method bound to an instance
❌ Handler methods on the controller
```

---

## Design Note — Why Routes Cannot Use a Publisher-Style Map

An early consideration was expressing routes the same way as container bindings — a map of route identifier to handler
function, with the build tool reading function bodies directly. This was rejected because routes are multi-dimensional
data structures, not simple key→publisher pairs.

A route carries these fields in addition to the handler:

- the path pattern and the name
- the request methods
- the parameters, with their constraints and their defaults
- the regex
- the middleware of each stage
- the request struct and the response struct

One `new Route(...)` or `new DynamicRoute(...)` expression holds all of these fields together. Decomposing this into a
key/function-body map would lose all metadata the router needs to build its dispatcher index and compile route regexes.

The same reasoning applies to listeners. A listener carries the event id and the name alongside the handler. These
cannot be expressed as a flat key/body map without losing the data the event dispatcher requires.

Container bindings by contrast are simple key→publisher pairs. This is why `publishers()` works as a map but `getRoutes()`
must return complete route objects.
