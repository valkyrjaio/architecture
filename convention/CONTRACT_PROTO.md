# The contracts project and its proto

**Gleipnir** is the project that holds the contracts of every component. This document says what belongs in Gleipnir, where
each contract lives, and how a proto defines it. [`CONTRACTS.md`](CONTRACTS.md) says what a contract is.

---

## What belongs in Gleipnir

- each contract
- each enum that a contract names, and each enum that such an enum uses
- each function and each named type that a contract names, such as a service factory and a service id
- each throwable that a contract method raises, with the types that the throwable extends, and the factory that computes its
  trace code

**Nothing in Gleipnir names an implementation or an outside package.** A contract that needs a data object names the contract
of that data object. An implementation can also satisfy an outside contract, such as PSR-11 in PHP. So another author can
implement Gleipnir alone.

The throwables and their trace code factory are the only classes in Gleipnir. A caller catches a throwable by its type, so the
type belongs to the contract.

A throwable that no contract method raises stays with its implementation.

---

## Where a contract lives

Every language repository holds the projects side by side. PHP and TypeScript spell it like this:

```
src/
├── Gleipnir
├── Valkyrja
├── Mimir
├── Heimdall
└── Bragi
```

Each language puts the projects where its guide puts a source root. Go has no `src` directory, so `gleipnir/` sits at the
root of the repository.

**The path of a contract is the project, the component and the name.** No folder states the kind, because every type in
Gleipnir belongs to the contracts.

**A protocol keeps its subcomponents.** Http, Cli, Grpc, Queue and Bifrost add one level, and the contracts are flat inside
it. Each subcomponent can then become a package of its own. A type that belongs to the whole protocol, such as
`HttpThrowable`, lives in the component itself.

**All contracts move to Gleipnir together, when every component has a proto,** because the protos name each other's types.
Until then, a contract stays in the `Contract` segment, and the component documents, the language guides and the binding keys
name that place. The move changes them all.

**A name is unique in its folder.** When two contracts of one folder would share a name, the more specific one takes the name of
its parent as a prefix.

| Contract            | Path                                   |
| ------------------- | -------------------------------------- |
| `ContainerContract` | `Gleipnir/Container/ContainerContract` |
| `HeaderContract`    | `Gleipnir/Http/Message/HeaderContract` |
| `RouteContract`     | `Gleipnir/Http/Routing/RouteContract`  |
| `HttpThrowable`     | `Gleipnir/Http/HttpThrowable`          |

Each language spells the path as it spells a namespace:

| Language   | `HeaderContract` of the Http messages                                  |
| ---------- | ---------------------------------------------------------------------- |
| PHP        | `Gleipnir\Http\Message\HeaderContract`                                 |
| Java       | `io.gleipnir.http.message.HeaderContract`                              |
| TypeScript | `Gleipnir/Http/Message/HeaderContract.ts`                              |
| Go         | package `gleipnir/http/message`, type `HeaderContract`                 |
| Python     | module `gleipnir.http.message.header_contract`, class `HeaderContract` |

---

## The proto

**Each type in Gleipnir has one proto: a contract, an enum, an exception, a function or a type.** The proto is a text file that a
person can read without knowing any of our languages. It defines the names, the order, the arguments, the results and the
throwables. It also holds the one description of each method, and every language copies that description into its own doc
comment.

The proto of a contract lives at the path of the contract, in `projects/gleipnir/`, and it ends in `.gleipnir`:
`projects/gleipnir/container/ContainerContract.gleipnir`. The component document holds the behavior and the reasons, and it
does not repeat a signature. [Container](../projects/gleipnir/container/ContainerContract.gleipnir) is the example.

```text
Gleipnir.Container

import Gleipnir.Container.ContainerDataContract
import Gleipnir.Container.ContainerInvalidReferenceException
import Gleipnir.Container.ServiceId

contract ContainerContract
    // Get a data object that represents the container.
    public method getData() returns ContainerDataContract

    // Check whether anything is registered under an id.
    public method has(ServiceId id) returns bool

    // Get a new object of an id. The factory receives the arguments.
    public method getService(ServiceId<T> id, optional values arguments) returns T throws ContainerInvalidReferenceException, anything
```

