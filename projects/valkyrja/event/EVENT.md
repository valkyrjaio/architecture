# Event

The Event component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike. The protos in
[`projects/gleipnir/event`](../../gleipnir/event/EventDispatcherContract.gleipnir) define the shape of each contract that every port has.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

The component dispatches an event to the listeners registered for it. An event
says something happened. A listener does the work that the event causes, and the
code that dispatches the event does not know what that work is.

The component has **no middleware pipeline**. It resolves no route, so it has no
stage to run middleware at. The pipeline belongs to the protocol components
([`LIFECYCLE.md`](../../../convention/LIFECYCLE.md)).

---

## Hierarchy

| Subcomponent | Holds                                                                               |
| ------------ | ----------------------------------------------------------------------------------- |
| `Dispatcher` | the dispatcher, the one entry point a caller uses                                   |
| `Collection` | the listener collection, keyed by event id                                          |
| `Collector`  | the readers that build listeners from an attribute, in a port that reads attributes |
| `Contract`   | the contracts an event implements to opt into a behavior                            |
| `Data`       | the listener data object, and the generated listener set                            |
| `Provider`   | the listener provider contract                                                      |
| `Throwable`  | the component's throwable contract and its exceptions                               |

A port adds `Attribute` when it reads attributes, and `Constant` when it needs string
binding keys.

---

## Structure

Every class a port builds, where it sits, and what it does.

| Class                                                        | Is                                                                                                |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| `Dispatcher/Contract/EventDispatcherContract`                | the component contract: dispatch an event                                                         |
| `Dispatcher/EventDispatcher`                                 | the dispatcher                                                                                    |
| `Collection/Contract/ListenerCollectionContract`             | the surface for adding and asking after listeners                                                 |
| `Collection/ListenerCollection`                              | the listeners, by event                                                                           |
| `Collector/Contract/ListenerCollectorContract`               | the surface for finding the listeners that an attribute declares, in a port that reads attributes |
| `Collector/<Marker>ListenerCollector`                        | the collector, in a port that reads attributes                                                    |
| `Contract/EventContract`                                     | the event that gives its own id, in a port that erases its types                                  |
| `Contract/ArgumentsCapableEventContract`                     | the event that carries its own arguments                                                          |
| `Contract/DispatchCollectableEventContract`                  | the event that collects what its listeners return                                                 |
| `Contract/StoppableEventContract`                            | the event that a listener can stop                                                                |
| `Data/Contract/ListenerContract`                             | one listener's declaration                                                                        |
| `Data/Contract/EventDataContract`                            | the contract of the generated listeners                                                           |
| `Data/Listener`                                              | a listener's declaration                                                                          |
| `Data/EventData`                                             | the generated listeners a cached run loads                                                        |
| `Marker/Listener`                                            | the listener attribute, in a port that reads attributes                                           |
| `Marker/ListenerHandler`                                     | the handler attribute, in a port that reads attributes                                            |
| `Provider/Contract/ListenerProviderContract`                 | the contract a provider of listeners implements                                                   |
| `Provider/EventComponentProvider`                            | the component aggregator                                                                          |
| `Provider/EventServiceProvider`                              | the component's own bindings                                                                      |
| `Throwable/Contract/EventThrowable`                          | the component's throwable contract                                                                |
| `Throwable/Exception/Abstract/EventInvalidArgumentException` | the caller's-failure base                                                                         |
| `Throwable/Exception/Abstract/EventRuntimeException`         | the run-time-failure base                                                                         |
| `Throwable/Exception/EventInvalidEventException`             | raised for an event the dispatcher cannot take                                                    |

**The collection and the collector are separate.** The collection holds
listeners and answers which apply to an event. The collector finds the ones that an
attribute declares, and puts them in the collection. A port that reads attributes has
both, because the cached run loads the collection without running a collector. A port that
reads none has only the collection.

