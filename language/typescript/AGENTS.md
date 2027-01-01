# AGENTS.md — TypeScript (Layer 2)

Per-language guide for the **TypeScript** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file only records the
TypeScript **deltas**. The documents in `component/` and `convention/` are the
reference; build from those.

---

## Read before you start

| Before you                                   | Read                                             |
| -------------------------------------------- | ------------------------------------------------ |
| add a class, a method or an overridable step | [`CONVENTIONS.md`](CONVENTIONS.md)               |
| write a test, or close a coverage gap        | [`TESTING.md`](TESTING.md)                       |
| change a CI tool, or read one of its errors  | [`CI_TOOLS.md`](CI_TOOLS.md)                     |
| release a package                            | [`RELEASING.md`](RELEASING.md)                   |
| add a provider, a route or a listener        | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |
| write or change a decorator                  | [`DECORATORS.md`](DECORATORS.md)                 |

---

## Layout & naming

- **New repositories:** scaffold each one from `project-template-ts`, the source of truth for the
  structure.
- **Package scope:** `@valkyrjaio/*`. An import includes the `.ts` extension.
- **Source:** `src/Valkyrja/<Module>/`, with PascalCase directories.
- **Contracts:** an `interface`, and never a `type` alias. Shared behavior lives in an
  `abstract class`.
- **Binding keys:** a `static readonly` string constant.
- **Provider lists:** they hold constructed providers, which `sindri` reads as expressions.
- **Every file** starts with the license header. `tsconfig` is strict, and `experimentalDecorators`
  stays off.
- **Detail:** [`CONVENTIONS.md`](CONVENTIONS.md).

### Exceptions

The root is the interface `ThrowableContract`, and each component has its own `<Component>Throwable`. The framework bases are abstract classes, and so are the two bases of each
component, such as `ContainerRuntimeException` and `ContainerInvalidArgumentException`. Throw a concrete
`Component<Specific>Exception` only, which extends one of the two. Set `this.name` in its constructor.

`instanceof` cannot test for an interface, so test for the root with `ThrowableContract.instanceOf(error)`.

[`README.md`](README.md#1-throwables) has the detail.

### Method names

The in-place form is for a mutable object only, so use the `get` form for a `string`, a `number` and a
`boolean`. A `with` method returns `this`.

[`CONVENTIONS.md`](CONVENTIONS.md#method-names) gives the reasons and the examples.

### Overridable steps

A step is `protected`, and one step calls another through `this`, in a static method too. A static
method that a caller passes as a bare reference loses `this`, so pass a closure. A step of an entry
point is `public`.

[`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps) has the detail.

---

## Structure taxonomy

Rules of this project for typescript-eslint enforce the taxonomy. Segments are PascalCase directories.
`Attribute/` holds the decorators, and there is no `Trait/` segment.

[`CONVENTIONS.md`](CONVENTIONS.md#structure-taxonomy) gives each segment.

---

## Tests

- **Location:** `tests/Tests/{Unit,Functional,Fixtures}`. Unit paths mirror `src/`.
- **Naming:** files are named `*.test.ts`, and never `*.spec.ts`. A double is named `*Fixture`.
- **Coverage: 100% (line and branch), never dropping.** Every code branch has a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## CI tools

Run each tool through its script in the root `package.json`. `npm run build` is not a type check. A
method has at most 25 lines and a complexity of 10. [`CI_TOOLS.md`](CI_TOOLS.md) names each tool,
and it says why the port has it.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate, not a subset:

`npm run typescript` → `npm run eslint` (then `eslint-check`), which also runs the
taxonomy rules → `npm run prettier` (then `prettier-check`) → Semgrep → Knip →
`npm run vitest-coverage`.

### Releases

The `publish` job of a release fails until npmjs holds a trusted publisher for the package. Publish the
tag by hand then ([`RELEASING.md`](RELEASING.md)).

---

## TypeScript-specific notes

- **The framework ships `.ts` source only**, and never compiled `.js`, because `sindri` reads that source. `sindri` is a
  dev-only dependency ([detail](README.md#7-build-tool--valkyrjaiosindri)).
- **Test for a contract with the guard beside it**, `Contract.instanceOf(value)`. Do not repeat an `in` check at each call site
  ([detail](README.md#a-contract-does-not-exist-at-run-time)).
- **Never name a class in a decorator argument.** Write `[() => Provider, 'method']` for a handler, and `() => Middleware` for a
  middleware ([detail](DECORATORS.md)).
- **A decorator that builds a route or a listener takes one options object** ([detail](README.md#6-decorators-and-explicit-registration)).
- **Route regexes:** native anchors, and no delimiters. One test guard is enough ([detail](README.md#10-route-regexes)).

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`DECORATORS.md`](DECORATORS.md).
