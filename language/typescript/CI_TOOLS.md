# CI tools in the TypeScript port

[`CI_TOOLS.md`](../../convention/CI_TOOLS.md) says what the gate of every port must check, and it
compares the tools of the ports. This document names the tools of the TypeScript port, and it says why the
port has each one, how to run it, and how to configure it.

---

## Run a tool

Each tool runs from its own `.github/ci/<tool>/`. The root `package.json` has a script for each one
(`cd .github/ci/<tool> && npm run …`), and it has the exact names.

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

**Prettier formats `parity.json` with the parser `json-stringify`.** The default parser joins
a short list on one line, and [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md#the-manifest)
requires one component on each line. This parser writes each list of the file that way:

```js
overrides: [{ files: 'parity.json', options: { parser: 'json-stringify' } }],
```

## Why these tools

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

## Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the
limits: 25 lines, and a complexity of 10.

**ESLint** counts the signature and the closing brace. Set `max` to 27, and set `skipBlankLines` and
`skipComments`. A signature on several lines makes the check stricter. Set `complexity` to 10,
because its default is 20.

## The gate

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate, not a subset:

`npm run typescript` → `npm run eslint` (then `eslint-check`), which also runs the
taxonomy rules → `npm run prettier` (then `prettier-check`) → Semgrep → Knip →
`npm run vitest-coverage`.