**A listener's declaration is data.** `Data/Listener` says what to call for which
event, and the dispatcher reads it. A port stores declarations rather than
closures, so the build tool writes them into `Data/EventData` and a cached run
reads them back.

**An event opts into a behavior through a contract, and each of these contracts is
optional.** An event implements `ArgumentsCapableEventContract` where it carries
arguments its listeners take, `DispatchCollectableEventContract` where the caller
wants what the listeners returned, and `StoppableEventContract` where a listener can stop it. An event that implements none of these contracts is a plain event.

### Order

| In                          | The order is                                            |
| --------------------------- | ------------------------------------------------------- |
| the dispatcher's operations | dispatch, then the forms that narrow what is dispatched |
| the collection's operations | add, then ask, then remove                              |
| the event contracts         | arguments, then collectable, then stoppable             |
| the throwables              | the contract, the bases, then the concrete ones by name |

---

## The event id

A listener is registered against an **event id**, and the id is what the
collection is keyed by. The id names one event type.

**The id's type follows the language**, the same way a binding key does
([`CONTAINER_BINDINGS.md`](../../../convention/CONTAINER_BINDINGS.md)): a language with
a first-class reference to a type keys by that reference, and a language without
one keys by a string.

How the id is derived is the component's one real asymmetry, and the language
decides it:

| Where the id comes from      | So an event                                       |
| ---------------------------- | ------------------------------------------------- |
| the language's type identity | needs no method, and any object dispatches        |
| a method on the event        | implements `EventContract` and returns its own id |

A language that keeps its types at run time and can name one cheaply derives the
id itself. A language that erases its types, or that pays an import to name one,
cannot. Those languages declare `EventContract` with one method that returns the
id, and an event implements it.

This is the same trade that
[`CONTAINER_BINDINGS.md`](../../../convention/CONTAINER_BINDINGS.md) makes for a
binding key, and it is accepted for the same reason: the alternative is an event
name that has to be globally unique in every port.

Warning: the id is shared vocabulary. Two components must not register a listener
under the same id for different events.

---

## Using it

### Define an event

An event is a plain object the application owns. It carries the data the
listeners need, as typed properties with a reader for each one. It extends no
framework class.

A port whose language cannot derive the event id from the type implements the
event contract and returns the id. Every other port needs nothing.

### Dispatch it

Dispatch the event object when you hold one. Dispatch by **id** when you do not,
and the dispatcher resolves the event from the container — so dispatching by id
is a claim that the id is a registered binding
([`CONTAINER.md`](../container/CONTAINER.md)).

Use the `IfHasListeners` form to skip **the listeners**, not the event. It
resolves the event first and checks the collection second, so the event is built
either way and only the dispatch is skipped. The plain form takes an event the
caller already holds, so there is nothing left for it to skip.

**Dispatch returns the event.** A listener may change it, so the caller reads the
result from the object the dispatch returned rather than the one it passed in.

### Write a listener

A listener's handler receives the container and a map. The event is in the map
under a known key, and the handler resolves whatever else it needs from the
container ([`HANDLERS.md`](../../../convention/HANDLERS.md)).

### Pass data from the call site

A dispatch by id has no event object to carry the caller's data. An event that
needs it implements the arguments-capable contract, which declares one method
that receives the call site's arguments. The dispatcher calls it after it
resolves the event and before it invokes any listener. The event stores them as
typed properties and exposes a reader for each.

### Collect what listeners return

**The dispatcher discards a handler's return value by default.** An event that
needs the values implements the dispatch-collectable contract, which declares one
method to receive each value and one to read them all back.

The dispatcher passes every handler's return value, in invocation order,
including the empty value from a handler that returns nothing. This is the shape
for a pipeline where each listener contributes one part of a result.

### Stop the remaining listeners

An event that may be stopped implements `StoppableEventContract`. The dispatcher
checks after **every** listener, so a stopped event runs no further listener. A dispatcher
whose language has a standard interface for this accepts that interface too.

