# AGENTS.md — TypeScript (Layer 2)

Per-language guide for the **TypeScript** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file only records the
TypeScript **deltas**. The documents in `component/` and `convention/` are the
reference; build from those.

---

## Read before you start

| Before you                            | Read                                             |
| ------------------------------------- | ------------------------------------------------ |
| write a test, or close a coverage gap | [`TESTING.md`](TESTING.md)                       |
| add a provider, a route or a listener | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |
| write or change a decorator           | [`DECORATORS.md`](DECORATORS.md)                 |

---

## Layout & naming

- **New repos** are scaffolded from the **`project-template-ts`** repo — the
  source of truth for repo/file/class structure (canonical rule: §3.9).
- **Package scope:** `@valkyrjaio/*` (`@valkyrjaio/valkyrja`,
  `@valkyrjaio/sindri`, `@valkyrjaio/application`). Imports include the `.ts`
  extension, e.g.
  `import { Container } from '@valkyrjaio/valkyrja/Container/Manager/Container.ts'`.
- **Source:** `src/Valkyrja/<Module>/…` (PascalCase dirs mirroring PHP). Files:
  contracts `Contract/*Contract.ts`, abstract bases `Abstract/*.ts`, concrete
  exceptions `Exception/*.ts`, constants `Constant/*.ts`, data `Data/*.ts`,
  enums `Enum/*.ts`.
- Every file starts with the license header. `tsconfig` is **strict** (target
  ES2023, NodeNext) with `noUncheckedIndexedAccess`, `noImplicitOverride`,
  `exactOptionalPropertyTypes`. `lib` names `ESNext.Decorators`, which the
  decorators need. `experimentalDecorators` stays off.
