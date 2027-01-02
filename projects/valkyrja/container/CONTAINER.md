# Container

The Container component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike. The protos in
[`projects/gleipnir/container`](../../gleipnir/container/ContainerContract.gleipnir) define the shape of each contract.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

The container registers every service in an application and resolves it on
demand. Every other component depends on it, and no component depends on an
application.

The container is the only place a service is constructed. A class never
constructs its own dependency, and a class never reaches for a global.

---

## Hierarchy

| Subcomponent | Holds                                                      |
| ------------ | ---------------------------------------------------------- |
| `Manager`    | the container itself, and the child container              |
| `Data`       | the serialized registration set the build tool generates   |
| `Provider`   | the service provider contract, and the component providers |
| `Throwable`  | the component's throwable contract and its exceptions      |

A port adds `Constant` when it needs a binding-key constants file; a language that names
a class natively needs none. A port that reads attributes may also add a segment for the
marker that declares a provider method. The binding-key rule is in
[`CONTAINER_BINDINGS.md`](../../../convention/CONTAINER_BINDINGS.md).

---

## Structure

Every class a port builds, where it sits, and what it does.

| Class                                                             | Is                                                     |
| ----------------------------------------------------------------- | ------------------------------------------------------ |
| `Manager/Contract/ContainerContract`                              | the component contract a caller resolves through       |
| `Manager/Contract/ProvidersAwareContract`                         | the surface for registering and asking after providers |
| `Manager/Container`                                               | the container                                          |
| `Manager/ChildContainer`                                          | a container scoped to one unit of work                 |
| `Manager/Trait/ProvidersAware`                                    | the provider bookkeeping both containers share         |
| `Data/Contract/ContainerDataContract`                             | the contract of the registration set                   |
| `Data/ContainerData`                                              | the generated bindings a cached run loads              |
| `Provider/Contract/ServiceProviderContract`                       | the contract every service provider implements         |
| `Provider/ContainerComponentProvider`                             | the component aggregator                               |
| `Provider/ContainerServiceProvider`                               | the component's own bindings                           |
| `Throwable/Contract/ContainerThrowable`                           | the component's throwable contract                     |
| `Throwable/Exception/Abstract/ContainerInvalidArgumentException`  | the caller's-failure base                              |
| `Throwable/Exception/Abstract/ContainerRuntimeException`          | the run-time-failure base                              |
| `Throwable/Exception/ContainerCyclicAliasException`               | raised for an alias chain that returns to itself       |
| `Throwable/Exception/ContainerInvalidPublishCallbackException`    | raised for a publisher that cannot be called           |
| `Throwable/Exception/ContainerInvalidReferenceException`          | raised for a service id nothing registered             |
| `Throwable/Exception/ContainerInvalidSingletonArgumentsException` | raised for arguments that a singleton cannot take      |

**Two contracts, one container.** `ContainerContract` holds the services.
`ProvidersAwareContract` holds the four operations for providers, because to fill a
container from providers is a separate job. `ContainerContract` extends it, so code that has
a container can call each operation without a second lookup or a cast. Code that only works
with providers names `ProvidersAwareContract` alone.

**The provider bookkeeping is shared, not inherited.** Both containers register
providers the same way, and neither is the other's parent, so the behavior lives
in something both include rather than in a base one extends.

### Order

| In                          | The order is                                            |
| --------------------------- | ------------------------------------------------------- |
| the contract's operations   | register, resolve, inspect, then the registration set   |
| within register             | the singleton, the service, the alias                   |
| within resolve              | the one for each kind, then the any-kind one            |
| within inspect              | `has`, the singleton, the service, the alias            |
| within the registration set | `getData`, `setFromData`, then `addFromData`            |
| the throwables              | the contract, the bases, then the concrete ones by name |

The registering operations come before the resolving ones because nothing
resolves before something registers, and a reader of the contract meets the two
in that order.

---

## The service types

A registration is one of these kinds, and the kind decides the lifetime.

| Kind      | Lifetime                                    | Registered with                 |
| --------- | ------------------------------------------- | ------------------------------- |
| singleton | built once, then the same object every time | `bindSingleton`, `setSingleton` |
| service   | built again for every resolution            | `bind`                          |
| alias     | no object of its own; names another id      | `bindAlias`                     |

A singleton has two parts, and the container tells them apart: a **binding**, which
is the registered factory and stays after the object is built, and an **instance**,
which is the built object. The distinction exists so a child container can reuse a built instance
and still defer an unbuilt one.

---

## Using it

### Register a service

Pick the method by the lifetime the service needs. `bindSingleton` for a service
the application shares, `bind` for one the caller needs fresh, `setSingleton` for
an object that is already built, and `bindAlias` to give an existing id a second
name.

