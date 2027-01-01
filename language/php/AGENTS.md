# AGENTS.md — PHP (Layer 2)

Per-language guide for the **PHP** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file only records the PHP
**deltas**.

PHP is not the reference. The documents in `component/` and `convention/` are.
When PHP and a document disagree, PHP is the defect. A behavior that PHP had
first is not right for that reason.

---

## Read before you start

| Before you                                    | Read                                             |
| --------------------------------------------- | ------------------------------------------------ |
| add a class, a method or an overridable step  | [`CONVENTIONS.md`](CONVENTIONS.md)               |
| write a test, or close a coverage gap         | [`TESTING.md`](TESTING.md)                       |
| write an entry worker, or a rule of a CI tool | [`TESTING.md`](TESTING.md#recipes)               |
| add a provider, a route or a listener         | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repositories:** scaffold each one from `project-template-php`, the source of truth for the
  structure.
- **Namespace:** `Valkyrja\` → `src/Valkyrja/`, and `Valkyrja\Tests\` → `tests/Tests/`. The
  other repositories have their own roots.
- **Path:** `src/Valkyrja/<Module>/<SubComponent>/<Type>/<Class>.php`.
- **PHP version:** `>=8.4.27`. Every file starts with the license header and
  `declare(strict_types=1);`.
- **Overrides:** `#[Override]`, and `@inheritDoc` for the doc comment.
- **Class references:** write `::class`, and never a string. No tool reports a string that is wrong.
- **Registration:** a service provider registers a service. The service class holds no such code.
- **Detail:** [`CONVENTIONS.md`](CONVENTIONS.md).

### Exceptions

`ThrowableContract` (interface) → abstract `ValkyrjaRuntimeException` /
`ValkyrjaInvalidArgumentException` → abstract `Component*` → concrete
`Component<Specific>Exception`. Each component also has its own contract,
`<Component>Throwable`, which extends `ThrowableContract`. Detail:
[`THROWABLES.md`](../../convention/THROWABLES.md).

### Method names

The in-place form takes `&`. A `with` method returns `static`, and not `self`. Give `@return static`
on a templated contract a description, because Rector deletes the plain tag.

[`CONVENTIONS.md`](CONVENTIONS.md#method-names) gives the reasons and the examples.

### Overridable steps

A step is a `protected` method, or a static method that the class calls with `static::`.
A step of an entry point is `public`.

[`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps) has the detail.

---

## Structure taxonomy

PHPArkitect must enforce the taxonomy (`composer phparkitect`). Segments are PascalCase, as in `STRUCTURE.md`. In
the tests a trait is named `*Trait`, and in the source its name must not contain `Trait`.

[`CONVENTIONS.md`](CONVENTIONS.md#structure-taxonomy) gives each segment.

---

## Tests

- **Location:** `tests/Tests/{Unit,Functional,Fixtures,Abstract}`. Unit paths mirror `src/`.
- **Naming:** a test class ends in `Test`, is `final`, and has methods `testX()`. A double is
  named `*Fixture`, and never `*Test`. An enum, a trait or a contract keeps the name of its kind.
- **Base cases:** `<Repo>TestCase` of the repository (`TestCase` in the framework), and
  `ServiceProviderTestCase` for a provider. `ValkyrjaTestCase` is the shared one.
- **Coverage: 100% (line and branch), never dropping.** Every code branch has a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## CI tools & how to run them

Every tool is isolated under `.github/ci/<tool>/` with its own `composer.json`;
binaries live at `.github/ci/<tool>/vendor/bin/`. **Always drive them through the
root `composer.json` script shortcuts** — check that file first for exact names.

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

### Why these tools

- **PHPStan and Psalm** do the same work in part, and the port needs both. PHPStan is stronger on the inference of types.
  Psalm also does the taint analysis, and it finds dead code (`findUnusedCode`).
- **Psalm reports the public API of the framework as unused.** Mark the API with `@psalm-api`, and let Psalm read the tests
  too.
- **Psalm must infer 100% of the types.**
- **PHPArkitect** checks the name, the namespace and the kind of each class, and the direction of the dependencies.
- **Rector** does the upgrades of the PHP version, and it removes a deprecated use.

### CI gate (run before done)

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

### Check branch coverage before done

Where `composer phpunit-coverage` runs without `--path-coverage`, it measures lines only. So
check the branches yourself once the work is complete. The command lists each file below 100%.
Compare the list with the one of your base branch, and account for each file that your change
added:

```bash
GAPS=1 composer phpunit-path-coverage-parallel
```

- **Never read branches or paths from the output of `phpcov merge`.** It invents branches that
  nothing can execute.
- **The list never shows a guard that is always true**, so a file that is not in the list can
  still hold dead code.

[`TESTING.md`](TESTING.md#check-the-branches) gives the reasons, and it says how to close a gap.

---

## PHP-specific notes

- **`sindri` (build tool)** holds `nikic/php-parser` and all code generation.
  `sindri` generates each cache file, and the framework must hold no cache
  generation command. `sindri` is a dev-only dependency; the framework has zero
  AST deps.
- **Dynamic route regexes keep their PCRE delimiters — never "fix" them away.**
  `Regex::START` / `Regex::END` are `/^` and `$/`, so a cached route regex reads
  `/^\/users\/(?<id>[0-9]+)$/`. That framing is **required**: `Matcher` calls
  `preg_match($regex, $path)`, and PCRE takes a delimited pattern — hand it a
  bare `^…$` and it errors ("Delimiter must not be alphanumeric, backslash, or
  NUL") rather than simply failing to match.
  [`HTTP.md`](../../component/http/HTTP.md#permitted-variation) permits a port
  whose engine takes no delimiters to store the bare pattern. PHP differs from
  such a port by necessity, not by neglect. Working across
  ports, do not strip PHP's delimiters to match the others, and do not carry
  PHP's delimiters into a port that cannot use them.
- **`PsrLogger` does not replace the file adapter.** `Psr\Log\LoggerInterface` writes
  nothing itself. `PsrLogger` writes a file only because the service provider gives it a
  Monolog logger with a `StreamHandler`, and Monolog is an optional package. The file
  adapter must work without a package.
  [`LOG.md`](../../component/log/LOG.md) defines that adapter.

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md).