- **The first line is the namespace.** Each type that the proto names has an `import`, so a reader sees what the contract needs.
- **When two types share a name, a proto writes the whole path of the one that lives elsewhere,** such as
  `contract ApplicationContract extends Gleipnir.Application.ApplicationContract`. Such a type has no `import`.
- **The order of the proto is the order of the code,** for the methods and for the arguments.
- **Each method has a description.** It says what the method does for the caller, and never how an implementation does it.
- **A comment above a type is for the reader of the proto.** No language copies it, because a type carries no doc comment
  ([`COMMENTS.md`](COMMENTS.md)).
- **A method or a contract that only some languages can have says so in its description,** such as a method that lists classes to
  read for attributes. No other method can be left out.
- **A method without `throws` never fails on purpose.**
- **A method lists a throwable when any implementation can reasonably raise it,** and not only the implementation that
  Valkyrja ships.
- **A function that runs application code says `throws anything`,** because the application decides what it raises. A service
  factory, a publisher and a handler ([`HANDLERS.md`](HANDLERS.md)) are such functions. Each method that runs one says
  `anything` too, after the throwables that it raises itself.

### The other types

```text
// A callable that a contract takes or returns.
function ServiceFactory<T>(ContainerContract container, values arguments) returns T throws anything

// A name for a plain value that means one thing. The description says what, and how a language can spell it.
type ServiceId<T> is string

enum StatusCode is int
    case OK = 200
    case NOT_FOUND = 404

    // Check whether the code reports an error.
    public method isError() returns bool

    // Get every code that reports an error. Only an enum can have a static method.
    public static method getErrors() returns list of StatusCode

// A case without a value has only its name.
enum DeliveryState
    case WAITING
    case DONE

// The contract of every exception of the component.
contract ContainerThrowable extends ThrowableContract

// The base of a group of exceptions. Nobody throws it.
abstract exception ContainerRuntimeException extends ValkyrjaRuntimeException implements ContainerThrowable

exception ContainerInvalidReferenceException extends ContainerInvalidArgumentException
    public constructor(ServiceId id)

contract ConfigContract
    // The namespace of the application.
    public property string namespace

    // Whether a run writes nothing. The caller can set it.
    public writable property bool isSilent

// A contract can extend another one, and it can have a type parameter. `is` limits the type.
contract StoreContract<T is UserContract> extends ReaderContract
    // Get a user, with the deleted ones if the caller asks for them.
    public method get(string name, optional bool withDeleted is false) returns T or nothing
```

**An exception can have methods,** which come after its constructor, such as the status code that the exception carries.