A binding takes a **factory**, and the factory receives the container and the
caller's arguments. It constructs the service and returns it, resolving each
dependency from the container it was handed. A factory never reaches for a
global, and it never constructs the container.

### Every service needs a binding

**The container builds nothing that a binding does not describe.** There is no
autowiring, and the container never constructs the class an id happens to name.

So a resolution of an unregistered id **throws**. This is the rule that catches
people out, because a config names a class and the framework resolves that class
through the container: naming a middleware, a listener or a replacement by class
is not registering it. One explicit place states how each service is built.

### Resolve a service

Call the method for the kind you registered: `getSingleton`, `getService`, or
`getAliased`. `get` resolves any kind and costs an extra lookup, so prefer the
specific method on a path that runs for every unit of work.

Resolving a singleton builds it on the first call and returns the cached object
afterward. Resolving a service builds it every time.

### Inspect before acting

The `is*` and `has` operations let an application branch on what is registered.
`has` answers whether an id resolves at all. `isSingletonInstance` answers
whether a singleton is built **without building it**, which is how code reads
live state without forcing construction. `getAliasedId` reports what an alias
names without resolving it. A singleton is a service that persists, so `isService` is true for
it too.

### Declare a provider rather than registering directly

An application registers through a **service provider**, and the provider
declares one map from binding key to the callback that registers it. The
application lists the provider in its config, and the framework walks the tree
and registers everything it finds
([`APPLICATION.md`](../application/APPLICATION.md)).

A publish callback usually builds the instance and sets it as a singleton. It may
instead bind a factory, when the service has to stay fresh per resolution.

### Know when a callback runs

**Registration is deferred by default.** The container stores the map and runs the
callback for an id on the **first resolution of that id**, through any resolve
operation, and at most once. A provider whose services nobody resolves never
runs.

So the cost of a provider an application does not use is the storage of its map,
and nothing else.

### Export and import

`getData` exports the whole registration set. `setFromData` and `addFromData` each import one. An import
is how a generated data class replaces the provider walk
([`DATA_CACHE.md`](../../../convention/DATA_CACHE.md)), and how a child container
receives its parent's registrations.

**`setFromData` replaces everything that the container holds.** Only the registrations of the data
are left, as in a new container that is built from that data. The built objects go, and no
id counts as published. That includes the objects that an entry stored, such as the application
and the container itself, so an entry loads its data with `addFromData`.

**`addFromData` adds to what the container holds.** The parts of the data are the aliases, the
publishers, the factories and the singleton bindings. When the container and the import
hold the same id in the same part, the imported entry replaces the held one. The container
keeps every other entry. An alias therefore stays when the import has a factory for the
same id.

A singleton and a service both have their factory in the same part. An imported factory
therefore replaces the factory of a singleton, and the id stays a singleton. An imported
singleton binding makes a held service of the same id a singleton. The singleton bindings are a map
of each id to itself, because to find a key in a map is faster than to search a list.

The data holds no built object, and it does not tell which publishers ran. An object that
is built therefore stays, and `get` and `getSingleton` go on returning it. An imported
publisher never runs for an id that is published already.

Each of the two checks the aliases before it changes the container. So a container whose
import fails is the same as before.

---

## Canonical operations

Every port declares these on `ContainerContract`, with no addition and no
omission. The name is the vocabulary. A port spells it in its own convention and
changes nothing else.

| Operation             | Answers                                       |
| --------------------- | --------------------------------------------- |
| `bindSingleton`       | register a singleton                          |
| `setSingleton`        | register an object that is already built      |
| `bind`                | register a service                            |
| `bindAlias`           | register an alias to another id               |
| `getSingleton`        | resolve a singleton                           |
| `getService`          | resolve a service                             |
| `getAliased`          | resolve what an alias names                   |
| `get`                 | resolve an id of any kind                     |
| `has`                 | is this id registered in any form             |
| `isSingleton`         | is this id a singleton, built or not          |
| `isSingletonBinding`  | has this id a singleton factory, built or not |
| `isSingletonInstance` | is this id a singleton that is built          |
| `isService`           | has this id a factory, a singleton's included |
| `isAlias`             | is this id an alias                           |
| `getAliasedId`        | report the id an alias names                  |
| `getData`             | export the registration set                   |
| `setFromData`         | replace everything with a registration set    |
| `addFromData`         | add a registration set                        |

**`get` tries the kinds in order: singleton, then service, then alias.** It passes
the caller's arguments to the service and the alias.

