# TypeScript / Node.js Port — Implementation Notes

> Reference docs, in `convention/`: `THROWABLES.md`, `CONTAINER_BINDINGS.md`,
> `HANDLERS.md`, `DATA_CACHE.md`, `projects/sindri`, `CONTRACTS.md`
> Port order: the dependency tiers in `convention/PORT_PARITY.md`

## Documents

| Document                                         | Holds                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------- |
| [`CONVENTIONS.md`](CONVENTIONS.md)               | the layout, the method names, the overridable steps and the segments |
| [`TESTING.md`](TESTING.md)                       | the test tree, the names, the doubles and the coverage               |
| [`CI_TOOLS.md`](CI_TOOLS.md)                     | the tools, the reason for each one, the settings and the gate        |
| [`RELEASING.md`](RELEASING.md)                   | how to publish a package by hand, and when                           |
| [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) | the provider contracts, with full examples                           |
| [`DECORATORS.md`](DECORATORS.md)                 | the decorator rules, and the options that the port rejected          |
| [`AGENTS.md`](AGENTS.md)                         | the summary that a coding agent reads                                |

---

## Key Language Decisions

- **Module namespace:** `@valkyrjaio/valkyrja/`. An import names one file, with
  the `.ts` extension
- **`interface`** declares each contract, and the compiler checks the class that
  implements the contract
- **`abstract class`** holds the shared behavior, and the compiler rejects a
  direct instantiation
- **Decorators plus explicit registration** — both supported, with explicit
  registration the portable form
- **No `::class` equivalent** — string constants for all binding keys
- **Constructed providers** in every provider list (`ComponentProviderContract[]`),
  walked directly at runtime
- **The handler on the route contract** (`getHandler()` / `withHandler()`)
  for typed closures
- **TypeScript compiler API**, through `ts-morph`, for the build tool. The tool reads
  the source, because `Function.prototype.toString()` is unreliable after a build step
- **The container is designed to run in Node.js and in a browser.** The port is a backend
  framework, and a frontend can use the container without requiring the rest
- **Node.js worker model:** the worker entry boots once, and the routes stay in
  memory. The default HTTP entry boots for each request
- **Result pattern** available as additive opt-in (`tryMake<T>` style) — not
  required
- Types erased at runtime — no `instanceof` checks on type-erased generics

---

## 1. Throwables

**Reference:** `THROWABLES.md`

### Hierarchy

```typescript
// The root contract
export interface ThrowableContract extends Error {
    getTraceCode(): string
}

// The guard exists at run time, and the interface does not
export namespace ThrowableContract {
    export function instanceOf(value: unknown): value is ThrowableContract {
        return value instanceof Error && 'getTraceCode' in value
    }
}

// The bases
export abstract class ValkyrjaRuntimeException extends Error implements ThrowableContract {
    getTraceCode(): string {
        return ThrowableFactory.getTraceCode(this)
    }
}

export abstract class ValkyrjaInvalidArgumentException extends Error implements ThrowableContract {
    // …
}

// The contract of a component, which is always present
export interface ContainerThrowable extends ThrowableContract {}

// The categoricals of a component, which are always present
export abstract class ContainerRuntimeException extends ValkyrjaRuntimeException implements ContainerThrowable {}

export abstract class ContainerInvalidArgumentException
    extends ValkyrjaInvalidArgumentException
    implements ContainerThrowable {}

// A concrete exception
export class ContainerInvalidReferenceException extends ContainerInvalidArgumentException {
    constructor(id: string, options?: ErrorOptions) {
        super(`Service with \`${id}\` not found`, options)
        this.name = 'ContainerInvalidReferenceException'
    }
}
```

Each base extends `Error`. TypeScript has no distinct `RuntimeError` or
`InvalidArgumentError` built-ins.

### Test for the root

Every throwable carries the root contract, so one test finds all of them. The
compiler removes each interface, so a `catch` block cannot name the contract.
`instanceof` cannot test for the contract either. **The contract must have one type
guard, `ThrowableContract.instanceOf`.** The guard checks that the value is an
`Error` with `getTraceCode`, which the root declares. A caller throws every other value again:

```typescript
try {
    container.getSingleton(AppServiceId.UserRepositoryContract)
} catch (error) {
    if (!ThrowableContract.instanceOf(error)) {
        throw error
    }

    // error is a ThrowableContract here
}
```

The contract of a component adds no member, so no guard can tell one component from
another. To find the failures of one component, test for its categoricals with
`instanceof`. The categoricals are classes, so they exist at run time.

### Rules

- `abstract class` prevents instantiation at compile time
- Every component ships each categorical even if unused
- Naming: `ComponentName*`, shared subcomponents `ParentComponentSubComponent*`
- The suffix is `*Exception`, as in `HttpException` of NestJS. The built-in errors use
  `*Error`. Valkyrja uses `*Exception`, so that the names match the other ports
- A concrete exception sets `this.name` in its constructor. The native `Error`
  does not read the name of the class, so the exception otherwise reports `Error`
- No typed throws on function signatures — TypeScript cannot express this

### Result pattern (additive opt-in)

```typescript
type Result<T, E extends Error> =
    | { success: true; value: T }
    | { success: false; error: E }

