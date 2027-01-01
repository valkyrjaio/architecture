# AGENTS.md — PHP (Layer 2)

Per-language guide for the **PHP** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file only records the PHP
**deltas**.

PHP is not the reference. The documents in `component/` and `convention/` are.
When PHP and a document disagree, PHP is the defect. A behavior that PHP had
first is not right for that reason.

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

- **Location:** `tests/Tests/{Unit,Functional,Fixtures,Abstract}`. Unit paths
  mirror `src/`.
- **Naming:** test classes end in `Test.php`, are `final`, methods `testX()`.
- **Base cases:** `Valkyrja\PhpUnit\Abstract\ValkyrjaTestCase`; providers via
  `ServiceProviderTestCase`, which supplies a container with an
  application stub and a config (set `protected static string $provider`, assert each
  `publishers()` entry registers the expected singleton). Each repo also defines
  `tests/Tests/Abstract/<Repo>TestCase.php`. The framework names its own
  `TestCase`, because `valkyrja/ci-phpunit` holds `ValkyrjaTestCase`.
- **Fixtures:** reusable, production-shaped doubles in `tests/Tests/Fixtures/…`,
  named `*Fixture` — never `*Test`. A fixture that is itself an enum, trait, or
  contract keeps that type's naming (`*Enum` / `*Trait` / `*Contract`).
