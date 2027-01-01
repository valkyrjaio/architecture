# Testing & Coverage Methodology

How every Valkyrja repository is tested, and how to reach **100% code coverage (line and branch)**. `language/<name>/TESTING.md`
gives the paths, the base classes and the tools of each port.

> **Porting rule:** port code **and its tests together**, not as a later pass. Mirror the test directory layout, and map the
> test framework.

---

## 1. The definition of done — coverage is per file

The 100% rule is **per file, not an aggregate**, and it binds both directions:

- **Every file you add is at 100%** — line and branch — on its own, before the
  change is done. A repo-wide percentage is not evidence: one fully untested new
  class hides inside a large, well-covered codebase and barely moves the total.
- **Every file you touch stays at 100%.** Adding a branch to an existing file
  means adding the test for it in the same change.

**A green gate is not proof of coverage.** A gate's metric and threshold are
configured per language and per repo, so a green gate can prove line coverage
and leave branch coverage per file unmeasured. Every repo runs coverage and
publishes a report. **Read the report yourself** before calling a change
done. Check the per-file numbers for the files you added or changed. A gate is
a backstop for what you missed, and the gate never defines the rule.

The only exception is an **explicitly documented** one: code that genuinely
cannot be covered (a process-exiting call, a blocking server loop) is excluded
in the coverage tool's own config, narrowly, with a comment saying why. Two
rules about exclusions: an accepted gap must be _written down_ where the tool
reads it, never merely tolerated in silence; and never lower a threshold to
accommodate a gap — a floor set to "whatever we happen to be at" legitimizes
the gap and defeats the point. Cover the code, or exclude it narrowly and say
why.

### A test cannot take its expected value from the code under test

Coverage counts the lines a test runs. Coverage does not check that the test
reports a wrong implementation. A test whose expected value comes from the code
under test runs every line. The test still passes when that code is wrong.

Write the expected value as a literal. Then name the wrong implementation the
test still passes under. When you can name a real one, the test needs a
different expected value.

```php
// The code under test.
file_put_contents($filepath, $message->getFormattedText());

// Wrong — the expected value comes from the call the code makes, so the
// assertion holds whatever getFormattedText returns.
self::assertSame($message->getFormattedText(), file_get_contents($filepath));

// Right — the literal fails when getFormattedText returns the wrong text.
self::assertSame("\e[97;42mtext\e[39;49m", file_get_contents($filepath));
```

### Cover every shape, not only every branch

Coverage counts the lines a test runs. Coverage does not count a shape no test
declares. A reader that accepts one shape and silently drops another reports
100%, line and branch, because the dropped shape never reaches the code.

An application can declare one construct several ways. A test declares each way,
and asserts the result for each way.

**Read the shapes from the public API, not from the fixtures that already
exist.** A data class with a constructor and `with*` methods has two. An
attribute and a hand-written list are two more. A route is declared as an
attribute on a controller method, as a bare construction in a provider's route
list, and as a builder chain over that construction. The example below shows the
two constructions; the attribute is a third.

```php
// Right — the fixture declares each shape, so a reader that drops one fails.
public function getRoutes(): array
{
    return [
        new Route('/bare', 'bare', [self::class, 'handler']),
        (new Route('/chained', 'chained', [self::class, 'handler']))
            ->withAddedRequestMethods(RequestMethod::POST),
    ];
}
```

**Assert the failure when a shape stays unsupported.** The tool stops on a shape that
it cannot read, and the error names the entry. A failure no test pins reads as a
defect to the next reader, and a later change that drops the shape silently passes.

```php
// Right — the test pins the failure, because the message names the entry.
$this->expectExceptionMessage('/computed');

$reader->readFile($fileWithComputedRoute);
```

The rule governs every reader and every generator in `sindri`, in every port, and
it governs a runtime collector too, because a collector reads the same shapes.

Warning: a comment written immediately before an item inside a returned list
attaches to that item in the syntax tree, and a generator emits it with the
expression. Keep per-item comments out of a fixture a generator reads.

---

## 2. Test organization

All tests of a repository live under one test root. Inside it, a fixed taxonomy separates the tests by kind. The layout is
the same in every repository and in every port:

| Kind           | Holds                                                                                                                                                                     | A test? |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| **Unit**       | The tests of one class in isolation. The path **mirrors the source path** of the class under test.                                                                        | yes     |
| **Functional** | The tests that boot the application, or that use several units together.                                                                                                  | yes     |
| **Abstract**   | The base test cases.                                                                                                                                                      | no      |
| **Fixtures**   | Reusable, production-shaped types that the tests use: doubles, providers, entities, commands, and sample attributes and enums. A directory for each concept divides them. | no      |

- A repository has only the kinds that it needs.
- **A fixture is named `*Fixture`, and never like a test.** A fixture that is an enum, a trait or a contract keeps the name of
  its kind ([`STRUCTURE.md`](STRUCTURE.md)). So the architecture check can tell a fixture from a test.