// available alongside standard throw/catch
function tryMake<T extends object>(
    container: ContainerContract,
    id: string,
): Result<T, ContainerInvalidReferenceException> {
    try {
        return { success: true, value: container.getSingleton<T>(id) }
    } catch (error) {
        if (error instanceof ContainerInvalidReferenceException) {
            return { success: false, error }
        }

        throw error
    }
}
```

---

## 2. Container Bindings

**Reference:** `CONTAINER_BINDINGS.md`

### String constants — required, no ::class equivalent

```typescript
// Container/Constant/ContainerServiceId.ts
export class ContainerServiceId {
    static readonly Contract = 'Valkyrja.Container.Manager.ContainerContract' as const
    static readonly Data = 'Valkyrja.Container.Data.ContainerData' as const
}
```

Each component owns one `<Component>ServiceId` class. The class holds only the keys
of that component, so the key of the router is in `HttpRoutingServiceId`. An
application has its own class, such as `AppServiceId`, for its own keys.

### Closure-based bindings

```typescript
// a new instance for each call
container.bind(
    AppServiceId.UserRepositoryContract,
    (c: ContainerContract) => new UserRepository(c.getSingleton(AppServiceId.DatabaseContract))
)

// one instance
container.bindSingleton(
    AppServiceId.UserRepositoryContract,
    (c: ContainerContract) => new UserRepository(c.getSingleton(AppServiceId.DatabaseContract))
)
```

An inline function is valid here, because nothing reads a direct binding
statically. A binding that must reach the cache goes in a service provider, which
names a static method instead.

---

## 3. Provider Contracts

**Reference:** `PROVIDER_CONTRACTS.md`, and `DATA_CACHE.md` in `convention/`

### ComponentProviderContract

```typescript
export interface ComponentProviderContract {
    // A list of constructed providers, the same shape every port holds
    // The framework walks them directly — no string lookup needed
    getComponentProviders(app: ApplicationContract): ComponentProviderContract[]

    getContainerProviders(app: ApplicationContract): ServiceProviderContract[]

    getEventProviders(app: ApplicationContract): ListenerProviderContract[]
}

