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
| write a test, or close a coverage gap         | [`TESTING.md`](TESTING.md)                       |
| write an entry worker, or a rule of a CI tool | [`TESTING.md`](TESTING.md#recipes)               |
| add a provider, a route or a listener         | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repos** are scaffolded from the **`project-template-php`** repo — the
  source of truth for repo/file/class structure (canonical rule: §3.9).
- **Namespace:** PSR-4, with one source root and one test root for each
  repository:

  | Repository     | Source                                 | Tests                                       |
  | -------------- | -------------------------------------- | ------------------------------------------- |
  | framework      | `Valkyrja\` → `src/Valkyrja/`          | `Valkyrja\Tests\` → `tests/Tests/`          |
  | `sindri`       | `Sindri\` → `src/Sindri/`              | `Sindri\Tests\` → `tests/Tests/`            |
  | starter app    | `App\` → `app/src/App/`                | `App\Tests\` → `app/tests/Tests/`           |
  | template       | `Valkyrja\Template\` → `src/Template/` | `Valkyrja\Template\Tests\` → `tests/Tests/` |
  | CI-tool config | `Valkyrja\<Tool>\` → `src/<Tool>/`     | `Valkyrja\<Tool>\Tests\` → `tests/Tests/`   |

  `<Tool>` is `Arkitect`, `CodeSniffer`, `Fixer`, `PhpStan`, `PhpUnit`, `Psalm`
  or `Rector`.

- **Source:** `src/Valkyrja/<Module>/<SubComponent>/<Type>/<Class>.php`. Contracts
  in `Contract/` with the `Contract` suffix; shared behavior in `Abstract/`.
- **PHP version:** `>=8.4.27`. Every file starts with the license header and
  `declare(strict_types=1);`.
- **Style:** overrides marked `#[Override]`. Which classes and methods stay
  open: [`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md). A service class
  implements its contract and carries no registration code — a service provider
  registers it. A static
  `make(ContainerContract $container, array $arguments = []): static` factory is
  an optional alternative, not a house rule. The framework constructs each
  service inline in the publisher. See [`README.md`](README.md).

### Class references

Reference a class with `::class`. Never write the name of a class as a string
literal.

PHP resolves `::class` against the `use` statements of the file, so the name is
correct when the file compiles. A string literal is text. The IDE does not rename
it, PHPStan and Psalm do not check it, and PHPArkitect does not see the
dependency. A typo in a string survives every check in the gate and fails at run
time.

```php
// Wrong — a rename leaves this string behind, and no tool reports it.
$container->setSingleton('Valkyrja\Jwt\Contract\JwtContract', $container->getSingleton($default));
```

```php
// Right — the name resolves through the use statement above.
$container->setSingleton(JwtContract::class, $container->getSingleton($default));
```

The rule holds everywhere a class is named: a container binding key, a provider
list, a test data provider, and an `@var` or `@param` annotation.

A configuration format is the one exception, because NEON, YAML and JSON have no
`::class`. Warning: a class name in a config file drifts from the code without a
failure. Keep the authoritative list in PHP with `::class`, and assert that the
config matches it. `valkyrja/ci-phpstan` must do this: `Rules::getRules()` must
hold each rule as `::class`, `rules.neon` must register the same rules for
PHPStan, and a test must fail when the two disagree.

### Exceptions

`ThrowableContract` (interface) → abstract `ValkyrjaRuntimeException` /
`ValkyrjaInvalidArgumentException` → abstract `Component*` → concrete
`Component<Specific>Exception`. Each component also has its own contract,
`<Component>Throwable`, which extends `ThrowableContract`. Detail:
[`THROWABLES.md`](../../convention/THROWABLES.md).

### Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is camelCase.

- **The in-place form takes its argument by reference**, with `&`, so it can change a value of any type:

  ```php
  // Right — "parse" changes the argument; "getParsed" returns a copy.
  public function parsePath(string &$path): void

  public function getParsedPath(string $path): string
  ```

- **A `with` method returns `static`, and not `self`.** `self` is the class that declares the method, so a subclass loses
  its own type:

  ```php
  // Wrong — a subclass gets the declaring class back.
  public function withPath(string $path): self

  // Right — a subclass gets its own type back.
  public function withPath(string $path): static
  ```

- **Give the `@return static` tag on a templated contract a description.** Psalm needs the tag to infer the subtype. Rector
  deletes a plain `@return static` without a description, because its `RemoveUselessReturnTagRector` rule reads it as
  redundant. It keeps `@return static<T>`.

### Overridable steps

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) says which class is open and which step an application replaces.

A step is a `protected` method, or a static method that the class calls with `static::`.
[Static methods](../../convention/EXTENSIBILITY.md#static-methods) says why `self::` is wrong, with an example.

---

## Structure taxonomy

**PHPArkitect** must enforce the cross-language taxonomy
([`STRUCTURE.md`](../../convention/STRUCTURE.md)). Run it with
`composer phparkitect`. The rules live in the `valkyrja/ci-phparkitect` package's
`Rules` class. Segments are PascalCase namespace parts exactly as in
`STRUCTURE.md` — `Contract\`, `Provider\`,
`Factory\`, `Constant\`, `Attribute\`, `Exception\`, `Throwable\`, `Abstract\`,
`Enum\`, `Trait\`, `Type\`, `Model\`, `Entity\`, `Security\`, `Cli\Command\`.

PHP nuances:

- Base `*RuntimeException` / `*InvalidArgumentException` are `abstract` and live
  in `Abstract\`; concrete exceptions are named `*Exception` in `Exception\`.
- Attributes carry `#[Attribute]` and live in `Attribute\`; non-attributes must
  not be attributed.
- **Test traits invert the src trait rule:** in tests a trait lives in `Trait\`
  **and is named `*Trait`**, whereas a src trait's name must _not_ contain
  `Trait`.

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

### Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the limits.

**PHP CodeSniffer** allows 20 lines by default. Set `maxLinesLength` to 25. It
reports complexity as a warning up to `absoluteComplexity`, and the gate hides
warnings. Set `complexity` and `absoluteComplexity` to 10.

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