**A proto says `exception` in every language,** also where the language says `Error`. An `abstract exception` is the base of a
group, and nobody throws it. [`THROWABLES.md`](THROWABLES.md#abstract-enforcement) gives the reason. A name that ends in
`Throwable` is a `contract`, because it marks a group of exceptions and nobody constructs it.

A property is a value that the caller can only read, unless the proto says `writable property`. A cause is always an optional argument of a throwable, so the proto does not
list it. [`THROWABLE.md`](../projects/valkyrja/throwable/THROWABLE.md) defines the trace code factory,
which moves to `Gleipnir/Throwable` with the contracts, and no proto lists it.

### The words

| In the proto                              | Means                                                                                                                                              |
| ----------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bool`, `string`, `int`, `float`, `bytes` | the plain value                                                                                                                                    |
| `object`, `anything`                      | any object, and any value. After `throws`, any throwable                                                                                           |
| `list of X`, `map of X to Y`              | an ordered list, and a map                                                                                                                         |
| `sequence of X`                           | values that a caller reads one after the other, where a read can wait for the next value                                                           |
| `X or nothing`                            | a value that can be absent                                                                                                                         |
| `X or Y`                                  | one of the two, such as a request or a response, or a value or a text                                                                              |
| `throwable`                               | any value that the language can throw                                                                                                              |
| `returns nothing`                         | no result                                                                                                                                          |
| `returns itself`                          | the same object, which the method changed, for a chained call                                                                                      |
| `returns a copy`                          | a changed copy, and the original stays as it is                                                                                                    |
| `optional X name`                         | the caller can leave the argument out, and it is then empty. Only for a list, a map and `values`, also when `or` joins one of them to another type |
| `optional X name is value`                | the caller can leave the argument out, and it then has this value, such as `optional string or nothing name is nothing`                            |
| `many X name`                             | the last argument, which the caller can repeat                                                                                                     |
| `values`                                  | the arguments that a caller passes to a factory                                                                                                    |
| `<T>`, `T`                                | any type, and the same one in the whole signature. A type or one method can declare it. `<T is X>` limits it to `X`                                |

### How a language spells it

| In the proto        | PHP                             | Java                                                                         | TypeScript                                             | Go                                                                         | Python           |
| ------------------- | ------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------- | ---------------- |
| `<T>`               | `@template`                     | a type parameter                                                             | a type parameter                                       | none, the type is `any`                                                    | a type parameter |
| `function`          | `callable(…)` in the annotation | a functional interface                                                       | a function type                                        | a named function type                                                      | `Callable[…]`    |
| `ServiceId<T>`      | `class-string<T>`               | `Class<T>`                                                                   | `string`                                               | `string`                                                                   | `str`            |
| `values`            | `array`                         | `Map<String, Object>`                                                        | `unknown[]`                                            | `[]any`                                                                    | `list[Any]`      |
| `X or nothing`      | `X\|null`                       | `@Nullable X`                                                                | `X \| undefined`                                       | `(X, bool)`                                                                | `X \| None`      |
| `X or Y`            | `X\|Y`                          | an interface that both extend, or `Object` when one of them is a plain value | `X \| Y`                                               | an interface that both satisfy, or `any` when one of them is a plain value | `X \| Y`         |
| `throwable`         | `Throwable`                     | `Throwable`                                                                  | `Error`                                                | `error`                                                                    | `BaseException`  |
| `sequence of X`     | `iterable`                      | `Iterable<X>`                                                                | an iterable, or an asynchronous one where a read waits | an iterator                                                                | `Iterable[X]`    |
| `returns itself`    | `static`                        | the contract                                                                 | `this`                                                 | the contract                                                               | `Self`           |
| `returns a copy`    | `static`                        | the contract                                                                 | `this`                                                 | the contract                                                               | `Self`           |
| `property`          | a property with `get`           | a method                                                                     | a `readonly` property                                  | a method                                                                   | a property       |
| `writable property` | a property with `get` and `set` | two methods                                                                  | a property                                             | two methods                                                                | a property       |
| `optional`          | a default value                 | a second method                                                              | an optional argument                                   | the argument is required                                                   | a default value  |
| `throws`            | `@throws`                       | `@throws` in the Javadoc                                                     | `@throws`                                              | a returned `error`                                                         | `Raises:`        |

- **In Go, a method that can fail returns the `error` beside its result.** A method that returns itself returns only the
  `error`, because the caller holds the object already.
- Each language uses its own form of an argument that repeats.
- `or` can join more than two types, such as `string or bytes or nothing`, and the value has one of them.
- After `list of` and `map of X to`, a type with `or` is the type of each value, so `list of string or bytes` holds texts and bytes. Between `map of`
  and `to`, it is the type of each key.
- An argument keeps its name from the proto. A language that reserves the name, or that has a type of this name, uses another one.
- [`METHOD_NAMING.md`](METHOD_NAMING.md) gives the case of a method name in each language.
- [`THROWABLES.md`](THROWABLES.md) gives the suffix of a throwable in each language.

Nothing else differs. A method that the proto does not hold is a deviation, and a missing one is a gap.
