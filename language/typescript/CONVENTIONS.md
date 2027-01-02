# Conventions in the TypeScript port

The documents in [`convention/`](../../convention/) hold the rules that every port shares. This
document says how the TypeScript port writes them: where a file lives, what a method is named, how a step
stays open, and how each segment is spelled.

---

## Layout

The `project-template-ts` repository is the source of truth for the structure of a repository, a file and a class.
Scaffold each new repository from it.

- **The package scope is `@valkyrjaio/*`** (`@valkyrjaio/valkyrja`, `@valkyrjaio/sindri`,
  `@valkyrjaio/application`).
- **An import includes the `.ts` extension**, such as
  `import { Container } from '@valkyrjaio/valkyrja/Container/Manager/Container.ts'`.
- **The source is in `src/Valkyrja/<Module>/`.** The directories are PascalCase, as in PHP.
- **Every file starts with the license header.**

| Kind                 | Path                    |
| -------------------- | ----------------------- |
| a contract           | `Contract/*Contract.ts` |
| an abstract base     | `Abstract/*.ts`         |
| a concrete exception | `Exception/*.ts`        |
| a constant           | `Constant/*.ts`         |
| a data object        | `Data/*.ts`             |
| an enum              | `Enum/*.ts`             |

### Unique provider names

The generated cache imports the providers of many components by their simple names at the top of one file. Two named
imports of the same simple name do not compile there, and a tool that keeps one of them calls the wrong provider. So a
provider has a name that is unique in the framework.
[`PROVIDERS.md`](../../convention/PROVIDERS.md#the-forcing-function) gives the rule.

### The compiler

`tsconfig` is **strict**. Its target is ES2023, and its module setting is NodeNext. It also sets
`noUncheckedIndexedAccess`, `noImplicitOverride` and `exactOptionalPropertyTypes`. `lib` names
`ESNext.Decorators`, which the decorators need. `experimentalDecorators` stays off.

### Classes

- **A contract is an `interface`**, and never a `type` alias.
- **Shared behavior lives in an `abstract class`** that implements the contract. A concrete class
  extends it.
- **An override inherits its doc comment** with `@inheritdoc`.
- **A binding key is a `static readonly` string constant**, because TypeScript has no equivalent of
  `::class`.
- **A provider list holds constructed providers** (`ComponentProviderContract[]`). `sindri` reads
  them as construction expressions, through the compiler API.

## Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is camelCase.

- **The in-place form is for a mutable object only.** A `string`, a `number` and a `boolean` cannot change. Use the `get`
  form for them.
- **A `with` method returns `this`**, so a subclass gets its own type back:

  ```typescript
  withPath(path: string): this;
  ```

- **The stream of an HTTP message has the byte methods.** A `string` holds characters and not bytes, so
  the contract adds them ([`HTTP.md`](../../projects/valkyrja/http/HTTP.md#the-stream)):

  ```typescript
  getBytes(): Uint8Array;

  writeBytes(bytes: Uint8Array): number;
  ```

## Overridable steps

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) says which class is open and which step an application replaces.

`protected` and `private` exist at compile time only. A step calls another step
through `this`, in a static method too. A static method that the caller passes
as a bare reference loses `this`, so pass a closure instead.

```ts
// Wrong — run() loses its class, and its first step throws a TypeError.
process.nextTick(OrdersApp.run, config);
```

```ts
// Right — the closure keeps the class.
process.nextTick(() => OrdersApp.run(config));
```

## Structure taxonomy

Rules for typescript-eslint enforce the shared taxonomy
([`STRUCTURE.md`](../../convention/STRUCTURE.md)). This project writes them, because no ready linter
checks these rules.

A segment is a **PascalCase directory**, as in PHP: `Contract/`, `Provider/`, `Factory/`,
`Constant/`, `Attribute/`, `Exception/`, `Throwable/`, `Abstract/`, `Enum/`, `Type/`, `Model/`,
`Entity/`, `Security/`. `Attribute/` holds the decorators. The suffix of a name is the one of
`STRUCTURE.md`, such as `*Contract`.

- **TypeScript has no trait**, so there is no `Trait/` segment. Share behavior through a base in
  `Abstract/`.
- **An interface does not exist at run time**, so a contract cannot be a binding key. Use the string
  constants instead ([Classes](#classes)).