- **Coverage: 100% (line and branch), never dropping** — every code branch has a
  test — via `composer phpunit-coverage`. `--path-coverage` is too slow for that
  script in a large suite. Where the script runs without it, the script measures
  lines only, and `composer phpunit-path-coverage-parallel` measures the
  branches. Check them before calling work done (see the CI tools section).
  Recipes & gotchas:
  [`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md).

### Anatomy of a test tree

```
src/<Namespace>/…                # production code (PSR-4: Vendor\Namespace\ → src/Namespace/)
tests/
  bootstrap.php                  # requires the autoloader of the root
  Tests/                         # Vendor\Tests\ → tests/Tests/, through autoload-dev
    Abstract/<Repo>TestCase.php  # the base test case of the repository
    Unit/…
    Functional/…
    Fixtures/…
.github/ci/phpunit/
  bootstrap.php                  # loads the autoloader of the tool, and then tests/bootstrap.php
  phpunit.xml.dist               # the bootstrap, the test suite, and what counts as source
```

The `<testsuite>` matches `suffix="Test.php"`, and the `<source>` block defines what counts toward the coverage.

### Recipes for the PHP tools

- **A CI-tool config repo.** Call `Rules::getConfig(…)`, and assert its type and its top-level settings. Then lock the rule
  set with one `assertSame($expected, $config->getRules())`. The literal is stable, because `Config::getRules()` of
  PHP-CS-Fixer returns the array as the caller passed it, and expands no rule set.
- **An expression of PHPArkitect.** Build a `ClassDescription` through `ClassDescriptionBuilder`. Test `describe()`, and
  test `evaluate()` with a match and without one.
- **A Rector rule.** Extend `Rector\Testing\PHPUnit\AbstractRectorTestCase`. `provideData()` yields the files of a directory
  through `yieldFilesFromDirectory(…)`, and `provideConfigFilePath()` names a config that registers only the rule under test.
  - **The fixtures and the config of a rule live outside `tests/Tests/`**, in `tests/Fixture/<RuleName>/*.php.inc` and in
    `tests/config/<RuleName>/`, because Rector reads them as data and no autoloader loads them.
  - A fixture holds the input, a line with `-----`, and the expected output. Leave out the separator when the rule changes
    nothing.
  - Add a fixture for each reachable branch: each change, and each guard that keeps the code. Use valid PHP only, so a
    duplicate import name is not a fixture.
  - Cover `getRuleDefinition()`, `getNodeTypes()` and each guard that no fixture reaches with a unit test. Construct the rule,
    and call `refactor()` with synthetic nodes of PhpParser.
  - Exclude the fixtures from PHP CodeSniffer with `<exclude-pattern>*/tests/Fixture/*</exclude-pattern>`, because a fixture
    breaks the standard on purpose.

### Coverage gaps of PHP

- **The closing `];` of an array after `??`** has no opcode, so it stays uncovered also when the default applies. Extract the
  array into a constant of a collection class, as `OrkaReplacementCollection::CORE` does.
- **An example file**, `*.example.php`, duplicates a class that the application owns. Exclude it in `<source>`:
  `<exclude><directory suffix=".example.php">…/src</directory></exclude>`.
- **A guard that static analysis needs**, such as `!isset($x[0])` after a count of one, gets a unit test that passes a
  synthetic argument to the public method. Delete a guard that no analysis needs.
- **A `mixed` value of `getAttribute()`** makes Psalm report `MixedAssignment`. Put the call behind a helper with a declared
  return type, such as `getOriginalName(Node $node): ?Name`, or behind an interface that declares the `mixed` return.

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

A `phpunit-coverage` script with `--path-coverage` reports branches. A script
without it measures lines only, and a green gate then says nothing about a new
uncovered branch. **Check the branches yourself once the work is complete**:

```bash
GAPS=1 composer phpunit-path-coverage-parallel
```

`GAPS=1` lists every file below 100% branch coverage, ranked by branches
missing. Compare against the same command on your base branch and account for
any file your change added to the list. This runs the suite as parallel
per-component shards, which is faster than the serial `phpunit-path-coverage`.

**Never read branches or paths from the output of `phpcov merge`.** Xdebug builds
a different branch map for a function depending on whether it ran. So that merge
unions two incompatible maps, and it invents branches nothing can execute. A file
at 100% in its own shard then reads as a file with gaps.

The report of `phpunit-path-coverage-parallel` does not use the merged branches.
It recomputes each branch from the shard files and keys the branch by its line
range. The line range is the same in both maps, so the branch numbers are exact.
A path is a sequence of block ids, and line ranges cannot replace those ids. Two
different paths through the same lines would become one. So the report holds no
paths. Read paths from the shard that owns the file:

```bash
composer phpunit-path-coverage-shard Http
```

**Branch coverage counts blocks entered, not edges taken — so an always-true
guard reads 100%.** Xdebug marks a _basic block_ covered when execution enters
it. An `if` whose condition can never be false still runs entry → body →
after-if, so every block is hit and the function reports full branch coverage;
the never-taken edge is only visible in **path** coverage, which nothing gates.
`GAPS=1` therefore never lists an always-true guard, and a file's absence from
that list is not evidence its code is all reachable. A dead _sub-expression_
does show up, because it forms a block nothing enters. One invariant can produce
both shapes:

| Dead code                                       | Branches                    | Paths |
| ----------------------------------------------- | --------------------------- | ----- |
| A clause of a condition that no input reaches   | 8/9 — listed by `GAPS=1`    | —     |
| An `if` whose condition is true for every input | 3/3 — invisible to `GAPS=1` | 1/2   |

Per-function branch and path counts, which no script reports, come from a
`--coverage-php` dump:

```php
$cov = require 'coverage.cov';
$fn  = $cov['codeCoverage']->functionCoverage()[$file][$function];
// $fn->branches and $fn->paths; an entry is hit when ->hit !== []
```

A genuine gap is closed by a test. A branch that no test can reach is closed by
**changing the source**, not by excusing it — fold an exhaustive `match`'s last
arm into `default`, wrap an irreducible syscall in an overridable seam, delete a
condition that is provably dead. Reaching an otherwise-unreachable state by
subclassing to poke at `protected` state is _excusing_ it: it locks in semantics
the public API cannot produce. The test then fails when someone deletes the dead
condition, so the test protects code that no caller can reach.

**A phantom uncovered branch is usually namespace function resolution.** An
unqualified builtin call inside a namespace compiles to a runtime lookup — does
`Ns\strpos` exist, else fall back to `\strpos` — and Xdebug counts the
never-taken namespace-local edge as uncovered, which also multiplies the path
count. Importing the function with `use function` resolves it at compile time and
the phantom disappears. The rules of `valkyrja/ci-phpcsfixer` do this, through
`native_function_invocation` and `global_namespace_import`.

Some categories are genuinely unreachable, and each is handled rather than
excused:

- **An exhaustive `match` over an enum with no `default`.** PHP compiles in an
  `UnhandledMatchError` throw that no input reaches. Fold the last arm into
  `default`.
- **A call a test cannot make.** A syscall intercepted by namespace-function
  shadowing, where qualifying it for coverage breaks the shadow, and a call that
  ends the process. Wrap each in a `protected` seam, override the seam in a
  `Tests\Fixtures` fixture for the behavior assertions, and add one real-call
  test to cover the seam body. `ResponseSendRecorderFixture` is the pattern.
  `@codeCoverageIgnore` goes on the seam body only where no real call is possible
  at all. That is `exit()`, and a call to a server runtime or a broker that the
  test process does not have.
- **A conditional inside a trait.** Xdebug keys one function entry per trait
  method by the _trait_, so every using class shares it and class load order
  decides whose hits survive. Move the branch into a support class the trait
  delegates to — `Trait\Arrayable` to `Support\Enumerable` is the pattern.

---

## PHP-specific notes

- **`sindri` (build tool)** holds `nikic/php-parser` and all code generation.
  `sindri` generates each cache file, and the framework must hold no cache
  generation command. `sindri` is a dev-only dependency; the framework has zero
  AST deps.
- **A CI-tool config repo** (`ci/*`) that holds a rule set must have a test that
  asserts the full rule set is configured exactly as expected (`assertSame` lock
  on `getRules()`), plus branch tests for any custom expressions/rules. See
  [Recipes for the PHP tools](#recipes-for-the-php-tools).
- **Entry workers** (each `<Protocol>\Application\Entry\<Runtime>` worker of
  Http, Grpc and Queue) must reach **100% line + branch** coverage. Each `run()`
  wraps its irreducible runtime call in a small overridable seam marked
  `@codeCoverageIgnore`. Such a call is `frankenphp_handle_request()` for
  FrankenPHP, `$server->start()` for OpenSwoole, and `Worker::create()` and
  `waitRequest()` for RoadRunner. A `Tests\Fixtures` subclass overrides the seams
  to drive the loop, its branches, and failure paths.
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