- **Style:** contracts are `interface` (never `type` aliases); shared behavior in
  an `abstract class` implementing the contract; concrete classes extend it.
  Overridable steps follow
  [`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md).
  Binding keys are `static readonly` string constants (no `::class` equivalent);
  provider lists hold **constructed providers** (`ComponentProviderContract[]`),
  which `sindri` reads as construction expressions through the compiler API.

### Exceptions

The root is the contract `ThrowableContract`, an `interface` that extends the native
`Error`. The abstract bases implement the root, and each base extends `Error`:
`ValkyrjaRuntimeException` and `ValkyrjaInvalidArgumentException`. The abstract
`Component*` categoricals extend the bases. A concrete
`Component<Specific>Exception` extends a categorical, and sets `this.name` in its
constructor. Each component also has its own contract, `<Component>Throwable`, which
extends the root.

`instanceof` cannot test for an interface, so a caller tests for the root with the
guard `ThrowableContract.instanceOf(error)`. The code shapes are in
[`README.md`](README.md#1-throwables), and the naming rules are in
[`THROWABLES.md`](../../convention/THROWABLES.md).

### Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is camelCase.

- **The in-place form is for a mutable object only.** A `string`, a `number` and a `boolean` cannot change. Use the `get`
  form for them.
- **A `with` method returns `this`**, so a subclass gets its own type back:

  ```typescript
  withPath(path: string): this;
  ```

### Overridable steps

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

---

## Structure taxonomy

The cross-language taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)) applies, with
**PascalCase directory** segments mirroring PHP: `Contract/`, `Provider/`,
`Factory/`, `Constant/`, `Attribute/`, `Exception/`, `Throwable/`, `Abstract/`,
`Enum/`, `Type/`, `Model/`, `Entity/`, `Security/`. `Attribute/` holds the
decorators.

TypeScript nuances:

- **typescript-eslint rules enforce the taxonomy.** This project writes them,
  because no ready linter checks these rules.
- **No traits** — no `Trait/` segment; share behavior via an `Abstract/` base.
- **Interfaces erase at runtime** — contracts cannot be binding keys, so use the
  string-constant keys (see Layout & naming). Name suffixes match `STRUCTURE.md`
  (`*Contract`, etc.).

---

## Tests

- **Location:** `tests/Tests/{Unit,Functional,Fixtures}`. Unit paths mirror `src/`.
- **Naming:** files are named `*.test.ts`, and never `*.spec.ts`. A double is named `*Fixture`.
- **Coverage: 100% (line and branch), never dropping.** Every code branch has a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## Build & CI tools (npm)

Each tool runs from its own `.github/ci/<tool>/`; the root `package.json` exposes
script shortcuts (`cd .github/ci/<tool> && npm run …`). Check `package.json` for
exact names.

| Role                          | Tool                                          | Command(s)                            |
| ----------------------------- | --------------------------------------------- | ------------------------------------- |
| Type checking                 | `tsc --noEmit`                                | `npm run typescript`                  |
| Static analysis               | ESLint + typescript-eslint                    | `npm run eslint` / `eslint-check`     |
| Architecture enforcement      | typescript-eslint rules                       | `npm run eslint` / `eslint-check`     |
| Limits on a method            | ESLint `max-lines-per-function`, `complexity` | `npm run eslint` / `eslint-check`     |
| Security analysis             | Semgrep                                       | (as configured)                       |
| Formatting                    | Prettier, and not Biome                       | `npm run prettier` / `prettier-check` |
| Dead code                     | Knip                                          | (as configured)                       |
| Testing                       | Vitest                                        | `npm run vitest` / `vitest-coverage`  |
| Generated cache (application) | `sindri` + Vitest                             | `npm run sindri` / `sindri-vitest`    |
| Mutation testing              | StrykerJS                                     | on a schedule, outside the gate       |

`npm run build` is not a type check. In `sindri`, the command writes the bundle of
the tool. In a `ci-*` package, the command writes the compiled output.

Prettier config: 4-space indent, single quotes, `printWidth: 120`, trailing
commas `all`.

### Why these tools

- **ESLint and Prettier** do different work, and the port needs both. Prettier does the format. ESLint with
  typescript-eslint does the lint rules, which include the rules that need type information, such as
  `no-floating-promises`.
- **Prettier, and not Biome.** Biome is faster, and one binary does the format and the basic lint rules. Biome cannot
  replicate the rules that need type information. ESLint therefore stays in either case, and Biome would only take the
  place of Prettier.
- **The architecture rules** are typescript-eslint rules that this project writes. They check the name, the directory and
  the kind of each type, and the direction of the imports.
- **Semgrep** reads one function at a time in the Community Edition.
- **Knip reports the public API of the framework as unused.** List the entry files, and let Knip read the tests too.
- **Vitest, and not Jest.** Jest is the alternative for a project that does not use Vite.

The baseline of `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true
  }
}
```

### Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the limits.

**ESLint** counts the signature and the closing brace. Set `max` to 27, and
set `skipBlankLines` and `skipComments`. A signature on several lines makes the
check stricter. Set `complexity` to 10, because its default is 20.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate, not a subset:

`npm run typescript` → `npm run eslint` (then `eslint-check`), which also runs the
taxonomy rules → `npm run prettier` (then `prettier-check`) → Semgrep → Knip →
`npm run vitest-coverage`.

### A package publishes by hand until its trusted publisher is configured

Warning: the `publish` job fails on **every** release of a package whose trusted
publisher npmjs does not hold. It is not a defect in the repository or in the
workflow, and it is not limited to the first release.

`_ts-release-npm-publish.yml` publishes with npm trusted publishing, which
authenticates through OIDC. npm attaches a trusted publisher **to a package**, and
it rejects a publish from an identity it does not hold one for. npm answers with
`404` rather than `403`, because a `403` would tell a stranger that the name
exists:

```
npm error code E404
npm error 404 Not Found - PUT https://registry.npmjs.org/@valkyrjaio%2f<package>
npm error 404  … could not be found or you do not have permission to access it
```

**Run the release workflow anyway.** The `release` job does the work that the
repository keeps: it computes the version, rewrites `package.json`, rewrites the
`*Info.ts` constants, writes `CHANGELOG.md`, and cuts the tag and the GitHub
release. Only the `publish` job fails, and it runs after all of that.

Then publish the tag by hand:

1. Check the tag out on its own, so the publish carries the released commit and
   not a branch that has moved.
2. Install the dependencies **first**, in the root and in
   `.github/ci/typescript`. The step that needs them differs by package:
   - **A `ci-*` package** compiles with `tsc` in `prepublishOnly`. `tsconfig.json`
     resolves `@types/node` through `typeRoots`, which points into
     `.github/ci/typescript/node_modules`. Without that install, `tsc` stops with
     error `TS2688`, because the type definition file for `node` is missing.
   - **`sindri`** bundles with esbuild in `prepublishOnly`, and esbuild is a root
     dependency.
   - **The framework** ships its source, so it has no `prepublishOnly`.
3. Publish. npm asks for a one-time password and opens a browser.

```bash
git worktree add .worktrees/publish --detach v26.1.0
cd .worktrees/publish
npm ci
(cd .github/ci/typescript && npm ci)
npm publish --access public --provenance=false
```

Note that a version published this way carries **no provenance**. `--provenance`
needs the OIDC token that only CI holds. The command turns provenance off, because
`publishConfig` in `package.json` can turn provenance on.

Configure the trusted publisher on npmjs, and name this repository, to stop the
failure recurring. Until a person does that, every release repeats the manual
step above. After it, each release publishes from CI, with provenance, and no
person authenticates.

Warning: a re-run of the failed job does **not** tell you whether the identity is
authorized. npm rejects a duplicate version before it checks authorization, so a
re-run against a version that already published returns
`You cannot publish over the previously published versions: <version>` whatever
the authorization state is. Read that error as "this version exists", and never
as "the identity is now authorized".

Note that provenance is not the signal either. npm signs the provenance statement
and writes it to the transparency log **before** the registry rejects the publish,
so a failed run still reports a signed statement.

---

## TypeScript-specific notes

- **Framework source shipping:** ships `.ts` source **only** — never compiled
  `.js`. Consumers compile the framework together with their own app (a loader
  such as `tsx`, or their bundler). Source must be present because the
  cache-optional runtime walks the constructed provider tree and `sindri` reads
  that same source through the compiler API; publishing `.js` alongside it would split
  those into two module graphs, so the runtime could load a different copy of a
  class than the generated data cache references.
- **`sindri` (build tool)** uses the TypeScript compiler API to generate the
  cache data classes. Dev-only; the framework has zero AST/build deps.
- **Discriminate contracts with reusable type guards, not inline `in` checks.**
  TS has no `instanceof` for interface contracts, so runtime discrimination
  (request vs response vs route, etc.) is structural. Put the check in one guard
  beside the contract: `Contract.instanceOf(value)`, or `isX(value): value is X`.
  Reuse the guard, and do not scatter `'prop' in x` checks across the dispatchers.
  One guard for each contract keeps the property in one place. A change of shape then
  updates one guard, and no call site can test a wrong property.

  Warning: the compiler accepts `in` with a property that neither contract has. A
  request has no `getPath`, so a check for `getPath` puts every request on the
  other branch. Check a property that exactly one of the two contracts declares:

  ```ts
  // Wrong: neither a request nor a response has getPath.
  if (!('getPath' in value)) return value as ResponseContract;
  ```

  ```ts
  // Right: the guard beside the contract checks what only a response has.
  if (ResponseContract.instanceOf(value)) return value;
  ```

- **Never name a class in a decorator argument — thunk it.** A decorator argument
  is evaluated at class-definition time, so `[Provider, 'method']` dereferences a
  binding that may still be initializing (circular imports, or a class naming
  itself) and throws `ReferenceError: Cannot access 'X' before initialization`.
  Always write `[() => Provider, 'method']` for a handler, and `() => Middleware`
  for a middleware. A closure captures the binding without reading the binding.
  Full rationale, rejected alternatives, and the
  Python implications: [`DECORATORS.md`](DECORATORS.md).

- **A decorator that builds a route or a listener takes one options object.**
  Each key is the name of a field of that route or listener. An absent optional
  key leaves the field to its convenience decorator, or to the default of the
  route. For example, a route with no request method answers HEAD and GET. A
  decorator that declares one field takes that value alone:

  ```ts
  @Route({ path: '/version', name: 'version', requestMethods: [RequestMethod.GET] })
  @Handler([() => HttpRouteProvider, 'versionHandler'])
  ```

- **Dynamic route regexes are stored as native anchored patterns.** Set
  `Regex.START` / `Regex.END` to `^` / `$`, with no PCRE delimiters. `Matcher`
  compiles the stored regex with `new RegExp(regex)`. A `RegExp` from a string takes no
  delimiters. The expression reads a leading or trailing `/` as a literal character, so
  a regex with delimiters never matches. One test guard covers this. `sindri` computes
  the regex of a dynamic route inside `AstHttpDataFileGenerator`, with the framework
  `Processor`. The golden snapshot of the generator therefore sits on the production
  path, and it pins the exact output of the framework. Do not add a second, end-to-end
  guard to match a port that computes the regex in a layer above its generator. Such a
  port needs the second guard, because its snapshot never sees the computation.

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`DECORATORS.md`](DECORATORS.md).
