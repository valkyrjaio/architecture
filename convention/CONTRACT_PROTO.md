# The contracts project and its proto

**Gleipnir** is the project that holds the contracts of every component. This document says what belongs in Gleipnir, where
each contract lives, and how a proto defines it. [`CONTRACTS.md`](CONTRACTS.md) says what a contract is.

---

## What belongs in Gleipnir

- each contract
- each enum that a contract names
- each throwable that a contract method raises, with the Valkyrja types that the throwable extends

**Nothing in Gleipnir names an implementation.** A contract that needs a data object names the contract of that data object.
So another author can implement Gleipnir without Valkyrja.

A throwable that no contract method raises stays with its implementation.

---

## Where a contract lives

Every language repository holds the projects side by side:

```
src/
├── Gleipnir
├── Valkyrja
├── Mimir
├── Heimdall
└── Bragi
```

**The path of a contract is the project, the component and the name.** No folder states the kind, because every type in
Gleipnir belongs to the contracts.

**A protocol keeps its subcomponents.** Http, Cli, Grpc, Queue and Bifrost add one level, and the contracts are flat inside
it. Each subcomponent can then become a package of its own. A type that belongs to the whole protocol, such as
`HttpThrowable`, lives in the component itself.

| Contract            | Path                                   |
| ------------------- | -------------------------------------- |
| `ContainerContract` | `Gleipnir/Container/ContainerContract` |
| `HeaderContract`    | `Gleipnir/Http/Message/HeaderContract` |
| `RouteContract`     | `Gleipnir/Http/Routing/RouteContract`  |
| `HttpThrowable`     | `Gleipnir/Http/HttpThrowable`          |

Each language spells the path as it spells a namespace:

| Language   | `HeaderContract` of the Http messages                  |
| ---------- | ------------------------------------------------------ |
| PHP        | `Gleipnir\Http\Message\HeaderContract`                 |
| Java       | `io.gleipnir.http.message.HeaderContract`              |
| TypeScript | `Gleipnir/Http/Message/HeaderContract.ts`              |
| Go         | package `gleipnir/http/message`, type `HeaderContract` |
| Python     | module `gleipnir.http.message`, class `HeaderContract` |

---

## The proto

**Each component has one proto, `component/<name>/contracts.json`.** The proto is the definition of the shape: the names, the
order, the arguments, the results and the throwables. The component document holds the behavior and the reasons, and it does
not repeat a signature. [Container](../component/container/contracts.json) is the example.

A component with subcomponents has one proto for each subcomponent, `component/<name>/<subcomponent>/contracts.json`.

| Key          | Holds                                                                                                                    |
| ------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `component`  | the name of the component                                                                                                |
| `namespace`  | the path below Gleipnir, one entry for each level                                                                        |
| `functions`  | each callable that a contract takes or returns                                                                           |
| `contracts`  | each contract, with the contracts it extends and its methods                                                             |
| `enums`      | each enum, with its cases                                                                                                |
| `throwables` | each throwable, with its parent, the throwable contract it satisfies, and whether it is a contract, abstract or concrete |

A method states its `name`, what it `takes`, what it `returns`, and what it `throws`:

```json
{
  "name": "getService<T>",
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
- **A component without one of the keys leaves it out.**

### The types

| In the proto                              | Means                                                      |
| ----------------------------------------- | ---------------------------------------------------------- |
| `bool`, `string`, `int`, `float`, `bytes` | the plain value                                            |
| `list<T>`, `map<K, V>`                    | an ordered list, and a map                                 |
| `T \| none`                               | a value that can be absent                                 |
| `id`, `id<T>`                             | the binding key of a service, and of a service of type `T` |
| `arguments`                               | the arguments that a caller passes to a factory            |
| `self`                                    | the contract itself, for a chained call                    |
| `void`                                    | no result                                                  |
| `= empty`                                 | the caller can leave the argument out                      |
| any other name                            | a type of this proto, or of another proto of Gleipnir      |

### How a language spells it

| In the proto | PHP               | Java                     | TypeScript           | Go                       | Python          |
| ------------ | ----------------- | ------------------------ | -------------------- | ------------------------ | --------------- |
| `id<T>`      | `class-string<T>` | `Class<T>`               | `string`             | `string`                 | `str`           |
| `T \| none`  | `T\|null`         | `@Nullable T`            | `T \| undefined`     | `(T, bool)`              | `T \| None`     |
| `self`       | `static`          | the contract             | `this`               | the contract             | `Self`          |
| `= empty`    | a default value   | a second method          | an optional argument | the argument is required | a default value |
| `throws`     | `@throws`         | `@throws` in the Javadoc | `@throws`            | a returned `error`       | `Raises:`       |

A language changes nothing else. A method that the proto does not hold is a deviation, and a missing one is a gap.
