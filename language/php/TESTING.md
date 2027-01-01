# Testing in the PHP port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the PHP port writes and runs its tests.

---

## The test tree

- **Location:** `tests/Tests/{Unit,Functional,Fixtures,Abstract}`. Unit paths mirror `src/`.
- **Naming:** a test class ends in `Test`, is `final`, and has methods `testX()`.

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

## Base cases

- **Each repository has a base case**, `tests/Tests/Abstract/<Repo>TestCase.php`. It extends
  `Valkyrja\PhpUnit\Abstract\ValkyrjaTestCase`, or `TestCase` of PHPUnit. The framework names its
  own `TestCase`, because `valkyrja/ci-phpunit` holds `ValkyrjaTestCase`.
- **`ServiceProviderTestCase` tests a service provider.** It supplies a container with an
  application stub and a config. Set `protected static string $provider`, and assert that each
  entry of `publishers()` registers the expected singleton.

## Fixtures

A fixture is a reusable, production-shaped double in `tests/Tests/Fixtures/`. It is named
`*Fixture`, and never `*Test`. A fixture that is an enum, a trait or a contract keeps the name of
its kind (`*Enum`, `*Trait`, `*Contract`).

## Recipes for the PHP tools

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
- **Entry workers** (each `<Protocol>\Application\Entry\<Runtime>` worker of
  Http, Grpc and Queue) must reach **100% line + branch** coverage. Each `run()`
  wraps its irreducible runtime call in a small overridable seam marked
  `@codeCoverageIgnore`. Such a call is `frankenphp_handle_request()` for
  FrankenPHP, `$server->start()` for OpenSwoole, and `Worker::create()` and
  `waitRequest()` for RoadRunner. A `Tests\Fixtures` subclass overrides the seams
  to drive the loop, its branches, and failure paths.

## Measure the coverage

`composer phpunit-coverage` measures the coverage, and it must report 100%. `--path-coverage` is
too slow for that script in a large suite. Where the script runs without it, the script measures
lines only, and `composer phpunit-path-coverage-parallel` measures the branches.

## Check the branches

Where `phpunit-coverage` measures lines only, a green gate says nothing about a new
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

### Close a gap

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

### Lines and branches that PHP reports as uncovered

- **The closing `];` of an array after `??`** has no opcode, so it stays uncovered also when the default applies. Extract the
  array into a constant of a collection class, as `OrkaReplacementCollection::CORE` does.
- **An example file**, `*.example.php`, duplicates a class that the application owns. Exclude it in `<source>`:
  `<exclude><directory suffix=".example.php">…/src</directory></exclude>`.
- **A guard that static analysis needs**, such as `!isset($x[0])` after a count of one, gets a unit test that passes a
  synthetic argument to the public method. Delete a guard that no analysis needs.
- **A `mixed` value of `getAttribute()`** makes Psalm report `MixedAssignment`. Put the call behind a helper with a declared
  return type, such as `getOriginalName(Node $node): ?Name`, or behind an interface that declares the `mixed` return.