**Arguments for a singleton fail.** `get` and `getAliased` throw when the caller passes
arguments and the id holds a singleton, built or not. For an alias, the id that it points to decides. A singleton is one shared object, so
it cannot follow the arguments of one call, and a caller that passes them expects an object
of its own. An empty set of arguments is the same as none. `getSingleton` takes no
arguments, and `getService` builds a new object for each call.

`get` works for every kind and costs an extra lookup. A caller that knows the
kind calls the specific method, because route dispatch runs it on every unit of
work.

**A resolution of an unregistered id fails.** It throws, and it never returns an
empty value. So a documented container read is a claim that the binding exists,
and the claim is checkable.

---

## Provider registration

A **service provider** declares what it registers and nothing else. It carries
no construction logic of its own, and it never registers itself.

A provider declares one map, `publishers`, from binding key to the callback that
registers it. The build tool reads that map statically, so the map is a literal
with no conditional logic ([`PROVIDERS.md`](../../../convention/PROVIDERS.md)).

**Deferred registration is the default.** The container records which provider
publishes which id, and it runs that provider's callback on the first resolution
of that id. A provider whose services nobody resolves never runs.

The container tracks this through a second canonical surface, separate from the
operations above because it is about providers rather than about resolving an id:
`register` records a provider's publishers, `isDeferred` answers whether an id is
registered and not yet published, `isPublished` answers whether its callback has
run, or whether code bound the id directly, and `publish` runs it. `publish` does nothing for an id that is published already.
It fails for any other id that has no publisher, in the container or in its parent, so a
wrong id shows where it is used. A publisher comes from a provider or from imported data. A child runs a publisher of its parent in the child, so the
parent does not change. Every port declares each of these operations.

Each of the four is public for a reason:

- **`register`**, because a service provider is outside the container.
- **`isDeferred` and `isPublished`**, because a child asks its parent, and in some languages a child
  cannot read the state of its parent.
- **`publish`**, because a worker prepares a service in the parent before the first request.

**A binding made outside a provider is invisible to the build tool.** The tool
reads the provider tree, so a direct registration cannot reach the generated
cache. An application that registers directly works without the cache and breaks
with it. See [`projects/sindri`](../../sindri/README.md).

---

## The child container

A persistent runtime keeps one process alive across many units of work, so state
accumulates. A **child container** gives each unit of work its own scope over one
shared parent.

The invariant: a child reads everything the parent holds, and the parent never
sees anything the child registers. So one unit of work cannot leak a service into
the next.

Resolution order is the child first, then the parent, except for an alias that
only the parent declares (see below). A singleton the child resolves caches in
the child, not the parent, even when the parent holds the binding. That is what
keeps the parent clean, and it means the same unbuilt binding is built again for
each unit of work.

An alias resolves in the container that declares it. A child lookup of an alias
that only the parent declares goes to the parent. The parent answers it as it
answers any caller, so a shared service resolves one time. On this path the
parent can run a publisher and cache a singleton in its own maps. Nothing that
the child registers reaches the parent.

The target of that alias is the first id in the alias chain that the parent can
answer, or the last id when the parent can answer none. The parent can answer an
id when it holds a singleton binding, an instance, a service, or a publisher it
has not run for that id. The child resolves that target itself only in these cases:

- The parent has a singleton binding for the target and has not built it, and
  the child also has a singleton binding for the target.
- The parent has a publisher for the target and has not run it, and the child
  also has a publisher for the target.

The kind of child decides when the child has such a binding or publisher:

- A child that receives a copy of the data of the parent has the singleton
  bindings and the publishers in that copy, but not the factories. It also has
  its own registrations.
- A child of the default kind that receives no copy has only its own
  registrations.
- A native variant, which shares the maps of the parent, always has the binding
  or the publisher that the parent has.

These cases keep one unit of work from building the target two times, one time
in the parent and one time in the child. Every other target resolves in the
parent. When the child shadows such a target with its own instance or binding,
the alias and the target give different objects in the child.

---

## Failure modes

The component declares a throwable for each failure a caller can provoke:

- an alias chain that returns to itself
- a resolution of an id that nothing registered, or a publish of an id that has no publisher and is not published
- a publisher that cannot be called, which `register` reports
- arguments that `get` or `getAliased` receives for a singleton

The naming rule and the hierarchy are in
[`THROWABLES.md`](../../../convention/THROWABLES.md).

---

## Permitted variation

| Variation                        | Reason                                               |
| -------------------------------- | ---------------------------------------------------- |
| the binding key type             | a language names a class natively or it does not     |
| a `Constant` subcomponent        | only a port whose keys are strings needs one         |
| a provider-method marker segment | reading attributes is optional                       |
| the child container's backing    | a port may offer a native variant beside the default |

Nothing else varies. A port that omits a canonical operation has a gap, not a
deviation.
