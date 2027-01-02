# The contracts project and its proto

**Gleipnir** is the project that holds the contracts of every component. This document says what belongs in Gleipnir, where
each contract lives, and how a proto defines it. [`CONTRACTS.md`](CONTRACTS.md) says what a contract is.

---

## What belongs in Gleipnir

- each contract
- each enum that a contract names
- each throwable that a contract method raises, with the Valkyrja types that the throwable extends

**Nothing in Gleipnir names an implementation or an outside package.** A contract that needs a data object names the contract
of that data object. An implementation can also satisfy an outside contract, such as PSR-11 in PHP. So another author can
implement Gleipnir alone.

A throwable is the one concrete class in Gleipnir, because a caller catches it by its type.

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

**Each component has one proto, `component/<name>/contracts.json`.** The proto is the definition of the shape: the names, the
order, the arguments, the results and the throwables. The component document holds the behavior and the reasons, and it does
not repeat a signature. [Container](../component/container/contracts.json) is the example.

A protocol has one proto for each subcomponent, `component/<name>/<subcomponent>/contracts.json`. Its own
`component/<name>/contracts.json` holds what belongs to the whole protocol.

| Key          | Holds                                                                        |
| ------------ | ---------------------------------------------------------------------------- |
| `component`  | the name of the component                                                    |
| `namespace`  | the path below Gleipnir, one entry for each level                            |
| `functions`  | each callable that a contract takes or returns                               |
| `contracts`  | each contract: what it `extends`, its `properties` and its `methods`         |
| `enums`      | each enum: its `cases`, each with its value if it has one, and its `methods` |
| `throwables` | each throwable: what it `is`, `extends` and `implements`, and its `methods`  |

A throwable `is` a `contract`, `abstract` or `concrete`. A concrete one states what its constructor `takes`. A cause is
always optional, so the proto does not list it.

A method states its `name`, its type parameters in `types`, what it `takes`, what it `returns`, and what it `throws`:

```json
{
  "name": "getService",
  "types": ["T: object"],
  "takes": ["id: id<T>", "arguments: arguments = empty"],
  "returns": "T",
  "throws": ["ContainerInvalidReferenceException"]
}
```

- **The order of the proto is the order of the code,** for the methods and for the arguments.
- **A method without `throws` never fails on purpose.** An error that application code raises inside a callback passes
  through, and the proto does not list it.
- **A method lists a throwable when any implementation can reasonably raise it,** and not only the implementation that
  Valkyrja ships.
- **A proto or an entry without one of the keys leaves it out.**
- **A contract can have type parameters too,** in its own `types`.

### The types

| In the proto                              | Means                                                                  |
| ----------------------------------------- | ---------------------------------------------------------------------- |
| `bool`, `string`, `int`, `float`, `bytes` | the plain value                                                        |
| `object`, `any`                           | any object, and any value                                              |
| `list<T>`, `map<K, V>`                    | an ordered list, and a map                                             |
| `T \| none`                               | a value that can be absent                                             |
| `id`, `id<T>`                             | the binding key of a service, and of a service of type `T`             |
| `arguments`                               | the arguments that a caller passes to a factory                        |
| `self`                                    | the contract itself, for a chained call                                |
| `void`                                    | no result                                                              |
| `name: T = value`                         | the caller can leave the argument out. `empty` is an empty list or map |
| `...name: T`                              | the last argument, which the caller can repeat                         |
| `RouteContract`                           | a type of this proto                                                   |
| `Http/Message/HeaderContract`             | a type of another proto, with its path below Gleipnir                  |

### How a language spells it

| In the proto | PHP                             | Java                     | TypeScript           | Go                       | Python           |
| ------------ | ------------------------------- | ------------------------ | -------------------- | ------------------------ | ---------------- |
| `types`      | `@template`                     | a type parameter         | a type parameter     | none, the type is `any`  | a type parameter |
| `functions`  | `callable(…)` in the annotation | a functional interface   | a function type      | a named function type    | `Callable[…]`    |
| `id<T>`      | `class-string<T>`               | `Class<T>`               | `string`             | `string`                 | `str`            |
| `arguments`  | `array`                         | `Map<String, Object>`    | `unknown[]`          | `[]any`                  | `list[Any]`      |
| `T \| none`  | `T\|null`                       | `@Nullable T`            | `T \| undefined`     | `(T, bool)`              | `T \| None`      |
| `self`       | `static`                        | the contract             | `this`               | the contract             | `Self`           |
| `= value`    | a default value                 | a second method          | an optional argument | the argument is required | a default value  |
| `throws`     | `@throws`                       | `@throws` in the Javadoc | `@throws`            | a returned `error`       | `Raises:`        |

- **In Go, a method that returns `self` and can fail returns only the `error`,** because a pair of results cannot be chained.
- [`METHOD_NAMING.md`](METHOD_NAMING.md) gives the case of a method name in each language.
- [`THROWABLES.md`](THROWABLES.md) gives the suffix of a throwable in each language.

Nothing else differs. A method that the proto does not hold is a deviation, and a missing one is a gap.