// @valkyrjaio/valkyrja/Http/Application/Provider/Contract/ComponentProviderContract.ts,
// where an import alias names the shared contract ParentComponentProviderContract
export interface ComponentProviderContract extends ParentComponentProviderContract {
    getHttpProviders(app: ApplicationContract): HttpRouteProviderContract[]
}
```

The `ComponentProviderContract` in the `Application/Provider/Contract` directory of
Cli, Grpc and Queue has the same shape, and each adds the getter for its
protocol. A component implements only the protocol contracts for which
it returns routes.

### The protocol application

The application contract of a protocol is an interface that extends the shared
`ApplicationContract`. The class extends the shared abstract class, which holds the
shared logic.

The application finds the components of its protocol with the guard of the protocol
contract, because TypeScript removes each interface when it compiles. A
provider implements a protocol contract by declaring the getter. An import alias
tells two classes of the same name apart.

### ServiceProviderContract

```typescript
export interface ServiceProviderContract {
    publishers(): Record<string, (c: ContainerContract) => void>
}
```

A publisher carries no decorator, because the `publishers()` map names each
publisher. The build tool reads that map from the AST, and resolves each key to its
string. The tool then writes each method reference into the generated file as a call
on the class. The tool never reads the body of a publisher:

```typescript
publishers(): Record<string, (c: ContainerContract) => void> {
    return {
        [AppServiceId.UserRepositoryContract]: UserServiceProvider.publishUserRepository,
    }
}

static publishUserRepository(this: void, c: ContainerContract): void {
    c.setSingleton(
        AppServiceId.UserRepositoryContract,
        new UserRepository(c.getSingleton(AppServiceId.DatabaseContract))
    )
}
```

**A publisher is static.** The generated file calls the publisher on the class, and
has no provider instance. The `this: void` parameter makes the compiler reject a
publisher that reads a member from `this`.

### HttpRouteProviderContract / CliRouteProviderContract

```typescript
export interface HttpRouteProviderContract {
    getControllerClasses(): Array<new (...args: never[]) => unknown>
    getRoutes(): RouteContract[]
}
```

### ListenerProviderContract

```typescript
export interface ListenerProviderContract {
    getListenerClasses(): Array<new (...args: never[]) => unknown>
    getListeners(): ListenerContract[]
}
```

**The argument type of a listed class is `never[]`, and not `unknown[]`.** With
`unknown[]`, the compiler rejects a class whose constructor declares its own
parameter types. A controller usually has such a constructor. The type `never[]`
accepts every public constructor of a concrete class. The framework and `sindri` only read the class,
and never construct it from this list.

All provider methods must return simple array/object literals — no conditional
logic.

---

## 4. Constructed Providers — Works Without Cache

A provider list holds constructed providers, not strings, so the framework walks
them and calls their methods directly at runtime:

```typescript
// framework bootstrap — walk the tree, no cache, no string lookup
// the guard beside the contract (PROVIDER_CONTRACTS.md) passes over a component with no HTTP routes
if (HttpComponentProviderContract.instanceOf(component)) {
    for (const provider of component.getHttpProviders(app)) {
        for (const route of provider.getRoutes()) {
            collection.add(processor.route(route))
        }
    }
}
```

`sindri` reads the same construction expressions through the compiler API, so the
cached and uncached paths register from one declaration.

This means TypeScript works without cache exactly as the other ports do.

---

## 5. Handler Signatures

**Reference:** `HANDLERS.md`

### The handler signatures — compiler enforced

A route handler takes the container and the **route**. Only a listener takes a
map, because a listener has no route. See
[`HANDLERS.md`](../../convention/HANDLERS.md).

```typescript
// HTTP route
(container: ContainerContract, route: RouteContract) => ResponseContract

// CLI route
(container: ContainerContract, route: RouteContract) => OutputContract

// Event listener
(container: ContainerContract, args: Record<string, unknown>) => unknown
```

### The handler lives on the route contract

There is no handler contract per concern. The route contract declares
`getHandler()` and `withHandler()`, and `withHandler` returns a copy rather than
modifying the route, per
[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md).

### Usage

A handler is a static method on the route provider, and the route names the handler:

```typescript
// HTTP
new Route('/users', 'users.index', UserHttpRouteProvider.indexUsersHandler, [RequestMethod.GET])

