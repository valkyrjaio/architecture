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

- **`Valkyrja\PhpUnit\Abstract\ValkyrjaTestCase` is the shared base case.** `valkyrja/ci-phpunit`
  holds it.
- **Each repository defines its own base case**, `tests/Tests/Abstract/<Repo>TestCase.php`. The
  framework names its own `TestCase`, because `valkyrja/ci-phpunit` holds `ValkyrjaTestCase`.
- **`ServiceProviderTestCase` tests a service provider.** It supplies a container with an
  application stub and a config. Set `protected static string $provider`, and assert that each
  entry of `publishers()` registers the expected singleton.

## Fixtures

A fixture is a reusable, production-shaped double in `tests/Tests/Fixtures/`. It is named
`*Fixture`, and never `*Test`. A fixture that is an enum, a trait or a contract keeps the name of
its kind (`*Enum`, `*Trait`, `*Contract`).

## Recipes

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
- **An entry worker.** Each `<Protocol>\Application\Entry\<Runtime>` worker of Http, Grpc and Queue
  must reach 100% line and branch coverage. `run()` wraps the call that no test can make in a small
  overridable seam, and `@codeCoverageIgnore` marks the seam. A subclass in `Tests\Fixtures`
  overrides the seams, and it drives the loop, its branches and the failure paths.

  | Runtime    | The call in the seam                   |
  | ---------- | -------------------------------------- |
  | FrankenPHP | `frankenphp_handle_request()`          |
  | OpenSwoole | `$server->start()`                     |
  | RoadRunner | `Worker::create()` and `waitRequest()` |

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

`GAPS=1` lists every file below 100% branch coverage, ranked by the number of missing branches.
Compare the list with the one of your base branch, and account for each file that your change
added. The command runs the suite as parallel shards, one for each component, so it is faster than
the serial `phpunit-path-coverage`.

### Read the numbers from the right report

**Never read branches or paths from the output of `phpcov merge`.** Xdebug builds
one branch map for a function that ran, and another for a function that did not. The merge combines two incompatible maps, so it invents
branches that nothing can execute. A file at 100% in its own shard then reads as a file with gaps.

The report of `phpunit-path-coverage-parallel` does not use the merged branches. It computes each
branch again from the shard files, and it identifies a branch by its line range. The line range is
the same in both maps, so the branch numbers are exact.

That report holds no paths. A path is a sequence of block ids, and line ranges cannot replace those
ids, because two different paths through the same lines would become one. Read paths from the shard
that owns the file:

```bash
composer phpunit-path-coverage-shard Http
```

### A guard that is always true reads 100%

Xdebug counts the blocks that execution enters, and not the edges that it takes. An `if` whose
condition can never be false still runs the entry, the body and the code after the `if`. Each block
is covered, so the function reports full branch coverage. Only **path** coverage shows the edge that
nothing takes, and no gate checks the paths.

So `GAPS=1` never lists a guard that is always true. A file that is not in the list can still hold
code that nothing reaches. A dead part of a condition does appear, because it forms a block that
nothing enters. One invariant can produce both shapes:

| Dead code                                       | Branches                           | Paths |
| ----------------------------------------------- | ---------------------------------- | ----- |
| A clause of a condition that no input reaches   | 8/9, and `GAPS=1` lists it         | —     |
| An `if` whose condition is true for every input | 3/3, and `GAPS=1` does not list it | 1/2   |

No script reports the branches and the paths of one function. Read them from a `--coverage-php`
dump:

```php
$cov = require 'coverage.cov';
$fn  = $cov['codeCoverage']->functionCoverage()[$file][$function];
// $fn->branches and $fn->paths; an entry is hit when ->hit !== []
```

### Close a gap

**Close a gap with a test.** When no test can reach a branch, change the source, and do not excuse
the branch:

- Fold the last arm of an exhaustive `match` into `default`.
- Wrap a system call that a test cannot make in an overridable seam.
- Delete a condition that is provably dead.

**Do not use a subclass that changes `protected` state to reach a state that the public API cannot
produce.** That test locks in
behavior that the public API cannot produce. It fails when someone deletes the dead condition, so it
protects code that no caller can reach.

**A false gap is usually a builtin function without an import.** Import each builtin function with
`use function`. An unqualified call inside a namespace compiles
to a lookup at run time: PHP looks for `Ns\strpos` first, and then for `\strpos`. Xdebug reports the
edge to `Ns\strpos` as uncovered, and the lookup also multiplies the number of paths. The import
resolves the function when PHP compiles the file, so the false gap disappears. The rules of
`valkyrja/ci-phpcsfixer` do this, through `native_function_invocation` and
`global_namespace_import`.

Some code is unreachable, or Xdebug loses its hits. Handle each case, and do not excuse it:

- **An exhaustive `match` over an enum without a `default`.** PHP compiles in a throw of
  `UnhandledMatchError` that no input reaches. Fold the last arm into `default`.
- **A call that a test cannot make.** One example is a system call that a test
  replaces with a function of the same name in the namespace. The coverage needs a qualified name,
  and a qualified name breaks the replacement. Another example is a call that ends the process.
  - Wrap the call in a `protected` seam. Override the seam in a fixture of `Tests\Fixtures` for the
    assertions on the behavior, as `ResponseSendRecorderFixture` does.
  - Add one test that makes the real call, so that it covers the body of the seam.
  - Put `@codeCoverageIgnore` on the body of the seam only where no test can make the real call. That
    is `exit()`, and a call to a server runtime or a broker that the test process does not have.
- **A conditional inside a trait.** Xdebug keeps one entry for each method of the _trait_, so every
  class that uses the trait shares the entry. The load order of the classes then decides whose hits
  survive. Move the branch into a support class, and let the trait delegate to it, as
  `Trait\Arrayable` does with `Support\Enumerable`.

### Lines and branches that PHP reports as uncovered

- **The closing `];` of an array after `??`** has no opcode, so it stays uncovered also when the default applies. Extract the
  array into a constant of a collection class, as `OrkaReplacementCollection::CORE` does.
- **An example file**, `*.example.php`, duplicates a class that the application owns. Exclude it in `<source>`:
  `<exclude><directory suffix=".example.php">…/src</directory></exclude>`.
- **A guard that static analysis needs**, such as `!isset($x[0])` after a count of one, gets a unit test that passes a
  synthetic argument to the public method. Delete a guard that no analysis needs.
- **A `mixed` value of `getAttribute()`** makes Psalm report `MixedAssignment`. Put the call behind a helper with a declared
  return type, such as `getOriginalName(Node $node): ?Name`, or behind an interface that declares the `mixed` return.