- **Go has no test root**, because the convention of Go puts a test beside its source, and only a test there can use an
  unexported name. Its fixtures still live in a `fixtures`
  package that mirrors the source tree.

| Language       | Test root                                               | Name of a test | Framework | Doubles                      | Coverage                                 |
| -------------- | ------------------------------------------------------- | -------------- | --------- | ---------------------------- | ---------------------------------------- |
| **PHP**        | `tests/Tests/`                                          | `*Test.php`    | PHPUnit   | stubs and mocks of PHPUnit   | PHPUnit with Xdebug                      |
| **Java**       | the package `<root>.tests`, such as `io.valkyrja.tests` | `*Test`        | JUnit     | Mockito                      | JaCoCo                                   |
| **Kotlin**     | the package `<root>.tests`, such as `io.valkyrja.tests` | `*Test`        | JUnit     | MockK                        | Kover                                    |
| **Go**         | none                                                    | `*_test.go`    | `go test` | fixtures                     | `go test`, which reports statements only |
| **Python**     | `tests/`                                                | `test_*.py`    | pytest    | fixtures                     | `coverage.py`                            |
| **TypeScript** | `tests/Tests/`                                          | `*.test.ts`    | Vitest    | fixtures, and `vi` of Vitest | Vitest                                   |

---

## 3. The 100% coverage goal — recipes by code shape

### Plain classes / services

Unit-test each public method. Lock the observable behavior with a strict comparison.

### Service providers

Call each publisher against a container, and assert that the container holds a service of the expected type. Cover each
branch of a publisher, such as debug mode and its opposite.

### Config / Data classes (constructors that build lists)

Construct the class, and assert the resulting structure. These are often large but have one method, so one construction
covers them.

### A repository that holds the configuration of a CI tool

**Test that the expected rules exist and are configured exactly as expected.** Build the configuration, and compare the full
rule set with one literal. A rule that someone adds, removes or changes then fails the test. Test both branches of each rule
that this project writes: a match, and no match.

### Entry / worker packages

`run()` of a worker entry is an infinite loop on a server runtime, so a unit test cannot run it as written. Every worker
entry follows this pattern:

1. **Isolate each irreducible runtime call behind its own small overridable seam.** The seam is one method that only makes
   that call, such as the one that starts the server or waits for a request. Exclude it from the coverage, because it holds
   no logic to test.
2. **Put every decision outside the seams.** The conversion of the request, the emission of the response, the folding of the
   headers and the dispatch are ordinary methods. Test them directly against synthetic input.
3. **Drive the loop from a fixture** that overrides the seams with doubles, so the branches and the failure paths of the
   worker run without a live runtime.
4. **Prove it end to end once.** A smoke test boots a real application and drives the whole path of a request, with only the
   irreducible runtime call doubled. It converts the native request, dispatches it, and emits through the native response. A
   starter application also starts the real server, makes a live HTTP request, and asserts the rendered response. Each such
   test skips where that runtime is not available.

These tests catch the defects that the shape hides, such as a worker that ignores the runtime's request and rebuilds it
from globals, or one that never writes the response back to the runtime.

---

## 4. Coverage gotchas & their fixes

| Situation                                                                     | Effect on coverage                                                    | Fix                                                                              |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| A type that holds constants only                                              | Some tools count no line, and others count the line of each constant. | Where the report counts it, test the constants.                                  |
| An example or a template file that duplicates a real class                    | never loaded, so never covered                                        | Exclude it in the configuration of the coverage tool.                            |
| A default value that the coverage tool cannot attribute to a line             | the line stays uncovered, also when the default applies               | Extract the value into a named constant.                                         |
| A defensive guard that static analysis needs and that real input cannot reach | uncovered with normal input                                           | Build the degenerate state directly in a unit test. Do **not** delete the guard. |

---

## 5. CI gate to run on every change

Run the full gate of the port from the root of the repository. [`CI_TOOLS.md`](CI_TOOLS.md) gives the roles, and "CI gate" in
`language/<name>/AGENTS.md` gives the commands. Run the formatter, and then the check of the
format. When the formatter changes a file, run the other checks again.

---

## 6. Mental model for ports

When porting a module to another language, reproduce **three things together**: the source class, its test class
(mirrored path + name), and the coverage outcome (100%). Translate the recipe, not just the code:

- The test of a service provider becomes a test of the provider against the container of the target.
- The fixture suite of a migration rule becomes the fixture suite of the migration tool of the target. Skip it where
  [`CI_TOOLS.md`](CI_TOOLS.md) names no migration tool for the port.
- The same gotchas recur: exclude example/template files, extract un-coverable default literals to named constants,
  and unit-test unreachable defensive guards with synthetic inputs.
