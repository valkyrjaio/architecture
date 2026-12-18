# Application

The Application component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

The Application component boots. It reads the application's config, builds the
container, registers every component the config names, and hands control to an
entry point.

It is the only component that knows the application exists. Every other component
is handed what it needs and never reaches upward.

---

## Hierarchy

| Subcomponent | Holds                                                   |
| ------------ | ------------------------------------------------------- |
| `Kernel`     | the applications, one per protocol, and the children    |
| `Entry`      | the entry points, one per protocol and per runtime      |
| `Data`       | the config contracts, and their default implementations |
| `Directory`  | the resolver for a path inside the project              |
| `Constant`   | the framework's own version and identity values         |
| `Provider`   | the component provider contracts                        |
| `Throwable`  | the component's throwable contract and its exceptions   |

---

## Structure

Every class a port builds, where it sits, and what it does.

| Class                                                              | Is                                                         |
| ------------------------------------------------------------------ | ---------------------------------------------------------- |
| `Kernel/Contract/ApplicationContract`                              | the shared application contract                            |
| `Kernel/Contract/<Protocol>ApplicationContract`                    | one per protocol, extending the shared contract            |
| `Kernel/Abstract/<Framework>`                                      | the shared application, named for the framework            |
| `Kernel/<Protocol><Framework>`                                     | one application per protocol                               |
| `Kernel/Abstract/ChildApplication`                                 | the shared child application                               |
| `Kernel/<Protocol>ChildApplication`                                | one child per protocol that runs in worker mode            |
| `Data/Contract/ConfigContract`                                     | the config contract every application implements           |
| `Data/Contract/<Protocol>ConfigContract`                           | one per protocol an application may run                    |
| `Data/Contract/Cli<Protocol>ConfigContract`                        | one per protocol that Cli can boot to read                 |
| `Data/<Framework>Config`                                           | the config a port ships, where the application writes none |
| `Data/<Protocol>Config`                                            | one per protocol, on the same footing                      |
| `Directory/Directory`                                              | resolves a path inside the project                         |
| `Constant/<Framework>Info`                                         | the framework's own version and identity                   |
| `Entry/Abstract/App`                                               | the boot every entry point shares                          |
| `Entry/<Protocol>`                                                 | one entry point per protocol                               |
| `Entry/<Runtime>/<Runtime><Protocol>`                              | one per runtime that needs its own server                  |
| `Provider/Contract/ComponentProviderContract`                      | the contract every component aggregator implements         |
| `Provider/Contract/<Protocol>ComponentProviderContract`            | one per protocol, extending the shared contract            |
| `Provider/<Protocol>ApplicationComponentProvider`                  | the components one protocol's application needs            |
| `Throwable/Contract/ApplicationThrowable`                          | the component's throwable contract                         |
| `Throwable/Exception/Abstract/ApplicationInvalidArgumentException` | the caller's-failure base                                  |
| `Throwable/Exception/Abstract/ApplicationRuntimeException`         | the run-time-failure base                                  |
| `Throwable/Exception/ApplicationProviderCycleException`            | the provider tree holds a cycle                            |
| `Throwable/Exception/ApplicationInvalidTimezoneIdException`        | the config names a timezone id that does not exist         |

**The application class carries the framework's own name**, not `Application`.
The contract is `ApplicationContract`, so the class needs a name of its own, and
the framework's name is the one a reader recognizes.

### `Entry/` has two axes, and they do not mix

An entry point is named for a **protocol**, and, where a runtime needs its own
server, for a **runtime**.

| Entry                           | Runs                                      |
| ------------------------------- | ----------------------------------------- |
| `Entry/Abstract/App`            | nothing; it is the boot the others share  |
| `Entry/Http`                    | the protocol on the language's own server |
| `Entry/Cli`                     | the protocol from a command               |
| `Entry/<Runtime>/<Runtime>Http` | the protocol on that runtime's server     |

The framework groups by **adapter**, with the protocol in the class name. A
starter application groups by **protocol**, with the runtime in the class name.
A port keeps the two apart: a runtime directory holds the class for that
runtime, and the protocol entry at the top holds the one the language serves
itself.

