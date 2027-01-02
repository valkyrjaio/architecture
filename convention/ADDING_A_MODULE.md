# Adding a Protocol Module

This document describes, independent of any specific protocol, how to add a new **entry/protocol
module** to Valkyrja. Follow it, and a new module uses the container, middleware, dispatch,
error-handling, and observability machinery without reinventing any of it.

If you are building a concrete module, read this alongside the design doc for that module (e.g.
[`GRPC.md`](../component/grpc/GRPC.md)) and the component document for the closest existing one.

## What a "module" is

A module is a **protocol surface**: a way work enters the application (an HTTP request, a CLI
invocation, a gRPC call, a queued job) and a response leaves it. Every module shares the same spine:

```
Server/Worker → Handler (kernel) → Router → middleware → user handler → response propagation
```

Two hard rules define the boundary:

1. **Worker-agnostic core.** The module's core never depends on a specific server/worker/driver.
   Adapters bridge external workers to the core's contracts. The core is pure framework code.
2. **Framework features are inherited, not reimplemented.** The container, middleware composition,
   event dispatch, exception handling, and observability all work the same as in every other module.
   Adapters translate; they do not re-implement these concerns.

Responses propagate **Go-style**: a response value flows back up the pipeline, each layer inspecting
what it received. Exceptions are the fallback — `ThrowableCaught` middleware converts them back into
the response flow.

## The standard anatomy

Mirror the package/namespace layout of the existing modules. Names below are generic; substitute the
protocol's vocabulary (HTTP "Request/Response", CLI "Input/Output", gRPC "ServiceCall/ServiceResponse",
Queue "Message/Result").

### 1. Message / value types — the model

The immutable inbound and outbound value types plus their supporting values and enums:

- **Inbound** (`Request`/`Input`/`ServiceCall`/`Message`): what the adapter hands in. Carries the map
  key used for routing, the payload/messages, metadata, and any per-invocation context (deadline,
  cancellation, peer, attempt count, …). It never holds the matched `Route`: a handler takes the
  route as an argument, and later code takes it from the container.
- **Outbound** (`Response`/`Output`/`ServiceResponse`/`Result`): what goes back. Carries a status/
  outcome, metadata, and the payload/messages.
- **Supporting values**: status/outcome types, a metadata multi-map, timeouts/deadlines, cancellation,
  connection/peer info — whatever the protocol needs.

All value types are **immutable** with `with*` copy methods and static factories, matching the sibling
modules exactly.

### 2. Routing

- **`Route`** — the immutable value stored in the map: the key, the handler reference, per-stage
  middleware lists, and any protocol metadata (streaming flags, request/response types, retry policy,
  …). Analogous to HTTP `Route` / CLI `Command`.
- **`RouteCollection`** — the map. HTTP pattern-matches; CLI, gRPC, and Queue use a **direct map
  lookup** by key. Keep it a plain `Map<key, Route>` unless the protocol genuinely needs matching.
- **`Router`** — resolves the inbound to a `Route` and dispatches: register the route's per-stage
  middleware onto the shared stage handlers, run the pre-handler middleware, invoke the user handler,
  run the post-handler middleware. A missing entry routes to the "not matched" stage with a protocol
  default (HTTP 404, gRPC `UNIMPLEMENTED`, …). Keep the name `Router` even for map lookup — the role
  (resolve + dispatch) is identical; only the resolution strategy differs.
- **Route stages** — the contracts, the handlers and the result records of `RouteMatched`,
  `RouteNotMatched` and `RouteDispatched`, in `Routing/Middleware/`. The service provider of
  `Routing` binds their handlers. They take the shape that the next section gives. In `Middleware/`
  they would make `Routing` and `Middleware` depend on each other, because a route lists its
  middleware and `RouteMatched` and `RouteDispatched` receive the route.

### 3. Middleware pipeline

- **Stage contracts** — one interface per pipeline stage. The common shape is: an always-run
  pre-router stage, matched/not-matched/dispatched stages around the handler, a throwable-caught
  stage, an always-run stage 6, and an always-run stage 7 ([`LIFECYCLE.md`](LIFECYCLE.md) names both per protocol). Each stage method takes
  the inbound (and response, where one exists) plus the stage handler as `next`.
