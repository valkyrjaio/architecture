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
| `Data`       | the publishers that the build tool generates               |
| `Collection` | the publishers of every provider                           |
| `Provider`   | the service provider contract, and the component providers |
| `Throwable`  | the component's throwable contract and its exceptions      |

A port adds `Constant` when it needs a binding-key constants file; a language that names
a class natively needs none. A port that reads attributes may also add a segment for the
marker that declares a provider method. The binding-key rule is in
[`CONTAINER_BINDINGS.md`](../../../convention/CONTAINER_BINDINGS.md).

---

## Structure

Every class a port builds, where it sits, and what it does.

| Class                                                             | Is                                                |
| ----------------------------------------------------------------- | ------------------------------------------------- |
| `Manager/Contract/ContainerContract`                              | the component contract a caller resolves through  |
| `Collection/Contract/ProviderCollectionContract`                  | the publishers of every provider                  |
| `Manager/Container`                                               | the container                                     |
| `Manager/ChildContainer`                                          | a container scoped to one unit of work            |
| `Collection/ProviderCollection`                                   | the collection of a container                     |
| `Collection/ChildProviderCollection`                              | the collection of a child container               |
| `Data/Contract/ContainerDataContract`                             | the contract of the generated publishers          |
| `Data/ContainerData`                                              | the generated publishers a cached run loads       |
| `Provider/Contract/ServiceProviderContract`                       | the contract every service provider implements    |
| `Provider/ContainerComponentProvider`                             | the component aggregator                          |
| `Provider/ContainerServiceProvider`                               | the component's own bindings                      |
| `Throwable/Contract/ContainerThrowable`                           | the component's throwable contract                |
| `Throwable/Exception/Abstract/ContainerInvalidArgumentException`  | the caller's-failure base                         |
| `Throwable/Exception/Abstract/ContainerRuntimeException`          | the run-time-failure base                         |
| `Throwable/Exception/ContainerCyclicAliasException`               | raised for an alias chain that returns to itself  |
| `Throwable/Exception/ContainerInvalidPublisherException`          | raised for a publisher that cannot be called      |
| `Throwable/Exception/ContainerInvalidReferenceException`          | raised for a service id nothing registered        |
| `Throwable/Exception/ContainerInvalidSingletonArgumentsException` | raised for arguments that a singleton cannot take |

**The container and the providers are two objects.** `ContainerContract` holds the services, and
`ProviderCollectionContract` holds the publishers of the providers, as a router and its route
collection are two objects. The implementation of the container takes the collection in its
constructor. Only `publish` takes a container, and it gives that container to the publisher.

**Each container has a collection of its own.** The collection records which publishers ran, and that is true for one
container only. A child container gets a child collection, which starts as a clone of the collection of the parent.

### Order

| In                        | The order is                                                                                             |
| ------------------------- | -------------------------------------------------------------------------------------------------------- |
| the contract's operations | register, resolve, then inspect                                                                          |
| within register           | the singleton, the service, the alias                                                                    |
| within resolve            | the one for each kind, then the any-kind one                                                             |
| within inspect            | `has`, the singleton, the service, the alias                                                             |
| within the collection     | `getData`, `setFromData`, `register`, `has`, `getPublisher`, `isDeferred`, `isPublished`, then `publish` |
| the throwables            | the contract, the bases, then the concrete ones by name                                                  |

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

**Registration is deferred by default.** The provider collection stores the map, and the container asks it to run the
callback for an id on the **first resolution of that id**, through any resolve
operation. A provider whose services nobody resolves never runs.

So the cost of a provider an application does not use is the storage of its map,
and nothing else.

**A publisher registers a singleton or a service under its own id.** It runs at most once for each container, so `getSingleton` and `getService` fail for an id whose publisher
registers neither.

### Export and import

`getData` of the collection exports the publishers, and `setFromData` replaces them. An import is how
a generated data class replaces the provider walk
([`DATA_CACHE.md`](../../../convention/DATA_CACHE.md)). The data holds publishers alone, because the
build tool reads only providers. The container itself has no export and no import.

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
| `getServiceFactory`   | report the factory of an id, or nothing       |
| `isAlias`             | is this id an alias                           |
| `getAliasedId`        | report the id an alias names                  |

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

**Deferred registration is the default.** The provider collection records which
provider publishes which id, and that provider's callback runs on the first
resolution of that id. A provider whose services nobody resolves never runs.

The provider collection tracks this. Every port declares each of its operations:

| Operation      | Answers                                            |
| -------------- | -------------------------------------------------- |
| `getData`      | export the publishers                              |
| `setFromData`  | replace every publisher, and forget which ones ran |
| `register`     | record the publishers of a provider                |
| `has`          | has an id a publisher                              |
| `getPublisher` | report the publisher of an id, or nothing          |
| `isDeferred`   | has an id a publisher that did not run             |
| `isPublished`  | did the publisher of an id run                     |
| `publish`      | run the publisher of an id for a container         |

An id is published when its publisher ran without a failure. A container looks first at the singletons and the
services that it has, and then asks its collection. A child also counts the singletons and the services of its parent. So a service that code registers directly is never replaced by
a publisher, and its id does not count as published. An alias does not count as a service, so the publisher of an
aliased id still runs.

`publish` does nothing for an id that is published, or that has a singleton or a service in the container. It fails for any
other id that has no publisher, so a wrong id shows where it is used. Code that cannot know whether an id has a
publisher asks `has` first. A worker calls `publish` to prepare a service in the parent before the first request.

**A child collection is a clone.** It starts with every publisher of the parent, and with the record of which ones ran. So an id that the boot published in the parent is published in the child too. A publisher that runs for the child, and a provider that the child
registers, change nothing in the parent.

**A binding made outside a provider is invisible to the build tool.** The tool
reads the provider tree, so a direct registration cannot reach the generated
cache. An application that registers directly works without the cache and breaks
with it. See [`projects/sindri`](../../sindri/README.md).

---

## The child container

A persistent runtime keeps one process alive across many units of work, so state
accumulates. A **child container** gives each unit of work its own scope over one
shared parent.

**The boot fills the parent, and then the parent is frozen.** The boot publishes each service that every unit
of work shares, and after that no resolution in a child changes the parent. So one unit of work cannot leak a
service into the next, and units of work that run at the same time only read the parent.

A child resolves every id itself, in this order:

1. An object that the child has built.
2. A factory that the child has.
3. An object that the parent has built. Every child shares it.
4. A factory of the parent, or a publisher. It receives the child, and the child keeps the singleton that it builds.

So an object or a factory that the child has always wins. A factory of the child also decides whether the id is a singleton. An
alias or a publisher of the child does not replace a singleton or a service of the parent. `getService` builds a new object for
each call, so it takes only the factories, the one of the child first. The child reads a factory of the parent with
`getServiceFactory`, because the parent would give the factory itself. That runs no publisher in the parent.

An alias follows the same rule. The child reads the aliases of the parent, and resolves the target itself. So an alias of a singleton and the singleton itself give the same object in one unit of work.

A service that the boot did not build is therefore built once for each unit of work. To share one object, resolve it in
the parent before the first unit of work.

Warning: an object that the parent built keeps the parent when it stores its container. What such an object resolves later is
resolved in the parent, and stays there. So build in the parent only an object that resolves nothing after its
construction.

Code that registers in the parent after the boot changes what every later unit of work gets. The container does not
prevent it, so a worker finishes the parent before it takes work.

---

## Failure modes

The component declares a throwable for each failure a caller can provoke:

- an alias chain that returns to itself
- a resolution of an id that nothing registered, or a publish of an id that has no publisher, and no singleton and no service in the container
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
