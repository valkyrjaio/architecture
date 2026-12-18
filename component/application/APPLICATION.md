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
| `Kernel`     | the application itself, and the child application       |
| `Entry`      | the entry points, one per protocol and per runtime      |
| `Data`       | the config contracts, and their default implementations |
| `Directory`  | the resolver for a path inside the project              |
| `Constant`   | the framework's own version and identity values         |
| `Provider`   | the component provider contract                         |
| `Throwable`  | the component's throwable contract and its exceptions   |

---

## Structure

Every class a port builds, where it sits, and what it does.

| Class                                                              | Is                                                         |
| ------------------------------------------------------------------ | ---------------------------------------------------------- |
| `Kernel/Contract/ApplicationContract`                              | the application contract                                   |
| `Kernel/<Framework>`                                               | the application, named for the framework                   |
| `Kernel/ChildApplication`                                          | the application scoped to one unit of work                 |
| `Data/Contract/ConfigContract`                                     | the config contract every application implements           |
| `Data/Contract/<Protocol>ConfigContract`                           | one per protocol an application may run                    |
| `Data/<Framework>Config`                                           | the config a port ships, where the application writes none |
| `Data/<Protocol>Config`                                            | one per protocol, on the same footing                      |
| `Directory/Directory`                                              | resolves a path inside the project                         |
| `Constant/<Framework>Info`                                         | the framework's own version and identity                   |
| `Entry/Abstract/App`                                               | the boot every entry point shares                          |
| `Entry/<Protocol>`                                                 | one entry point per protocol                               |
| `Entry/<Runtime>/<Runtime><Protocol>`                              | one per runtime that needs its own server                  |
| `Provider/Contract/ComponentProviderContract`                      | the contract every component aggregator implements         |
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

A port ships an aggregator for each shape of application it supports: one for
the protocol alone, and one per combination an application runs together. Each
names the components that shape needs, so an application names one provider
rather than listing components itself.

### Order

| In                          | The order is                                        |
| --------------------------- | --------------------------------------------------- |
| the config contracts        | the application's own, then one per protocol        |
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

---

## The application surface

Every port declares these on the application, with no addition and no omission:

| Operation                  | Answers                                          |
| -------------------------- | ------------------------------------------------ |
| `getContainer`             | the container this application built             |
| `getProviders`             | every component provider collected from the tree |
| `getContainerProviders`    | the service providers collected from the tree    |
| `getEventProviders`        | the listener providers collected from the tree   |
| `getHttpProviders`         | the HTTP route providers collected from the tree |
| `getCliProviders`          | the CLI route providers collected from the tree  |
| `publishProviderCallbacks` | run the config's publish callbacks               |
| `getEnvironment`           | which environment this is                        |
| `getDebugMode`             | whether debug mode is on                         |
| `getVersion`               | the application's version                        |

A port adds one reader per protocol it supports, named for that protocol. A port
with gRPC adds the gRPC one; a port without it does not.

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

---

## Permitted variation

| Variation                    | Reason                                              |
| ---------------------------- | --------------------------------------------------- |
| which runtimes have an entry | each ecosystem has its own servers                  |
| which protocol readers exist | a port declares one per protocol it has             |
| how a path is resolved       | each language names its own path separator and root |

Nothing else varies. The config surface and the provider walk are identical in
every port.
