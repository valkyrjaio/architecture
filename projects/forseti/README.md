# Forseti

Forseti is the shared test vectors, and the harness that runs them in each language. [The Forseti
repository](https://github.com/valkyrjaio/forseti) holds the vectors. This document defines the harness.

The **harness** is a package that loads the test vectors, runs each case, and reports the result. Each language has one, and every one behaves the same way. This document defines what a port tests, what each test checks at a minimum, and what the package does.

[`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md) defines a vector and the manifest. The vectors are every `component/` directory of the repository, with its vectors and fixtures, and the vectors of the harness. A Forseti checkout is a checkout of the repository where `TEST_VECTORS.md` says that the vectors live, and a revision of Forseti is a commit of that repository.

Warning: two harnesses that differ report two results for one case. A defect that one port reports as a failure is then a silent skip in another port.

---

## The package

| Point          | Rule                                                                                                                                                                     |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The repository | `ci-forseti-<language>`, such as `ci-forseti-php`. [`PACKAGE_NAMING.md`](../../convention/PACKAGE_NAMING.md) gives the name of the package                               |
| Who uses it    | each repository that tests against the vectors: the framework, `sindri` and the starter app                                                                              |
| How it is used | as a development dependency. No production code depends on it                                                                                                            |
| What it needs  | the test framework of the language, a JSON library, and the contracts of [Gleipnir](../gleipnir/README.md). It never needs the framework, because the framework needs it |
| `parity.json`  | at the root of each repository that uses the package. It pins a revision of Forseti, and it declares what that repository implements                                     |
| The vectors    | a checkout of Forseti at that revision. The package reads the checkout and never downloads one                                                                           |

The test vectors are the first check of the package. The package can hold another check of a port against Forseti, so the manifest, the checkout, the outcome and the `assertOutcome` operation of the reporter know nothing about a vector case.

---

## What a port tests

A port runs every case of every vector file of its components that has no `adapter` key, and of every file whose adapter its manifest declares. It runs the cases of its components that the manifest does not declare too, and it leaves out no single case.

**A repository answers for the components that it implements in full or in part.** The framework answers for every component except the ones that another repository implements, such as `sindri`. Any other repository passes in the components that it answers for, and it needs no consumer for the rest.

The manifest records what the port does not meet yet. A component that the manifest does not declare is a **gap**. The report shows each failing case of a gap and each operation that no test consumes, and the build does not fail.

## What each test checks

A test of an operation does this at a minimum:

1. It takes the cases of the operation from the harness, and it names the operation as a literal string.
2. It calls the operation of the port with the input of the case.
3. It projects the whole result to the shape that `returns` states, and it corrects nothing. It marks a list that compares in any order.
4. It gives the projection to the harness, which decides the outcome.

The harness then checks the value of the result, the name and the message of the throwable, and the result of every step. A mistake in the test fails the test, whether the manifest declares the component or not.

**No test holds a copy of a common part.** A test does not read a vector file, compare values, match the name or the message of a throwable, loop over steps, check the type of an input or decide a skip. The harness does each one.

The rest belongs to the language: the files of the tests, their names and structure, the data providers, and the test doubles.

---

## What the harness provides

| Part            | Does                                                                             |
| --------------- | -------------------------------------------------------------------------------- |
| `Manifest`      | reads `parity.json`                                                              |
| `Checkout`      | gives the path, the revision and the changes of a Forseti checkout               |
| `Outcome`       | holds a status and a message                                                     |
| `Reporter`      | gives a test its cases, and turns an outcome into a result of the test framework |
| `VectorCase`    | holds one loaded case                                                            |
| `VectorLoader`  | reads the vector files and the fixtures                                          |
| `VectorInput`   | reads a value of an input as the type that the test needs                        |
| `VectorRunner`  | runs one case or a list of steps, and gives an outcome                           |
| `VectorParity`  | checks the manifest and the consumers, and gives an outcome                      |
| `VectorDefect`  | the throwable for a defect of the test                                           |
| `VectorFailure` | the throwable for a failure that satisfies no case                               |

Each class takes the suffix that the language gives it, such as `VectorDefectException` or `VectorDefectError`.

The reporter has three operations for a test. `provideVectors` gives the cases of one operation, `assertVector` checks one case with the closure of the test, and `assertOutcome` reports the outcome of a parity check.

The runner and the parity checks return an outcome and never touch the test framework. Only the reporter does. A test can therefore read every outcome of the harness, and the harness vectors below depend on that.

### What a repository passes in

**The harness knows nothing about the framework.** It names no class, path or package of the repository that uses it. That repository passes in:

| Setting         | Is                                                                                                                                      |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| the manifest    | the path of `parity.json`                                                                                                               |
| the source tree | the directory, package or module that holds the code under test                                                                         |
| the test tree   | the directories, packages, modules or file name patterns that hold the tests                                                            |
| the components  | optional: the components that the repository answers for. With no such setting, it answers for every known component                    |
| the names       | optional: gives the shared names of a throwable, the outermost first. With no such setting, the name is the class name of the throwable |

A Go test stands beside the source, so its test tree is each file whose name ends in `_test.go`, and each `fixtures` package.

The closure of each test builds the values that the operation takes. The harness never builds one.

## The outcome

| Status    | Means                                                       | The reporter         |
| --------- | ----------------------------------------------------------- | -------------------- |
| `pass`    | the result agrees with the case                             | passes the test      |
| `failure` | the port gives a wrong result, or lacks the operation       | fails the test       |
| `gap`     | a failure in a component that the manifest does not declare | skips, with the text |
| `defect`  | the test, the manifest or a vector file is wrong            | fails the test       |
| `skip`    | a check that cannot run on this machine                     | skips, with the text |

**A defect is never a gap.** It fails the test for an undeclared component too, because a skip would hide a broken test.

---

## The loader

`Checkout` takes the path of a Forseti checkout and the environment that git gets. `fromEnvironment` takes an environment, which is the one of the process by default. It reads the path from the variable `VALKYRJA_VECTORS_PATH`. `Manifest` takes the path of `parity.json`. `VectorLoader` takes both.

| Part           | Operation               | Gives                                                                                 |
| -------------- | ----------------------- | ------------------------------------------------------------------------------------- |
| `Checkout`     | `fromEnvironment`       | a checkout                                                                            |
|                | `getRevision`           | the revision, or nothing when the path is not a git checkout of its own               |
|                | `getChanges`            | the local changes in any directory, each untracked file included                      |
| `Manifest`     | `getPinnedRevision`     | `vectors`                                                                             |
|                | `getDeclaredComponents` | `components`                                                                          |
|                | `getDeclaredAdapters`   | the `adapters` of one component                                                       |
|                | `getUnbuiltProviders`   | `unbuiltProviders`                                                                    |
| `VectorLoader` | `getCases`              | the cases of one operation, in the order of the file                                  |
|                | `getFixture`            | the path of a fixture file or directory of a component, for a test that only reads it |
|                | `getKnownComponents`    | each component that has a `vectors/` directory, in order                              |
|                | `getUnknownAdapters`    | each declared adapter that no vector file of its component names, as `component.name` |
|                | `getOperations`         | the operations of one component that the port consumes, in order                      |

`getOperations` leaves out each file whose adapter the manifest does not declare. In order means the order of the code points.

`getRevision` gives nothing when `git rev-parse --show-toplevel` fails, or when it names another directory than the path. The two paths are equal when they name one directory after each symbolic link. Any other git command that fails, or a git that does not start, is a failure of the check.

A case holds the `id`, the component, the `input`, the one of `expect`, `throws` and `fails` that the file gives, the `message` beside `throws`, the comparison (`exact` or `subset`), and whether the manifest declares the component. A case with no `input` has a null input.

**A fixture reference becomes the path of a fresh copy.** A reference is a map whose only key is `fixture`. A reference names a file, and the loader checks each reference when it loads the case. Each reference gets a copy of its own, in a temporary directory of its own, with the name of the source file. The harness removes the copies when the tests end.

**The checkout ignores the git variables of the caller.** A git hook exports `GIT_DIR`, and git then reads another repository. `Checkout` runs git with no variable whose name starts with `GIT_`.

### What the loader rejects

Each row is a defect. The loader checks the rows in this order:

| Rule                                                   | Message                                                                                                               |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| the variable names a directory that holds `component/` | `Set VALKYRJA_VECTORS_PATH to the absolute path of a checkout of Forseti at the pinned revision`                      |
| a file is readable JSON that holds a map               | ``Cannot read `<path>`: <reason>``                                                                                    |
| the manifest is valid                                  | `parity.json is not valid: <reason>`                                                                                  |
| the operation has a file                               | ``No vectors exist for the operation `<operation>` ``                                                                 |
| the vector file is valid                               | ``The vector file of the operation `<operation>` is not valid: <reason>``                                             |
| the manifest declares the adapter of the file          | ``The operation `<operation>` needs the adapter `<adapter>`, and parity.json does not declare it for `<component>` `` |
| the fixture exists                                     | ``The fixture `<path>` of the component `<component>` does not exist``                                                |
| a fixture reference names a file                       | ``The fixture `<path>` of the component `<component>` is not a file``                                                 |

The reasons for a vector file:

- ``it holds the unknown key `<key>` ``. The known keys are `operation`, `returns`, `compare`, `adapter` and `cases`.
- ``it names the operation `<operation>` ``, when `operation` does not agree with the path of the file
- `` `compare` must be `subset` ``
- `` `adapter` must be a string ``
- `it holds no cases`
- `case <index> has no id`. The index starts at 0. A case that is not a map has no id.
- ``the id `<id>` appears twice``
- ``the case `<id>` holds the unknown key `<key>` ``. The known keys are `id`, `input`, `expect`, `throws`, `message` and `fails`.
- ``the case `<id>` must hold one of `expect`, `throws` and `fails` ``. Two of them are an error too. A null `expect` counts as an `expect`.
- `` `throws` of the case `<id>` must be a string ``
- `` `message` of the case `<id>` must be a string beside `throws` ``. A `message` without `throws` is an error too.
- `` `fails` of the case `<id>` must be `true` ``

The reasons for a manifest:

- ``it holds the unknown key `<key>` ``. The known keys are `vectors`, `components`, `adapters` and `unbuiltProviders`.
- `` `vectors` must be a full commit SHA ``. It has 40 characters, each one a digit or a lowercase letter from `a` to `f`.
- `` `components` must be a list of names ``
- `` `adapters` must map each component to a list of names ``. The key is optional.
- `` `unbuiltProviders` must be a list of names ``. The key is optional.

Each list is in the order of the checks. The loader checks one case in full before the next one. **An unknown key is a defect**, because a harness that skips a key it does not know runs the case by the wrong rule.

---

## Reading an input

A test reads each value of an input through `VectorInput`. A value of another type is a `VectorDefect` with the message `The test reads <type>, and the vector holds <value>`.

| Operation  | Accepts                                       | `<type>` in the message |
| ---------- | --------------------------------------------- | ----------------------- |
| `map`      | a map, and an empty list as an empty map      | `a map`                 |
| `list`     | a list, and an empty map as an empty list     | `a list`                |
| `string`   | a string                                      | `a string`              |
| `integer`  | a number that is whole                        | `an integer`            |
| `number`   | any number                                    | `a number`              |
| `boolean`  | a boolean                                     | `a boolean`             |
| `name`     | a string that is a key of the map of the test | `a string`              |
| `optional` | null, or what another read accepts            | the text of that read   |

`name` takes a map from each canonical name to a value of the port, and it gives the value. `optional` takes the other read, and it gives null for null. The test passes null for a key that a map of the input does not hold.

`integer` accepts `7.0`, because the value is whole. A name that the map does not hold is a `VectorDefect` with the message ``The test maps nothing to the name `<name>` ``.

---

## The runner

`check` takes a case and a closure. The closure takes the input, calls the code of the port, and returns the projected result. `check` applies the first row that agrees:

| The closure                                              | The case | Outcome                                          | Message                                                                     |
| -------------------------------------------------------- | -------- | ------------------------------------------------ | --------------------------------------------------------------------------- |
| throws a `VectorDefect`, or an error that is a defect    | any      | `defect`                                         | `The test itself failed, not the operation: <reason>`                       |
| throws a `VectorFailure`                                 | any      | `failure`                                        | the message of the throwable                                                |
| throws, and the name does not agree                      | `throws` | `failure`                                        | ``Expected `<name>`, and the operation threw `<name>`: <reason>``           |
| throws, and the message is not the `message` of the case | `throws` | `failure`                                        | `Expected the message <value>, and the operation threw the message <value>` |
| throws                                                   | `throws` | `pass`                                           |                                                                             |
| throws                                                   | `fails`  | `pass`                                           |                                                                             |
| throws                                                   | `expect` | `failure`                                        | ``The operation threw `<name>`: <reason>``                                  |
| returns                                                  | `throws` | `failure`                                        | ``Expected `<name>`, and the operation returned <value>``                   |
| returns                                                  | `fails`  | `failure`                                        | `Expected the operation to fail, and it returned <value>`                   |
| returns                                                  | `expect` | `pass` when the values are equal, else `failure` | `Expected: <value>. Actual: <value>`                                        |

A `failure` of a component that the manifest does not declare becomes a `gap`. Its message is ``Gap: parity.json does not declare the component `<component>`. `` and then the message of the failure.

A message shows a value as JSON with no spaces, with the keys of each map in the order of their code points, and in full. It escapes only `"`, `\` and the control characters. A value that is not neutral data shows as the name of its class between `<` and `>`.

**The message agrees when both texts are equal.** The runner compares the message of the throwable whose name agreed, without that name and without its cause. In Go, that is the text that `Error()` of that error returns. A case with no `message` checks only the name.

A throwable name agrees when it is one of the shared names that the names setting gives for the throwable. The setting applies the suffix rule of [`THROWABLES.md`](../../convention/THROWABLES.md), so Go gives `ContainerInvalidReferenceException` for a `ContainerInvalidReferenceError`. The name of a parent class does not agree. Each message, and the result of a step with `catches`, holds the first name. A throwable with no shared name takes its class name there, and that name agrees with no `throws`.

### Which error is a defect

The closure runs the code of the test and the code of the port, so the runner must tell the two apart. An error is a defect when one of these rules holds:

- It is a `VectorDefect`.
- It is an assertion error of the test framework, because the code under test never asserts.
- It is a **native error**, and the test raised it. A native error is an error whose class the language or its standard library declares.

**The rules hold for each cause of the error too**, because the code under test can wrap what a test double throws. A `VectorFailure` among the causes counts as a `VectorFailure` in the same way.

To find who raised a native error, read its stack from the point of the raise outward. The first frame in the source tree or the test tree decides. A frame that is in both trees belongs to the test tree. A frame of the harness itself belongs to neither. With no such frame, the error is a defect, because a failure is visible and a gap is not.

A cause with no such frame is not a defect, because the error that wraps it decides. So a port that wraps the native error of a refused connection in a class of its own gives a result of the operation.

An error whose class the source tree, the test tree or a package declares is a result of the operation. **A test double that must fail throws a class of its own**, or the class of the package that it stands for. It never throws a native error.

**A projection accepts a wrong result.** A native error that the projection raises is a defect, so a projection that cannot read a wrong result turns a failure of the port into a defect of the test.

### An operation that the port lacks

A test that finds no code for the operation throws a `VectorFailure` with `This port does not implement the operation: <reason>`. The case then fails, or it is a gap. It never satisfies `throws` or `fails`.

### How two values compare

- Two maps are equal when they hold the same keys with equal values, in any order. A key is text, so a key that a language holds as an integer compares as its text.
- Two lists are equal when they hold equal elements in the same order.
- A list that the test marks with `anyOrder` of `VectorRunner` is equal to a list with the same elements in any order. Each element counts, so two equal elements are two elements. `anyOrder` gives a value that is not a list back unchanged, so a wrong result stays a failure. The test marks a list only where `returns` or the `VECTORS.md` of the component says that the order does not count.
- Two numbers are equal when they have the same value, so `1` equals `1.0`.
- An empty map and an empty list are equal, because some languages have one type for both. A vector that must tell them apart gives the text, as [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md) says.
- The empty value of the language is null. A language with two empty values, such as `null` and `undefined`, reads both as null, as a result, a list element and a map value.
- No other two types are equal: null, `false`, `0`, `""` and an empty list are all different.
- A value that is not neutral data, such as an object of a class, equals nothing.

**`subset` drops each key of the result that `expect` does not list, then compares.** It goes into a map inside a map. A list and an empty map compare in full. The message of a failure shows the result without the dropped keys.

### Steps

`runSteps` runs the `input.steps` of a case and gives the list of results. It takes the steps, a `call` closure and an optional `project` closure:

1. `call` takes one step, with `args` as an empty list and `on` as `parent` when the step leaves them out. It returns the raw result.
2. The runner keeps each raw result, so that `same` can compare two of them. A step with `catches` keeps null. `same` never reaches `call`.
3. `project` takes the step and the raw result, and gives neutral data. It does not run for `same` or for a step with `catches`. A throw from `project` is a throw of that step.

| The step                                                                    | Result                                                                                      |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| throws, with `catches`                                                      | the shared name of the throwable, and the next step runs                                    |
| throws, and it is the last step                                             | the throwable leaves `runSteps`, so it can satisfy `throws` or `fails`                      |
| throws, and it is an earlier step                                           | a `VectorFailure`: ``Step <index> `<call>` threw before the last step: `<name>`: <reason>`` |
| raises a defect, or throws a `VectorFailure`, in any position               | it leaves `runSteps` unchanged. `catches` does not catch it                                 |
| has no `call`, or holds a key other than `call`, `args`, `on` and `catches` | a `VectorDefect`                                                                            |
| is `same`, and names a step that did not run yet                            | a `VectorDefect`                                                                            |

`call` throws a `VectorDefect` for a call that it does not map.

`runNestedSteps` runs a list of steps inside a call, such as the steps of a factory. It takes the steps and `call`, and it returns nothing. The rules above hold, with two differences:

- A throw leaves it from any position, because the outer call then throws.
- It gives no default for `on`. A nested step with no `on` runs on the object that the outer call gives it, such as the container that a factory receives.

---

## The parity checks

| Check             | Outcome when it does not pass     | Message                                                                                                                                                         |
| ----------------- | --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pinnedRevision`  | `failure` for another revision    | `The Forseti checkout is at <revision>, and parity.json pins <revision>`                                                                                        |
|                   | `failure` for a local change      | `The Forseti checkout has local changes: <paths>`                                                                                                               |
|                   | `skip`, or `failure` in CI        | `The Forseti checkout is not a git checkout of its own, so its revision is unknown`                                                                             |
|                   | `failure` when git fails          | `Git cannot read the revision of the Forseti checkout`, or `Git cannot read the changes of the Forseti checkout`. A git that does not start gives the first one |
| `knownComponents` | `failure`                         | `No vectors exist for the components: <names>`                                                                                                                  |
| `knownAdapters`   | `failure`                         | `No vectors exist for the adapters: <component>.<name>, …`                                                                                                      |
| `consumers`       | `failure`                         | `No test consumes: <operations>`                                                                                                                                |
|                   | `gap` for an undeclared component | ``Gap: parity.json does not declare the component `<component>`. `` and then `No test consumes: <operations>`                                                   |

- A defect of the loader is the outcome `defect` of the check.
- The checks run in CI when the variable `CI` is not empty. CI clones the pinned revision, so a skip there would hide a pin that nothing checked.
- `consumers` runs once for each component that the repository answers for. It takes the operations that the tests consume. An undeclared component is a gap even when every operation has a consumer.
- A name in a list is in order.

`VectorParity` finds the consumed operations too. It reads each test file of the test tree, and it collects the literal string that each file passes to the loader or the reporter. A formatter can put that string on a line of its own, and the string still counts. Each package tests this rule itself, because the source of a test belongs to one language.

---

## The harness vectors

This section defines the vectors of the harness itself. A Forseti revision that a harness package pins must hold them, in the directory `test-vector-harness/` at its root. **Each harness package runs them in its own checks**, at the revision that its own `parity.json` pins. A package has no release until it passes them, so a repository that uses the package does not run them again.

```text
test-vector-harness/
├── vectors/     one file for each behavior below
├── checkouts/   small checkouts, valid and broken
└── manifests/   manifests, valid and broken
```

The test of the harness reads these files with the JSON library of the language, and never with the harness. The files live outside `component/`, so no port reads them as a component. Each case expects a `status`, and `messageContains` lists each text that the message holds.

| File               | The test                                                                                                                                     |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `run-case`         | builds a case of the component `sample` from the input, and gives `check` the scripted consumer                                              |
| `run-steps`        | does the same, with a consumer that runs the steps on the scripted object                                                                    |
| `read-input`       | reads the value with the named operation. `result` in `expect` is the value that the read gives                                              |
| `load-cases`       | loads the operation from the named checkout with the named manifest, and makes the copies of the fixtures                                    |
| `from-environment` | gives `fromEnvironment` an environment that holds the path, which is relative to `test-vector-harness/`. A null path leaves the variable out |
| `parity`           | runs the named check                                                                                                                         |
| `pinned-revision`  | builds the described repository in a temporary directory, and runs `pinnedRevision`                                                          |

The test declares a small source tree of its own and passes it in as the source tree. That tree declares the throwables `SampleFirstException` and `SampleSecondException`, and one function that raises a native error. Both throwables extend `SampleParentException`, where the language has classes that extend a throwable. The native error is one that a program can catch, so Java raises a `RuntimeException` of the standard library.

A case with `"requires": "exceptions"` runs only in a language that throws. A case with `"requires": "returned-errors"` runs only in a language that reports a failure as a returned value.

A case with `"trees": "one"` passes in the test tree as the source tree too. A case with `"trees": "none"` passes in two trees that hold no code of the test. Each package tests itself that a frame of the harness belongs to neither tree.

**A scripted consumer** has one key, and `throws` and `wrapsThrowable` can have `message` beside it:

| Key                  | The consumer                                                                                                                                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `returns`            | returns the value                                                                                                                                                                                            |
| `returnsInput`       | returns the input that it receives                                                                                                                                                                           |
| `returnsDecimal`     | returns the value as the floating point type of the language                                                                                                                                                 |
| `returnsIntegerKeys` | returns the map with each key as an integer, where the language has such keys                                                                                                                                |
| `returnsAnyOrder`    | returns the list marked with `anyOrder`                                                                                                                                                                      |
| `returnsAnyOrderIn`  | returns a map whose only key is `list`, and whose value is the list marked with `anyOrder`                                                                                                                   |
| `returnsObject`      | returns an object of a class that has the value as its only field, `value`                                                                                                                                   |
| `throws`             | throws the sample throwable of that shared name, with the text of `message` where the consumer has one                                                                                                       |
| `throwsDouble`       | throws a class that the test tree declares                                                                                                                                                                   |
| `nativeErrorIn`      | raises a native error in a frame of the `test` tree or of the `source` tree                                                                                                                                  |
| `assertionFails`     | fails an assertion of the test framework                                                                                                                                                                     |
| `defect`             | throws a `VectorDefect` with that text                                                                                                                                                                       |
| `wrapsDefect`        | throws a `SampleFirstException` whose cause is a `VectorDefect` with that text                                                                                                                               |
| `wrapsNativeErrorIn` | throws a `SampleFirstException` whose cause is a native error of the `test` tree or of the `source` tree                                                                                                     |
| `wrapsUnsupported`   | throws a `SampleFirstException` whose cause reports that the port lacks the operation, for that reason                                                                                                       |
| `wrapsThrowable`     | returns an error of the standard library that wraps the sample throwable of that shared name. `message` is the text of the sample throwable, and the text of the outer error is `outer: ` and then `message` |
| `standardError`      | returns an error that the standard library declares                                                                                                                                                          |
| `unsupported`        | reports that the port lacks the operation, for that reason                                                                                                                                                   |

**The scripted object** keeps one total for each name in `on`, and it starts at 0. Its calls are:

| Call          | Takes     | Does                                                                                     |
| ------------- | --------- | ---------------------------------------------------------------------------------------- |
| `add`         | `[int]`   | adds to the total, and returns nothing                                                   |
| `total`       |           | returns the total                                                                        |
| `object`      | `[label]` | returns the object of that label, the same one each time. The projection gives the label |
| `newObject`   | `[label]` | returns a new object with that label. The projection gives the label                     |
| `throw`       | `[name]`  | throws the sample throwable of that shared name                                          |
| `nativeError` |           | raises a native error in the test                                                        |
| `rejected`    | `[name]`  | returns nothing. The projection throws the sample throwable of that shared name          |
| `unsupported` |           | reports that the port lacks the operation                                                |
| `nested`      | `[steps]` | runs the steps with `runNestedSteps` on the object of this step, and returns nothing     |

The test maps no other call, so another call is a `VectorDefect`.

**In `load-cases`**, `{"copyOf": "<path>"}` in an expected input is the path of a copy. The test checks that the copy holds the content of that fixture, keeps its file name, is not the source, and is not the copy of another reference.

**In `pinned-revision`**, the test copies `checkouts/valid`, commits the copy, and writes a manifest that pins the commit. The state then changes one thing:

| State                                   | The change                                                                                        |
| --------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `at-the-pin`                            | none                                                                                              |
| `at-another-revision`                   | one more commit                                                                                   |
| `changed-vector`                        | an edit of `component/sample/vectors/greeter.greet.json`                                          |
| `new-vector`                            | an untracked `component/sample/vectors/greeter.leave.json`                                        |
| `new-directory`                         | an untracked `component/added/vectors/greeter.greet.json`, in a directory that git does not track |
| `changed-elsewhere`                     | an untracked `NOTES.md` at the root                                                               |
| `plain-copy`                            | the copy is not a repository                                                                      |
| `inside-another-repository`             | the copy is a directory of a repository, and the manifest pins that repository                    |
| `git-variable-names-another-repository` | the environment that `Checkout` takes has a `GIT_DIR` that names another repository               |
| `through-a-symbolic-link`               | `Checkout` takes the path of a symbolic link to the copy                                          |
| `no-commit`                             | the copy is a repository with no commit                                                           |
| `broken-index`                          | the text `broken` replaces the content of `.git/index`                                            |

`continuousIntegration` says whether the check runs in CI.

---

## What a language chooses

Everything above is the same in every language. A language chooses only these points:

- **The shape of the reporter**: a trait, a base class, a static method or a function. In Go, one function loads an operation and runs each case as a subtest.
- **How the reporter skips**: the incomplete mark of the test framework where it has one, else the skip.
- **When a fixture copy is made**: when the case loads, or when it runs.
- **A wait**: a language with asynchronous operations waits for the closure and for each step.
- **A helper that builds `call` from an object**, where the language can call a method by its name. A method that the object does not have is an operation that the port lacks.
- **The first letter of a message**, where the language starts an error message in lower case. The test of the harness then ignores the case of the first letter of each text in `messageContains`.

**Go reports a failure as a returned error.** A returned error is what "throws" means above. It is never a native error, so it is a defect only when it is a `VectorDefect` or wraps one. The Go package has a default for the names setting. The default applies the suffix rule to each error in the chain that the error wraps, and it leaves out an error of the standard library.

A panic is the native error of Go. A panic that the test tree raised is a defect. A panic that the source tree raised is a failure with the message `The operation panicked: <reason>`. It satisfies neither `throws` nor `fails`, and `catches` does not catch it, because an operation that must fail returns an error.

**Java has errors that a program does not catch.** A `java.lang.Error` that the source tree raises, such as a stack overflow, is a failure with the message `The operation raised a fatal error: <reason>`. It satisfies neither `throws` nor `fails`, and `catches` does not catch it. The Java package tests this rule itself.