static indexUsersHandler(this: void, container: ContainerContract, route: RouteContract): ResponseContract {
    return container.getSingleton<UserController>(AppHttpServiceId.UserController).index(route)
}
```

An inline function is valid only on a route or a listener that the code builds at
run time. `sindri` must stop at an inline handler in a provider list, because the
generated file holds references to handlers only. The help text of a command follows the
same rule, so a provider list holds a static method reference for the help text.

These inline handlers are valid, because the code sets them at run time:

```typescript
// HTTP — the route is the second parameter, and withHandler returns a copy
route = route.withHandler((container, route) =>
    container.getSingleton<UserController>(AppHttpServiceId.UserController).show(route)
)

// CLI
command = command.withHandler((container, route) =>
    container.getSingleton<SendEmailCommand>(AppCliServiceId.SendEmailCommand).run(route)
)

// Listener — a listener has no route, so it takes a map
listener = listener.withHandler((container, args) =>
    container.getSingleton<UserCreatedListener>(AppServiceId.UserCreatedListener).handle(args['user_id'] as string)
)
```

**A handler reads the route from its argument.** The router also sets the route on
the container before the handler runs. Later code that does not receive the route as
an argument takes the route from the container. The key is the `RouteContract`
constant of the protocol, such as `HttpRoutingServiceId.RouteContract`.

Warning: a stage can run without a matched route, such as `ThrowableCaught` after
an early failure. The container then holds no route, and the container throws.
Call `has()` with the key first:

```typescript
if (container.has(HttpRoutingServiceId.RouteContract)) {
    const route = container.getSingleton<RouteContract>(HttpRoutingServiceId.RouteContract)
}
```

A handler takes `ServerRequestContract` from the container only, because the request
is never a handler parameter.

---

## 6. Decorators and Explicit Registration

The port supports both, for routes and for listeners:

- A route provider declares routes explicitly through `getRoutes()`. It declares the
  controller classes to scan through `getControllerClasses()`.
- A listener provider declares listeners explicitly through `getListeners()`. It
  declares the listener classes to scan through `getListenerClasses()`.

`sindri` reads the decorators of those classes statically. The runtime collector
reads the decorators only when the application boots without the cache. That is the
case in debug mode, and when the application binds no generated data.

**A decorator that builds a route or a listener takes one options object.** Each key is
the name of a field of that route or listener. An absent optional key leaves the field to
its convenience decorator, or to the default of the route. For example, a route with no
request method answers HEAD and GET. A decorator that declares one field takes that value
alone:

```ts
@Route({ path: '/version', name: 'version', requestMethods: [RequestMethod.GET] })
@Handler([() => HttpRouteProvider, 'versionHandler'])
```

Explicit registration remains the portable form, because a port whose language
has no decorator supports only that one. See
[`DECORATORS.md`](DECORATORS.md) for the decorator rules, including why a
decorator argument never names a class directly.

---

## 7. Build Tool — `@valkyrjaio/sindri`

**Reference:** `projects/sindri`

- Separate npm package: `@valkyrjaio/sindri`
- Dev dependency only — never in production. The framework has no
  dependency on a parser or a code generator
- Reads source with `ts-morph`, which wraps the TypeScript compiler API. The tool
  parses one file at a time, as syntax only, with no type checker
- Resolves an import to its file with `ts.resolveModuleName` and NodeNext
  resolution, which honors the `exports` map of a package. The tool does not read
  the `tsconfig.json` of the application, so a `paths` alias does not resolve
- Needs the `.ts` source of each package that registers a provider, because a
  `.d.ts` file has no method body to read. So the framework ships `.ts` source and
  no compiled `.js`. Consumers compile the framework together with their own app,
  with a loader such as `tsx` or with their bundler. Compiled `.js` beside the source
  would make two module graphs, so the runtime could load a different copy of a
  class than the one that the generated cache names
- Ships as an esbuild bundle, `dist/bin/sindri.cjs`

### Build tool flow

```
AppConfig → component providers
        ↓
