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

The Application component holds what every protocol's application shares. It
holds the shared application contract, the abstract application, the abstract
boot, the shared config and the light component provider. The light component
provider names the Container and the Event components, and nothing else.

Each protocol builds its own application on this component, in an `Application`
subcomponent of the protocol's own component
([The protocol application](#the-protocol-application)). So an application that
installs Http installs this component, the Container and the Event
components, and Http builds on them.

Three places construct or boot an application: this component, the protocol
`Application` subcomponents, and a Cli subcomponent that reads another protocol.
That Cli subcomponent boots the other protocol's application through its entry
point ([Cli reads another protocol](#cli-reads-another-protocol)). Every other
component reads an application only through a contract that the container
resolves: the shared `ApplicationContract`, or its own protocol's contract.

---

## Hierarchy

| Subcomponent | Holds                                                                            |
| ------------ | -------------------------------------------------------------------------------- |
| `Kernel`     | the shared application contract, the abstract application and the abstract child |
| `Entry`      | the abstract boot that every entry point shares                                  |
| `Data`       | the shared config contract, and its default implementation                       |
| `Directory`  | the resolver for a path inside the project                                       |
| `Constant`   | the framework's own version and identity values                                  |
| `Provider`   | the shared component provider contract, and the light component provider         |
| `Throwable`  | the component's throwable contract and its exceptions                            |

---

## Structure

Every class a port builds, where it sits, and what it does.

| Class                                                              | Is                                                                       |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| `Kernel/Contract/ApplicationContract`                              | the shared application contract                                          |
| `Kernel/Abstract/<Framework>`                                      | the shared application, named for the framework                          |
| `Kernel/Abstract/ChildApplication`                                 | the shared forwarding of a child to its parent                           |
| `Data/Contract/ConfigContract`                                     | the config contract every application config implements                  |
| `Data/<Framework>Config`                                           | the config a port ships, where the application writes none               |
| `Directory/Directory`                                              | resolves a path inside the project                                       |
| `Constant/<Framework>Info`                                         | the framework's own version and identity                                 |
| `Entry/Abstract/App`                                               | the boot every entry point shares, apart from the protocol's three steps |
| `Provider/Contract/ComponentProviderContract`                      | the contract every component provider implements                         |
| `Provider/ApplicationComponentProvider`                            | the light component provider: the Container and the Event components     |
| `Throwable/Contract/ApplicationThrowable`                          | the component's throwable contract                                       |
| `Throwable/Exception/Abstract/ApplicationInvalidArgumentException` | the caller's-failure base                                                |
| `Throwable/Exception/Abstract/ApplicationRuntimeException`         | the run-time-failure base                                                |
| `Throwable/Exception/ApplicationProviderCycleException`            | the provider tree holds a cycle                                          |
| `Throwable/Exception/ApplicationInvalidTimezoneIdException`        | the config names a timezone id that does not exist                       |

**The application class carries the framework's own name**, not `Application`.
The contract is `ApplicationContract`, so the class needs a name of its own, and
the framework's name is the one a reader recognizes.

This component holds no concrete application, no protocol config, no protocol
component provider and no concrete entry point. Each of those belongs to a
protocol, so it lives in that protocol's `Application` subcomponent.

### Order

| In                          | The order is                                        |
| --------------------------- | --------------------------------------------------- |
| a provider's component list | the components it depends on, in dependency order   |
| the throwables              | the contract, the two bases, then the concrete ones |

---

## Using it

### Write the config

An application declares one config class. Give it the application's identity and
environment, then list the component providers the application registers. That
list is everything the framework needs to assemble itself.

The config class implements the config contract of the protocol the application
serves. That contract extends `ConfigContract`, and it carries the middleware
scheduled at each of that protocol's stages.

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

Pick the protocol's entry for the runtime being deployed, and point the runtime
at it. The entry selects the config and drives the component. Nothing else needs
wiring.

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

**`start` sets the default timezone, and nothing else does.** The timezone is a
process-wide setting, so `start` sets it beside the other process-wide steps.
Constructing an application does not set it, and `app` does not set it.

**An invalid `timezone` id throws.** `start` throws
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

Each protocol gets its own application config contract, in the protocol's
`Application` subcomponent. It extends `ConfigContract`, and it holds the
middleware scheduled at each of the protocol's stages. Each stage gets one
property, named for the stage. So an application configures the protocol it
runs and constructs nothing for the others.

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

### The shared component provider contract

The shared `ComponentProviderContract` declares the three operations that every
component has:

| Operation               | Returns                                           |
| ----------------------- | ------------------------------------------------- |
| `getComponentProviders` | the component providers this component depends on |
| `getContainerProviders` | the component's service providers                 |
| `getEventProviders`     | the component's listener providers                |

Each protocol's `Application` subcomponent holds a `ComponentProviderContract`
of its own. It extends the shared contract and adds the getter for the
protocol's route providers.

**A component implements only the protocol contracts it supports.** A component
that declares HTTP routes implements Http's `ComponentProviderContract`. A
component that declares no routes implements the shared contract alone. No
component returns an empty list for a protocol it does not serve.

Every operation takes the shared `ApplicationContract`, so a provider that varies
by environment reads the environment from it.

A protocol application collects its own routes from the providers that implement
its protocol's contract, and passes over every other provider. So a component
provider that an application lists for another protocol's routes registers its
bindings and its listeners, and nothing reads its routes.

### The light component provider

`ApplicationComponentProvider` names the Container and the Event components. Each
protocol's component provider names it first, and then names the protocol's own
components. A protocol's component provider names the light one in its provider
list rather than extending its class, because the build tool reads a provider
list as a literal.

---

## The application surface

The application has two layers: the thin shared contract in this component, and
one contract per protocol in that protocol's `Application` subcomponent.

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

The shared logic lives in `Kernel/Abstract/<Framework>`: the walk, the
collection of service and listener providers, the callbacks and the config
readers. Each protocol's application extends it and adds its reader. A port that
composes instead of inheriting gives each protocol application the shared one as
a field (see [How each port expresses it](#how-each-port-expresses-it)).

---

## The protocol application

Each protocol component holds an `Application` subcomponent. Http, Cli, Grpc and
Queue each hold one, and a protocol that a port adds later takes the same shape.
The subcomponent holds the protocol's application, its entry points, its
component provider and its application config.

`<P>` stands for the protocol's name below.

| Class                                                         | Is                                                                                  |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `<P>/Application/Kernel/Contract/ApplicationContract`         | extends the shared `ApplicationContract`, and adds `get<P>Providers`                |
| `<P>/Application/Kernel/<Framework>`                          | extends `Kernel/Abstract/<Framework>`, and implements the protocol's contract       |
| `<P>/Application/Kernel/ChildApplication`                     | extends `Kernel/Abstract/ChildApplication`, for a protocol that runs in worker mode |
| `<P>/Application/Provider/Contract/ComponentProviderContract` | extends the shared `ComponentProviderContract`, and adds `get<P>Providers`          |
| `<P>/Application/Provider/<P>ApplicationComponentProvider`    | names `ApplicationComponentProvider` first, then the protocol's own components      |
| `<P>/Application/Data/Contract/<P>ConfigContract`             | the protocol's application config, which extends `ConfigContract`                   |
| `<P>/Application/Data/<P>Config`                              | the default implementation of the protocol's application config                     |
| `<P>/Application/Entry/App`                                   | the protocol's default entry point                                                  |
| `<P>/Application/Entry/Abstract/App`                          | the boot steps the protocol's entries share, for a protocol with a worker base      |
| `<P>/Application/Entry/Abstract/WorkerApp`                    | the worker base for a persistent runtime                                            |
| `<P>/Application/Entry/<Runtime>/<Runtime>App`                | one per runtime that needs its own server                                           |

**A class takes the name of the role it fills, and the protocol segment carries
the protocol.** A component provider and a config keep the protocol prefix. The
provider rule and the config rule each require a name that is unique across the
framework. A port qualifies the shared class where a protocol class has the same
name ([How each port expresses it](#how-each-port-expresses-it)).

**The reader collects from the providers that implement the protocol's own
component provider contract.** The HTTP application asks each collected
component provider whether it implements Http's `ComponentProviderContract`, and
reads `getHttpProviders` from the ones that do.

**Each protocol's routing reads its own application.** The routing service
provider for HTTP resolves Http's `ApplicationContract` from the container, and
never the shared contract. The boot binds the application under the shared
contract and under the protocol's contract, so both resolve to the same object.

### Each protocol's component provider

| Component provider                  | Names                                                                  |
| ----------------------------------- | ---------------------------------------------------------------------- |
| `HttpApplicationComponentProvider`  | `ApplicationComponentProvider`, then the HTTP, Log and View components |
| `CliApplicationComponentProvider`   | `ApplicationComponentProvider`, then the CLI and Log components        |
| `GrpcApplicationComponentProvider`  | `ApplicationComponentProvider`, then the gRPC and Log components       |
| `QueueApplicationComponentProvider` | `ApplicationComponentProvider`, then the Queue and Log components      |

The provider table states the exact list of each one, in order
([`PROVIDERS.md`](../../convention/PROVIDERS.md)). The HTTP client is not in the HTTP
list, because an application that only answers requests sends none. An application
that sends requests adds `HttpClientComponentProvider`.

A port ships no component provider for a combination of protocols. An
application runs one protocol, and Cli reads another protocol by booting it
([Cli reads another protocol](#cli-reads-another-protocol)).

### Each entry builds its own protocol's application

The boot in `Entry/Abstract/App` stays shared. **Three steps belong to the
protocol.** They construct the protocol's own application, bind that application
under the protocol's application contract, and bind the config under the
protocol's config contract. The shared boot does every other step, and it binds
the application under the shared contract.

**One class in each protocol holds the three steps.** Http, Grpc and Queue each
have a worker base beside the default entry. Their `Entry/Abstract/App` extends
the shared `Entry/Abstract/App` and holds the steps, and each default entry and the
worker base extend it. A runtime entry extends a worker base, so it inherits
the protocol's application with no code of its own.

Cli has one entry and no worker base, so it has no `Entry/Abstract/App` of its own.
Its `Entry/App` extends the shared one and holds the three steps.

Queue has more than one default, because a queue entry is told apart by who
starts a delivery:

| Queue entry                                      | Runs                                               |
| ------------------------------------------------ | -------------------------------------------------- |
| `Queue/Application/Entry/App`                    | one job                                            |
| `Queue/Application/Entry/PushApp`                | one job that a processor sends, and its settlement |
| `Queue/Application/Entry/Abstract/App`           | nothing; it is what every queue entry shares       |
| `Queue/Application/Entry/Abstract/WorkerApp`     | nothing; it is what a persistent runtime shares    |
| `Queue/Application/Entry/Abstract/PullApp`       | nothing; it is what a polling runtime shares       |
| `Queue/Application/Entry/Abstract/InternalApp`   | nothing; it is what an in-process client shares    |
| `Queue/Application/Entry/<Runtime>/<Runtime>App` | the jobs of that runtime's processor               |

---

## Entry points

An entry point is the class a runtime starts. **The framework and an application
both group the entry points by protocol, and both put the runtime in the class
name.** The default entry keeps the bare name `App`, and a runtime entry is
`<Runtime>App`.

**In the framework, the protocol's `Application` subcomponent holds the
entries.** `Entry/App` is the default, and each runtime that needs its own
server gets a directory with its `<Runtime>App` inside it. So the class name
alone tells the runtime, and no two entries that a runtime starts share a name in
one protocol.

**In an application and in the template, the protocol module holds the
entries.** The application's axis is the protocol module, which owns the config,
the controllers, the routing data and the providers. Only the server that drives
them differs, so the runtime entry sits beside `App` with no directory of its
own.

Warning: never name a runtime entry `App` inside a runtime directory. That yields
several entries named `App` inside one protocol, and a reader cannot tell them
apart by name.

The shared abstract base holds what every entry does. A protocol's abstract base
holds what each entry of that protocol does, and its worker base holds what a
persistent runtime does.

---

## Booting

`Entry/Abstract/App` declares two operations that boot an application.

**`start` runs the process-wide steps, and then calls `app`.** It installs a
default throwable handler, records the start time, sets the base path and sets
the default timezone. A process runs `start` once.

**`app` takes a protocol's config and returns that protocol's booted
application.** It builds a new container and constructs the application. It
then binds the config, runs the callbacks and loads the container data. `app`
changes nothing outside the container it builds. So a caller that already runs
in a booted process calls a protocol entry's `app`, and keeps its own throwable
handler, base path, start time and timezone.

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
the queue entries that run in a persistent process. Each one implements
its protocol's application contract, answers `getContainer` with the child
container, and forwards every other operation to its parent. The worker binds
the child on the child container under the shared contract and under the
protocol's contract, so neither resolves to the parent. Its parent is an
application of the same protocol, so the forwarded reader is always there.

The shared forwarding lives in `Kernel/Abstract/ChildApplication`, and each
protocol's `Kernel/ChildApplication` adds its reader. A port that composes
instead of inheriting may write the forwarding out in each child.

**Cli has no child.** A Cli process runs one command and exits, so it never runs
in worker mode.

---

## Cli reads another protocol

A command that reads another protocol's routes, such as the HTTP route list,
belongs to Cli. **Cli reads that protocol by booting a fresh application for
it**, with its own container. The command calls `app` on the protocol's
`Entry/App`. Cli never registers another protocol's components in its own
application.

Cli holds one subcomponent for each protocol it reads, and an application adds
that subcomponent on purpose. The subcomponents, their config contracts and
their commands are in [`CLI.md`](../cli/CLI.md#commands-that-read-another-protocol).

---

## How each port expresses it

[`PORTS.md`](../../convention/PORTS.md) requires every port to express a shape
before it is settled. This shape needs three things: a contract that extends a
contract, a check of whether a value implements a contract, and a way to name
two classes that share a name. The table states how each port expresses each
one.

| Port       | Protocol application                                                                                    | Protocol check                      | Shared class of the same name |
| ---------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------- | ----------------------------- |
| PHP        | an interface extends the shared `ApplicationContract`; the class extends `Abstract\<Framework>`         | `instanceof`                        | a `use` alias                 |
| Java       | an interface extends the shared `ApplicationContract`; the class extends `abstract_.<Framework>`        | `instanceof` with a pattern         | the fully qualified name      |
| TypeScript | an interface extends the shared `ApplicationContract`; the class extends the abstract class             | a type guard on the protocol getter | an import alias               |
| Go         | an interface embeds the shared `ApplicationContract`; the struct embeds the shared struct               | a type assertion                    | an import alias               |
| Python     | an abstract base class subclasses the shared `ApplicationContract`; the class subclasses the shared one | `isinstance`                        | a module alias                |

**Go composes.** Go has one shared application struct, which every protocol
application embeds. The construction step of each protocol wraps the shared struct
in its own protocol struct before the boot binds it. The shared boot is typed by
the shared contract, and the protocol reader sits on the protocol contract only.

**Go has no abstract segment.** So the default entry and the protocol's
`Entry/Abstract/App` are in one Go package, and they cannot both be `App`. Go
spells the abstract one as the unexported struct `app`, and each default entry and
`WorkerApp` embed it. An application in another package cannot embed `app`, so it
embeds `App` or `WorkerApp`.

**TypeScript has no interface at run time.** A TypeScript type guard checks the
protocol getter on the provider, so a provider implements a protocol contract by
declaring the getter. Go's type assertion reads the method set the same way.
The build tool makes the same test as each port's run time
([`SINDRI.md`](../../convention/SINDRI.md#the-tool-reads-a-protocols-routes-where-the-application-does)).

---

## Permitted variation

| Variation                                          | Reason                                                                        |
| -------------------------------------------------- | ----------------------------------------------------------------------------- |
| which runtimes have an entry                       | each ecosystem has its own servers                                            |
| which protocol `Application` subcomponents exist   | a port declares one for each protocol it has                                  |
| how a protocol application shares the shared logic | a port inherits from the abstract application, or composes it as a field (Go) |
| how a provider's protocol is checked               | a nominal port checks the contract; a structural port checks the getter       |
| how a protocol's `Entry/Abstract/App` is spelled   | a port with no abstract segment uses an unexported type (Go)                  |
| how a shared class of the same name is qualified   | each language has its own way to name two classes that share a name           |
| how a path is resolved                             | each language names its own path separator and root                           |

Nothing else varies. The config surface and the provider walk are identical in
every port.