- **Handler contracts + result records** — the per-stage handler interface, and small result records
  for stages that can either continue _or_ short-circuit with a response.
- **Abstract `Handler` base** — holds the ordered middleware, resolves each from the container,
  advances the chain, and (where the protocol has a cooperative cancellation model) centralizes the
  cancellation check so every request-processing stage inherits it. A middleware that returns without
  calling `next` structurally short-circuits.
- **Concrete stage handlers** — one per stage, extending the base.

`Middleware/` holds the base, and the contracts, the handlers and the result records of every stage
that is not a route stage.

Middleware is passive: resolved from the container, called via `handle(inbound, [response], next)`,
free to return a response directly (short-circuit) or delegate to `next`.

### 4. Server / kernel handler

- **Kernel `Handler`** (`RequestHandler`/`InputHandler`/`ServiceHandler`/…) — the entry point the
  adapter calls. Orchestrates the stages, runs the top-level try/catch that maps a throwable to a
  response (then through `ThrowableCaught`), and performs any entry-point checks. Declare the steps that
  [`LIFECYCLE.md`](LIFECYCLE.md#the-server-handler) lists.
- **Delivery contract** — what the kernel calls between stage 6 and stage 7 to put the outcome on the
  wire. The kernel takes it in its constructor, and each adapter binds its own
  ([`LIFECYCLE.md`](LIFECYCLE.md#the-delivery-contract)).
- **Adapter contract** — a tiny `start(dispatch)/stop()` (or equivalent) interface. Portable even though
  every implementation is per-worker.

### 5. Throwable hierarchy

A `Throwable` contract for the module, a `RuntimeException` base, and specific exceptions — mirroring
the sibling modules' `*/throwable/` trees.

### 6. Registration → the map

Each port populates `Map<key, Route>` from its route providers:

- A **route-provider contract** (`getRoutes()`) that components supply, so the collection is
  built at boot from the aggregated providers.
- In a port that reads attributes, a route attribute and a repeatable middleware attribute.
  The middleware attribute goes to its stage by the contract type it implements. The
  route-provider contract then declares `getControllerClasses()` too, and a **collector**
  turns each attribute into a `Route`. [`ATTRIBUTES.md`](ATTRIBUTES.md) says what each
  attribute is named.

## Application wiring

### Config

Add a `Config` value + contract carrying the module's port/options and its per-stage middleware lists.
The module's service provider publishes the contract as a container singleton
([`COMPONENT_CONFIG.md`](COMPONENT_CONFIG.md)). The provider binds the application config when that
config implements the contract. When the application config does not implement the contract, the
provider binds the module's default implementation, or throws when the settings have no usable default
and so the contract has no default implementation.

### Providers

Two provider kinds, following the existing pairs:

- **Service providers** publish the module's services into the container via a `publishers()` map
  (kernel handler, `Router`, `RouteCollection`, the stage handlers, and the collector in a port that
  reads attributes). Publish the stage
  handlers as **singletons** so the `Router` and the kernel handler resolve the _same_ instances —
  otherwise per-route middleware in stages 6 and 7 silently never fires.
- **Component providers** group the service providers and declare the module's route providers.

### Provider aggregation

Route providers are aggregated by the module's own application. A new module adds an `Application`
subcomponent to its own component, in the shape that every protocol takes
([`APPLICATION.md`](../component/application/APPLICATION.md#the-protocol-application)):

- `Application/Kernel/Contract/ApplicationContract`, which extends the shared `ApplicationContract` and
  adds `get<Module>Providers`;
- `Application/Provider/Contract/ComponentProviderContract`, which extends the shared
  `ComponentProviderContract` and adds the same operation;
- `Application/Kernel/<Framework>`, which extends the shared application and collects the operation from
  the component providers that implement the module's contract;
- `Application/Kernel/ChildApplication`, where the module runs in worker mode;
- `Application/Provider/<Module>ApplicationComponentProvider`, which names `ApplicationComponentProvider`
  first and then the module's own components;
- `Application/Data/Contract/<Module>ConfigContract` and its default `Application/Data/<Module>Config`.

No existing contract and no existing component provider changes, and the Application component does
not change. A component implements the module's contract only when it declares the module's routes.

### Application entry

Provide the entry points in the module's `Application/Entry/`, mirroring HTTP's `App`,
`Abstract/App` and `Abstract/WorkerApp`:

- A **protocol base**, `Entry/Abstract/App`, which extends the shared `Application/Entry/Abstract/App`.
  It supplies the three boot steps that belong to the protocol: it constructs the module's own
  application, and it binds that application and the config under the module's contracts. The rest of
  the boot stays in the shared class. The single-shot entry and the worker base both extend it.
- A **single-shot** entry, `Entry/App`, for embedding/tests (bootstrap + handle one unit of work). Where the default
  HTTP entry of the port is a worker, the single-shot one has a name of its own
  ([Entry points](../component/application/APPLICATION.md#entry-points)).
- A **worker base**, `Entry/Abstract/WorkerApp`, for persistent runtimes: `bootstrap(config)` once, then
  `dispatch(app, data, inbound, …)` per unit of work, creating an isolated child container each time so
  state never bleeds between units. `dispatch` (`handle` in Http and Queue) binds the adapter's
  delivery object in the child container, then calls the kernel's `run`.
- If (and only if) the protocol can run on a zero-dependency in-core server, add one (HTTP's
  `Exchange*`). Most protocols cannot and rely entirely on external adapter modules.

Name them as [`APPLICATION.md`](../component/application/APPLICATION.md#entry-points) says: the
runtime goes in the class name in the framework (`Grpc/Application/Entry/OpenSwoole/OpenSwooleApp`) and in
the starter app and `template` (`App\Grpc\App`, `App\Grpc\OpenSwooleApp`). A new module adds an
`App\<Module>` namespace to the app, never a per-runtime one.

## Container mechanics to remember

- **Publishers are deferred.** `publishers()` register lazy callbacks; a service is not "instantiated"
  until first resolved. When gating on an _optional_ registered-but-unmaterialized service, use the
  container's `has(...)` availability check, **not** an "is instantiated" check.
- **`getSingleton` is strict.** Resolving a class that was never published throws. User-supplied
  middleware must be registered (published) by the application, exactly as in the existing modules.

## Adapters

Adapters live in **separate entry modules/repos** depending on the _published_ framework plus the
native driver/server library. They translate the native call into the module's inbound type, invoke
the kernel handler, and translate the outbound type back. They are thin (translation only) and never
re-implement framework concerns. During development, verify an adapter compiles against the local
framework with a build-tool composite build, then release the framework, then bump + green the adapter.

## Testing

- Mirror the source tree in the test tree; **100% line and branch coverage**.
- Unit-test each contract/impl through its public API; use container-backed fixtures for middleware
  chains.
- Add **functional** tests that boot the full stack from a registered controller and drive a unit of
  work end-to-end — including the "not matched" default and "per-route stage 6 and stage 7 middleware
  actually fires".
- Reusable controllers/middleware are fixtures.

## Checklist

- [ ] Inbound + outbound value types, supporting values, enums (immutable, `with*`, factories).
- [ ] `Route`, `RouteCollection`, `Router`.
- [ ] Stage contracts + handler contracts + result records + abstract `Handler` + concrete handlers.
- [ ] Kernel handler (+ contract) with try/catch → status mapping; adapter contract.
- [ ] Throwable contract + base + specific exceptions.
- [ ] Registration: route-provider contract. Attributes + collector in a port that reads attributes.
- [ ] Config + contract; published by the module's service provider.
- [ ] Service + component provider pairs; stage handlers published as shared singletons.
- [ ] The module's `Application` subcomponent: the application contract, the component provider contract,
      the application, the child application, the component provider and the config.
- [ ] The protocol base in `Application/Entry/Abstract/`, which constructs the module's own application,
      and the single-shot entry and the worker base that extend it.
- [ ] Adapter(s) in separate entry module(s).
- [ ] Tests mirroring the source tree at 100% coverage, including end-to-end wiring.

## Reference implementations

- **CLI** — map lookup, no client transport; closest to Queue.
- **HTTP** — pattern matching, request/response bytes, in-core `Exchange*` server.
- **gRPC** — map lookup, typed messages, cooperative cancellation, external adapters. See
  [`GRPC.md`](../component/grpc/GRPC.md).