ts-morph → the syntax tree of each provider file
        ↓
read publishers() / getRoutes() / getListeners(), and the decorators of each listed class
        ↓
resolve each import to its file, and each key to its string
        ↓
ProcessorContract for regex compilation
        ↓
generate AppContainerData.ts, AppEventData.ts, AppHttpRoutingData.ts, AppCliRoutingData.ts
        ↓
the loader or the bundler of the application reads the generated files as source
```

---

## 8. Deployment

### Worker (Node.js)

- Single bootstrap — routes in memory permanently
- Cache optional but supported
- Primary deployment model

### CGI / Lambda

- Cache required for production cold start optimization
- `sindri` generates the cache data files before the application starts, or before
  a bundler runs
- A bundler needs one pass, because `sindri` reads source and never the output

---

## 9. Contracts

### A contract is an `interface`

A class satisfies a contract when it has each member of the contract. The compiler does that check, and `implements` is
optional. **Write `implements` on each class that satisfies a contract.** Without it, a missing method is an error at the
code that uses the class. With it, the error is on the class.

```typescript
interface ChannelContract {
    send(message: string): number

    close(): void
}

class MailChannel implements ChannelContract {
    send(message: string): number {
        return 1
    }

    close(): void {}
}
```

A class can implement many contracts, a contract can extend a contract, and a contract can declare a `readonly` property:

```typescript
interface QueuedChannelContract extends ChannelContract {
    readonly queue: string

    flush(): void
}
```

### An abstract class shares an implementation

A base implements the contract and holds the code that its subclasses share. The base declares each method that it leaves
out as `abstract`, because TypeScript requires it. The name of the base has no prefix, because its directory has the
`Abstract` segment.

```typescript
// App/Channel/Abstract/Channel.ts
abstract class Channel implements ChannelContract {
    sendAll(messages: string[]): number {
        return messages.reduce((total, message) => total + this.send(message), 0)
    }

    abstract send(message: string): number

    abstract close(): void
}
```

### A contract does not exist at run time

The compiler removes each interface. So `instanceof` works with a class and not with a contract, and a contract cannot be a
container key. A container key is a string for this reason.

```typescript
channel instanceof MailChannel // true — a class exists at run time
channel instanceof ChannelContract // compile error — a contract is not a class
```

**Write one type guard beside the contract to test for it.** The guard tests for a member that only this contract has:

```typescript
namespace ChannelContract {
    export function instanceOf(value: unknown): value is ChannelContract {
        return typeof value === 'object' && value !== null && 'send' in value
    }
}
```

**Reuse the guard, and do not repeat an `in` check at each call site.** One guard keeps the member in one place, so a change of
the contract updates one guard.

Warning: the compiler accepts `in` with a member that neither contract has. A request has no `getPath`, so a check for
`getPath` puts every request on the other branch. Check a member that exactly one of the two contracts declares:

```ts
// Wrong: neither a request nor a response has getPath.
if (!('getPath' in value)) return value as ResponseContract;

// Right: the guard beside the contract checks what only a response has.
if (ResponseContract.instanceOf(value)) return value;
```

---

## 10. Route Regexes

**The regex of a dynamic route must be a native anchored pattern.** `Regex.START` and `Regex.END` are `^` and `$`, with no PCRE
delimiters. The `Matcher` compiles the stored regex with `new RegExp(regex)`. A `RegExp` from a string takes no delimiters, and
it reads a slash at the start or the end as a literal character. So a regex with delimiters never matches.

**One test guard is enough.** `sindri` computes the regex inside `AstHttpDataFileGenerator`, with the `Processor` of the
framework. So the golden snapshot of the generator is on the production path, and it pins the exact output of the framework.
Do not add a second guard from end to end to match a port that computes the regex in a layer above its generator. Such a port
needs the second guard, because its snapshot never sees the computation.
