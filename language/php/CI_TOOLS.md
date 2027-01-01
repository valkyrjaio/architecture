# CI tools in the PHP port

[`CI_TOOLS.md`](../../convention/CI_TOOLS.md) says what the gate of every port must check, and it
compares the tools of the ports. This document names the tools of the PHP port, and it says why the
port has each one, how to run it, and how to configure it.

---

## Run a tool

Each tool is isolated in `.github/ci/<tool>/`, with its own `composer.json`. Its binaries are in
`.github/ci/<tool>/vendor/bin/`. **Always run a tool through the script in the root `composer.json`**,
and read the exact names there.

| Role                                | Tool            | Command(s)                                         |
| ----------------------------------- | --------------- | -------------------------------------------------- |
| Architecture enforcement            | PHPArkitect     | `composer phparkitect`                             |
| Static analysis                     | PHPStan         | `composer phpstan`                                 |
| Static analysis + taint + dead code | Psalm           | `composer psalm` (`psalm-no-cache`, `psalm-stats`) |
| Code standards + limits on a method | PHP CodeSniffer | `composer phpcodesniffer`                          |
| Formatting                          | PHP-CS-Fixer    | `composer phpcsfixer` then `phpcsfixer-check`      |
| Automated migration                 | Rector          | `composer rector` / `rector-check`                 |
| Testing                             | PHPUnit         | `composer phpunit` / `phpunit-coverage`            |
| Branch coverage (`valkyrja`)        | PHPUnit         | `composer phpunit-path-coverage-parallel`          |
| Mutation testing                    | Infection       | `composer infection`, on a schedule, not the gate  |

## Why these tools

- **PHPStan and Psalm** do the same work in part, and the port needs both. PHPStan is stronger on the inference of types.
  Psalm also does the taint analysis, and it finds dead code (`findUnusedCode`).
- **Psalm reports the public API of the framework as unused.** Mark the API with `@psalm-api`, and let Psalm read the tests
  too.
- **Psalm must infer a type for every expression.** The Psalm check must count the expressions without
  an inferred type, and it must fail when the count is not zero.
- **PHPArkitect** checks the name, the namespace and the kind of each class, and the direction of the dependencies.
- **Rector** does the upgrades of the PHP version, and it removes a deprecated use.

## Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the
limits: 25 lines, and a complexity of 10.

**PHP CodeSniffer** allows 20 lines by default. Set `maxLinesLength` to 25. It reports complexity as
a warning up to `absoluteComplexity`, and the gate hides warnings. Set `complexity` and
`absoluteComplexity` to 10.

## The gate

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate, not a subset:

`phparkitect` → `phpstan` → `psalm` → `phpcodesniffer` → `phpcsfixer` then
`phpcsfixer-check` → `rector-check` → `phpunit-coverage`.

CI also checks the trailing newline, the Markdown and the copyright header of
each file. In the starter app, run `composer sindri-generate` and then
`composer sindri-phpunit-coverage` also. CI runs the end-to-end tests of each
server runtime there.

If a `composer.json` changed: `composer validate --strict` (root) or
`composer validate --no-check-publish` (others).