### Register the listeners

Declare a **listener provider** and list it in the application's config. The
provider declares its listeners as a literal list. In a port that reads attributes, it can
also list the classes to scan
([`PROVIDERS.md`](../../../convention/PROVIDERS.md)).

A listener may also be added to or removed from the collection at run time. The
collection is not frozen once the application boots.

---

## Canonical operations

Every port declares these on the dispatcher, with no addition and no omission.

| Operation                    | Does                                               |
| ---------------------------- | -------------------------------------------------- |
| `dispatch`                   | dispatch an event to its listeners                 |
| `dispatchIfHasListeners`     | dispatch only when a listener is registered        |
| `dispatchById`               | dispatch by event id, and resolve the event itself |
| `dispatchByIdIfHasListeners` | the same, and only when a listener is registered   |
| `dispatchListeners`          | invoke a given set of listeners                    |
| `dispatchListener`           | invoke one listener                                |

`dispatch` returns the event. A listener receives the event and may change it, so
the caller reads the result from the returned object.

`dispatchById` resolves the event **from the container**, so dispatching by id is
a claim that the id is a registered binding.

---

## What a listener is

A listener is a data object, not a class to subclass. It holds these things, and
each one has a reader and a `with` form that returns a copy:

- the **event id** it listens for
- its own **name**, unique within the collection
- its **handler**, the typed callable the dispatcher invokes

The handler signature is in [`HANDLERS.md`](../../../convention/HANDLERS.md). A
listener's handler is the one handler whose second parameter is a map rather than
a route, because a listener has no route.

---

## The collection

**The collection holds a function that returns each listener, not the listener.**
Reading a key runs that function, so an application pays only for the listeners
it dispatches. The function is not memoized — each read runs it again. The route
collections in [`HTTP.md`](../http/HTTP.md) and the other protocols hold their routes the
same way, for the same reason.

An operation has two forms when it asks after, replaces or removes listeners, or reads
the listeners of an event. The bare form takes the listener or the event itself. The
form with a `ById` suffix takes the name of the listener or the id of the event. An add
takes the listener, which holds both.

The collection answers whether a listener is registered, adds and removes one, reports
every listener for an event, replaces the whole set for an event, and exports and
imports its own data for the cache.

A listener may be added and removed at run time. The collection is not frozen
once the application boots.

---

## Event behaviors a port must support

An event opts into a behavior by implementing a contract. Each one is optional,
and an event that implements none still dispatches.

| Behavior             | Means                                                       |
| -------------------- | ----------------------------------------------------------- |
| stoppable            | a listener can stop the remaining listeners from running    |
| arguments capable    | the dispatcher passes the caller's arguments into the event |
| dispatch collectable | the event records what each listener returned               |

**Stop means stop.** The dispatcher checks after every listener, so a stopped
event runs no further listener.

---

## Listener registration

A **listener provider** declares its listeners, the same way a service provider
declares its bindings ([`PROVIDERS.md`](../../../convention/PROVIDERS.md)). It declares
them in these ways:

- a literal list of listeners, which the build tool reads statically
- a list of classes to scan, in a port that reads attributes

Every port must support the literal list. No port has to read attributes
([`PORT_PARITY.md`](../../../convention/PORT_PARITY.md#attributes-are-not-part-of-the-baseline)).

---

## Permitted variation

| Variation                        | Reason                                                     |
| -------------------------------- | ---------------------------------------------------------- |
| whether an event declares its id | the language can or cannot name a type cheaply             |
| the event id's type              | a type reference where the language has one, else a string |
| a `Collector` subcomponent       | only a port that reads attributes needs one                |
| an `Attribute` subcomponent      | reading attributes is optional                             |
| a standard stoppable interface   | a dispatcher accepts its language's standard one too       |

Nothing else varies. The dispatcher surface is the same in every port.