Warning: a port that nests a protocol entry under a runtime directory, or a
runtime entry at the top, gives one class two homes and a reader two places to
look.

### One component provider per protocol

A port ships one aggregator for each protocol. Each aggregator names the
components that protocol's application needs, so an application names one
provider rather than listing components itself.

A port ships no aggregator for a combination of protocols. An application runs
one protocol, and Cli reads another protocol by booting it
([Cli boots another protocol's application](#cli-boots-another-protocols-application)).

### Order

| In                          | The order is                                        |
| --------------------------- | --------------------------------------------------- |
| the config contracts        | the application's own, then one per protocol        |
| the application contracts   | the shared one, then one per protocol               |
| the entry points            | the abstract, the protocols, then the runtimes      |
| a provider's component list | the components it depends on, in dependency order   |
| the throwables              | the contract, the two bases, then the concrete ones |

---

## Using it

### Write the config

An application declares one config class. Give it the application's identity and
environment, then list the component providers the application registers. That
list is everything the framework needs to assemble itself.

Add a protocol's config for each protocol the application serves, carrying the
middleware scheduled at each of that protocol's stages.

A port whose config contracts are split per concern lets one class implement
several of them, so an application that needs a setting from two contracts
declares one class rather than two objects.

### List the providers in dependency order

The list is walked in order, and a provider's own dependencies are registered
before it. Order the list by what depends on what, because that order is the only
control over precedence: a later provider's binding for the same id replaces an
earlier one's.

A provider named twice registers twice. A provider that is reachable from two
parents registers under each parent, and the later registration replaces the
earlier one. A cycle throws `ApplicationProviderCycleException`, so break the
cycle in the provider lists.

### Point a runtime at an entry

Pick the entry for the protocol and the runtime being deployed, and point the
runtime at it. The entry selects the config and drives the component; nothing
else needs wiring.

### Boot without the cache first

An application runs with no generated data at all, so build and test it that way,
and generate the cache when a deployment needs the cold start
([`DATA_CACHE.md`](../../convention/DATA_CACHE.md)).

Warning: a binding registered outside a provider reaches the uncached run only.
An application that registers directly works until it generates a cache.

---

## The config is the entry point for everything

An application declares one config class. It is the single place the framework
reads to learn what the application is, and there is **no configuration file
format** — no YAML, no JSON, no INI. The config is a class, so it is typed, and
the build tool reads it statically.

The base config declares the application's identity and environment:

| Setting         | Says                                                |
| --------------- | --------------------------------------------------- |
| `version`       | the application's own version                       |
| `environment`   | which environment this is                           |
| `debugMode`     | whether the application reports detail on a failure |
| `timezone`      | the default timezone, as a valid timezone id        |
| `key`           | the application secret, with no default             |
| `namespace`     | the application's own source namespace              |
| `dir`           | the application's source directory                  |
| `dataPath`      | where the generated data classes are written        |
| `dataNamespace` | the namespace those generated classes take          |
| `providers`     | the component providers to register                 |
| `callbacks`     | the publish callbacks to run                        |

The application's own **name** is also configured, and which contract carries it
varies: a port holds it on the base config, or on the config of the protocol that
prints it. The name is read where an identity is shown, so either placement
works, and nothing else reads it.

**An invalid `timezone` id throws.** The application throws
`ApplicationInvalidTimezoneIdException` when it sets the default timezone from an
id that does not exist. A port does not fall back to another timezone, and it does
not set the invalid id.

**`key` has no default.** A default key is a published key, so the application
supplies the key. The config does not check the key. The Crypt component throws
when it runs with no key ([`CRYPT.md`](../crypt/CRYPT.md)).

**`providers` replaces rather than extends.** A config that declares the list
declares the whole list. A port does not merge an application's list into a
default one, because a silent merge makes the registered set unpredictable.

### One config contract per protocol

Each protocol gets its own config contract, holding the middleware scheduled at
each of its stages — one property per stage, named for the stage. So an
application configures the protocols it uses and constructs nothing for the ones
it does not.

The property name follows the stage name, which makes the pipeline in
[`LIFECYCLE.md`](../../convention/LIFECYCLE.md) readable directly from the config. A
protocol with no stage 6 has no property for one.

The wider rule for splitting a config per adapter and per subcomponent is in
[`COMPONENT_CONFIG.md`](../../convention/COMPONENT_CONFIG.md).

---

## The provider tree

A **component provider** declares what a component contributes. It names the
component providers it depends on, and then the providers it adds for each kind:
container bindings, event listeners, and the routes for each protocol.

The framework walks that tree from the config, depth first and post-order: a
provider's whole dependency subtree registers before the provider itself, so
anything a provider depends on is already registered when it runs.

**The walk registers a provider each time the tree names it, and it never
dedupes.** A provider named twice in one list registers twice. A provider that two
parents name registers under each parent. The order of registration is the order
of the tree, so a later registration replaces an earlier one, the same as for
middleware. The build tool's walk does the same, which is what makes the cached
and uncached paths agree.

**A cycle throws `ApplicationProviderCycleException`.** A cycle is a provider that
names itself, directly or through its dependencies. The walk tracks only the
providers on the current path from the config to the provider it walks, and it
compares them by class, because a provider list constructs a new instance each
time it runs. It never
removes a provider and never changes the order. A provider that repeats outside
the current path is a repeat, not a cycle.

**The config's order decides precedence among siblings**, and the post-order walk
decides the rest: a provider's dependencies register before it, whatever order the
config lists them in.

**A provider list holds constructed providers, not references to their types.** The
build tool reads the construction expression statically and resolves the type from
it, so the list is still readable without being run.

Each list is a literal with no conditional logic, for that same reason
([`PROVIDERS.md`](../../convention/PROVIDERS.md)).

### Each protocol has its own component provider contract

The shared `ComponentProviderContract` declares the three operations that every
component has:

| Operation               | Returns                                           |
| ----------------------- | ------------------------------------------------- |
| `getComponentProviders` | the component providers this component depends on |
| `getContainerProviders` | the component's service providers                 |
| `getEventProviders`     | the component's listener providers                |

Each protocol gets its own contract, which extends the shared one and adds one
operation:

| Contract                         | Adds                |
| -------------------------------- | ------------------- |
| `HttpComponentProviderContract`  | `getHttpProviders`  |
| `CliComponentProviderContract`   | `getCliProviders`   |
| `GrpcComponentProviderContract`  | `getGrpcProviders`  |
| `QueueComponentProviderContract` | `getQueueProviders` |

**A component implements only the protocol contracts it supports.** A component
that declares HTTP routes implements the HTTP contract. A component that
declares no routes implements the shared contract alone. No component returns an
empty list for a protocol it does not serve.

Every operation takes the shared `ApplicationContract`, so a provider that varies
by environment reads the environment from it.

A protocol application collects its own routes from the providers that implement
its contract, and passes over every other provider. So a component provider that
an application lists for another protocol's routes registers its bindings and its
listeners, and nothing reads its routes.

---

## The application surface

The application has two layers: a thin shared contract, and one contract per
protocol.

### The shared application

Every port declares these on the shared `ApplicationContract`, with no addition
and no omission:

| Operation                  | Answers                                          |
| -------------------------- | ------------------------------------------------ |
| `getContainer`             | the container this application built             |
| `getProviders`             | every component provider collected from the tree |
| `getContainerProviders`    | the service providers collected from the tree    |
| `getEventProviders`        | the listener providers collected from the tree   |
| `publishProviderCallbacks` | run the config's publish callbacks               |
| `getEnvironment`           | which environment this is                        |
| `getDebugMode`             | whether debug mode is on                         |
| `getVersion`               | the application's version                        |

The shared contract has no protocol reader. A component that needs only the
container, the environment or the debug mode depends on the shared contract.

### One application per protocol

Each protocol gets its own application contract. It extends the shared contract
and adds the one reader for its routes:

| Contract                   | Adds                | Answers                                           |
| -------------------------- | ------------------- | ------------------------------------------------- |
| `HttpApplicationContract`  | `getHttpProviders`  | the HTTP route providers collected from the tree  |
| `CliApplicationContract`   | `getCliProviders`   | the CLI route providers collected from the tree   |
| `GrpcApplicationContract`  | `getGrpcProviders`  | the gRPC route providers collected from the tree  |
| `QueueApplicationContract` | `getQueueProviders` | the queue route providers collected from the tree |

A port declares one application contract per protocol it supports, and none for
a protocol it does not have.

**The reader collects from the providers that implement the protocol's own
component provider contract.** The HTTP application asks each collected
component provider whether it implements `HttpComponentProviderContract`, and
reads `getHttpProviders` from the ones that do.

**Each protocol's routing reads its own application.** The routing service
provider for HTTP resolves `HttpApplicationContract` from the container, and
never the shared contract. The boot binds the application under the shared
contract and under the protocol's contract, so both resolve to the same object.

The shared logic lives in `Kernel/Abstract/<Framework>`: the walk, the
collection of service and listener providers, the callbacks and the config
readers. Each protocol application extends it and adds its reader. A port that
composes instead of inheriting gives each protocol application the shared one as
a field (see [How each port expresses it](#how-each-port-expresses-it)).

### Each entry builds its own protocol's application

The boot in `Entry/Abstract/App` stays shared. It builds the container, binds
the config, runs the callbacks and loads the container data. **Only the step
that constructs the application moves to the protocol entries.** Each protocol
entry constructs its own protocol's application, so `Entry/Http` boots an
`Http<Framework>`, and `Entry/Cli` boots a `Cli<Framework>`.

An entry for a runtime extends the protocol's worker base, so it inherits the
protocol's application with no code of its own.

---

## Entry points

An entry point is the class a runtime starts. It is named for the runtime that
drives it, and the **framework and an application group them on different axes**.

**In the framework, the adapter is the directory and the protocol is the class
name.** One adapter serves several protocols, so the runtime owns the directory
and each protocol gets a class inside it. The default, in-core entry for each
protocol sits at the top level beside them.

**In an application and in the template, the protocol is the directory and the
runtime is the class name.** The application's axis is the protocol module, which
owns the config, the controllers, the routing data and the providers; only the
server driving them differs. The default entry keeps the bare name.

Warning: never nest an application's entry under the runtime. That yields several
classes with the same name inside one protocol, and the variant axis is not
always an adapter, so it cannot be a directory.

A shared abstract base holds what every entry does, and a per-protocol worker
base holds what a persistent runtime does.

---

## Booting without the cache

**Every port boots with no generated cache.** The provider tree is walkable at
run time, so the framework registers everything by walking it.

The cache is a cold-start optimization. It is required only where a process
handles one unit of work and then exits, because that process pays the whole boot
cost every time. A persistent runtime pays it once.

This is why a provider list is a literal of constructed providers rather than a
list of strings: the framework can walk the tree itself, and the build tool can
read the same declaration statically. See
[`DATA_CACHE.md`](../../convention/DATA_CACHE.md).

---

## The child application

A persistent runtime keeps one process alive across many units of work. A **child
application** gives each unit of work its own scope over one shared parent, the
same way a child container does.

The boot happens once, in the parent. Each unit of work then gets a child, and
nothing it registers reaches the parent. See
[`CONTAINER.md`](../container/CONTAINER.md).

**A child exists for each protocol that runs in worker mode**: HTTP, gRPC, and
the queue entries that need a server to receive a delivery. Each one implements
its protocol's application contract, answers `getContainer` with the child
container, and forwards every other operation to its parent. The worker binds
the child on the child container under the shared contract and under the
protocol's contract, so neither resolves to the parent. Its parent is an
application of the same protocol, so the forwarded reader is always there.

The shared forwarding lives in `Kernel/Abstract/ChildApplication`, and each
protocol child adds its reader. A port that composes instead of inheriting may
write the forwarding out in each child.

**Cli has no child.** A Cli process runs one command and exits, so it never runs
in worker mode.

---

## Cli boots another protocol's application

A command that reads another protocol's routes, such as the HTTP route list,
belongs to Cli. **Cli reads that protocol by booting a fresh application for
it**, with its own container. Cli never registers another protocol's components
in its own application.

Cli learns how to boot each protocol from a config contract:

| Contract                 | Property      | Holds                                       |
| ------------------------ | ------------- | ------------------------------------------- |
| `CliHttpConfigContract`  | `httpConfig`  | the HTTP config to boot the HTTP app with   |
| `CliGrpcConfigContract`  | `grpcConfig`  | the gRPC config to boot the gRPC app with   |
| `CliQueueConfigContract` | `queueConfig` | the queue config to boot the queue app with |

An application's Cli config implements the contract for each protocol it wants
Cli to read. These are application configs, like `CliConfigContract`, so
`Data/Contract/` in this component holds them and the boot binds each one the
config implements, the same way it binds a protocol's config contract. The
prefix rules of [`COMPONENT_CONFIG.md`](../../convention/COMPONENT_CONFIG.md)
govern a component's own config, so they do not reach these property names.

A command that reads HTTP resolves `CliHttpConfigContract`. It passes
`httpConfig` to the HTTP entry's `app` operation.

`app` takes a protocol's config and returns that protocol's booted application.
It builds a new container and constructs the application. It then binds the
config, runs the callbacks and loads the container data. `app` is the part of
the boot after the process-wide steps of `start`. So the Cli process keeps its
own throwable handler, its own base directory and its own start time.

The command then reads what it needs from the HTTP application's container.

Warning: constructing an application sets the default timezone, and the
timezone is process-wide. The booted application's `timezone` replaces the Cli
process's own timezone for the rest of the command. Give the protocol's config
the same `timezone` as the Cli config.

**A command for a protocol that the config does not configure fails.** It
writes an error and ends with the error exit code, because a literal route list
cannot register a command only when the config holds the contract.

**Cli lists HTTP, gRPC and Queue as optional dependencies.** An application
that never runs a command reading HTTP needs no HTTP component. No protocol
depends on Cli, so HTTP, gRPC and Queue import nothing from Cli.

The dependency is optional at the level of the published package. Where Cli
and HTTP ship in one package, `http:list` compiles with HTTP, and the dependency
costs nothing. A package that ships Cli alone lists HTTP, gRPC and Queue as its
optional dependencies.

---

## How each port expresses it

[`PORTS.md`](../../convention/PORTS.md) requires every port to express a shape
before it is settled. This shape needs three things: a contract that extends a
contract, a check of whether a value implements a contract, and a field that
holds a config of another protocol.

| Port       | Protocol application                                                                         | Protocol check                      |
| ---------- | -------------------------------------------------------------------------------------------- | ----------------------------------- |
| PHP        | an interface extends `ApplicationContract`; the class extends `Abstract\<Framework>`         | `instanceof`                        |
| Java       | an interface extends `ApplicationContract`; the class extends `abstract_.<Framework>`        | `instanceof` with a pattern         |
| TypeScript | an interface extends `ApplicationContract`; the class extends the abstract class             | a type guard on the protocol getter |
| Go         | an interface embeds `ApplicationContract`; the struct embeds the shared struct               | a type assertion                    |
| Python     | an abstract base class subclasses `ApplicationContract`; the class subclasses the shared one | `isinstance`                        |

**Go composes.** Go has one shared application struct, which every protocol
application embeds. The generic entry boots the shared struct, and each protocol
entry wraps it in its own protocol struct before the boot binds it. The shared
entry is typed by the shared contract, and the protocol reader sits on the
protocol contract only.

**TypeScript has no interface at run time.** A TypeScript type guard checks the
protocol getter on the provider, so a provider implements a protocol contract by
declaring the getter. Go's type assertion reads the method set the same way.
The build tool makes the same test as each port's run time
([`SINDRI.md`](../../convention/SINDRI.md#the-tool-reads-a-protocols-routes-where-the-application-does)).

---

## Permitted variation

| Variation                                          | Reason                                                                                                |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| which runtimes have an entry                       | each ecosystem has its own servers                                                                    |
| which protocol readers exist                       | a port declares one per protocol it has                                                               |
| which protocol contracts exist                     | a port declares the application, component provider and Cli config contracts for the protocols it has |
| how a protocol application shares the shared logic | a port inherits from the abstract application, or composes it as a field (Go)                         |
| how a provider's protocol is checked               | a nominal port checks the contract; a structural port checks the getter                               |
| how a path is resolved                             | each language names its own path separator and root                                                   |

Nothing else varies. The config surface and the provider walk are identical in
every port.
