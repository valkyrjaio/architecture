# The test vector harness

The **harness** is the test code of a port that loads the test vectors, runs each case, and reports the result. [`TEST_VECTORS.md`](TEST_VECTORS.md) defines a vector and the manifest. This document defines the harness, and every port builds the same one.

Warning: two harnesses that differ report two results for one case. A defect that one port reports as a failure is then a silent skip in another port.

---

## The parts

| Part            | Does                                                                |
| --------------- | ------------------------------------------------------------------- |
| `VectorCase`    | holds one loaded case                                               |
| `VectorOutcome` | holds a status and a message                                        |
| `VectorLoader`  | reads the manifest, the vector files, the fixtures and the revision |
| `VectorRunner`  | runs one case or a list of steps, and gives an outcome              |
| `VectorParity`  | checks the manifest and the consumers, and gives an outcome         |
| `VectorDefect`  | the throwable for a defect of the test                              |
| `VectorFailure` | the throwable for a failure that satisfies no case                  |
| Reporter        | turns an outcome into a result of the test framework                |

The runner and the parity checks return an outcome and never touch the test framework. Only the reporter does. A test can therefore read every outcome of the harness, and the shared harness vectors below depend on that.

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

The loader takes the path of an architecture checkout and the path of a manifest. From the environment, the first path is the value of `VALKYRJA_VECTORS_PATH` and the second is the `parity.json` at the root of the repository.

| Operation               | Gives                                                                                 |
| ----------------------- | ------------------------------------------------------------------------------------- |
| `fromEnvironment`       | a loader                                                                              |
| `getCases`              | the cases of one operation, in the order of the file                                  |
| `getFixture`            | the path of a fixture file or directory of a component, for a test that only reads it |
| `getPinnedRevision`     | `vectors` of the manifest                                                             |
| `getDeclaredComponents` | `components` of the manifest                                                          |
| `getDeclaredAdapters`   | the `adapters` of one component in the manifest                                       |
| `getKnownComponents`    | each component that has a `vectors/` directory, in order                              |
| `getUnknownAdapters`    | each declared adapter that no vector file of its component names, as `component.name` |
| `getOperations`         | the operations of one component that the port consumes, in order                      |
| `getCheckoutRevision`   | the revision of the checkout, or nothing when it is not a git checkout of its own     |
| `getCheckoutChanges`    | the local changes under `component/` and `convention/test-vector-harness/`            |

`getOperations` leaves out each file whose adapter the manifest does not declare. In order means the order of the code points.

A case holds the `id`, the component, the `input`, the one of `expect`, `throws` and `fails` that the file gives, the comparison (`exact` or `subset`), and whether the manifest declares the component. A case with no `input` has a null input.

**A fixture reference becomes the path of a fresh copy.** A reference is a map whose only key is `fixture`. Each reference gets a copy of its own, in a temporary directory of its own, with the name of the source file. The harness removes the copies when the tests end.

**The loader ignores the git variables of the caller.** A git hook exports `GIT_DIR`, and git then reads another repository. The loader runs git with no variable whose name starts with `GIT_`.

### What the loader rejects

Each row is a defect:

| Rule                                                   | Message                                                                                                               |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| the variable names a directory that holds `component/` | `Set VALKYRJA_VECTORS_PATH to the absolute path of an architecture checkout at the pinned revision`                   |
| the operation has a file                               | ``No vectors exist for the operation `<operation>` ``                                                                 |
| a file is readable JSON that holds a map               | ``Cannot read `<path>`: <reason>``                                                                                    |
| the manifest declares the adapter of the file          | ``The operation `<operation>` needs the adapter `<adapter>`, and parity.json does not declare it for `<component>` `` |
| the fixture exists                                     | ``The fixture `<path>` of the component `<component>` does not exist``                                                |
| the vector file is valid                               | ``The vector file of the operation `<operation>` is not valid: <reason>``                                             |
| the manifest is valid                                  | `parity.json is not valid: <reason>`                                                                                  |

The reasons for a vector file:

- ``it holds the unknown key `<key>` ``. The known keys are `operation`, `returns`, `compare`, `adapter` and `cases`.
- ``it names the operation `<operation>` ``, when `operation` does not agree with the path of the file
- `` `compare` must be `subset` ``
- `` `adapter` must be a string ``
- `it holds no cases`
- `case <index> has no id`. The index starts at 0.
- ``the id `<id>` appears twice``
- ``the case `<id>` holds the unknown key `<key>` ``. The known keys are `id`, `input`, `expect`, `throws` and `fails`.
- ``the case `<id>` must hold one of `expect`, `throws` and `fails` ``. Two of them are an error too. A null `expect` counts as an `expect`.
- `` `throws` of the case `<id>` must be a string ``
- `` `fails` of the case `<id>` must be `true` ``

The reasons for a manifest:

- ``it holds the unknown key `<key>` ``. The known keys are `vectors`, `components`, `adapters` and `unbuiltProviders`.
- `` `vectors` must be a full commit SHA ``
- `` `components` must be a list of names ``
- `` `adapters` must map each component to a list of names ``. The key is optional.
- `` `unbuiltProviders` must be a list of names ``. The key is optional.

The loader checks in the order of these lists. **An unknown key is a defect**, because a harness that skips a key it does not know runs the case by the wrong rule.

---

## The runner

`check` takes a case and a closure. The closure takes the input, calls the code of the port, and returns the projected result. `check` applies the first row that agrees:

| The closure                                           | The case | Outcome                                          | Message                                                           |
| ----------------------------------------------------- | -------- | ------------------------------------------------ | ----------------------------------------------------------------- |
| throws a `VectorDefect`, or an error that is a defect | any      | `defect`                                         | `The test itself failed, not the operation: <reason>`             |
| throws a `VectorFailure`                              | any      | `failure`                                        | the message of the throwable                                      |
| throws                                                | `throws` | `pass` when the name agrees, else `failure`      | ``Expected `<name>`, and the operation threw `<name>`: <reason>`` |
| throws                                                | `fails`  | `pass`                                           |                                                                   |
| throws                                                | `expect` | `failure`                                        | ``The operation threw `<name>`: <reason>``                        |
| returns                                               | `throws` | `failure`                                        | ``Expected `<name>`, and the operation returned <value>``         |
| returns                                               | `fails`  | `failure`                                        | `Expected the operation to fail, and it returned <value>`         |
| returns                                               | `expect` | `pass` when the values are equal, else `failure` | `Expected: <value>. Actual: <value>`                              |

A `failure` of a component that the manifest does not declare becomes a `gap`. Its message is ``Gap: parity.json does not declare the component `<component>`. `` and then the message of the failure.

A message shows a value as compact JSON with the keys of each map in order. It never shortens the value.

A throwable name agrees when it is the class name of the throwable, after the transformation that [`PORTS.md`](PORTS.md) permits. The name of a parent class does not agree.

### Which error is a defect

The closure runs the code of the test and the code of the port, so the runner must tell the two apart. An error is a defect when one of these rules holds:

- It is a `VectorDefect`. A test throws one for a name or a call that the test does not map.
- It is an assertion error of the test framework, because the framework never asserts.
- It is a **native error**, and the test raised it. A native error is an error whose class the language or its standard library declares.

To find who raised a native error, read its stack from the point of the raise outward. The first frame in the source tree or the test tree of the port decides. With no such frame, the error is a defect, because a failure is visible and a gap is not.

An error whose class the framework, the test tree or a package declares is a result of the operation. **A test double that must fail throws a class of its own**, or the class of the package that it stands for. It never throws a native error.

**A projection accepts a wrong result.** An error that the projection raises is a defect, so a projection that cannot read a wrong result turns a failure of the port into a defect of the test.

### An operation that the port lacks

A test that finds no code for the operation throws a `VectorFailure` with `This port does not implement the operation: <reason>`. The case then fails, or it is a gap. It never satisfies `throws` or `fails`.

### How two values compare

- Two maps are equal when they hold the same keys with equal values, in any order.
- Two lists are equal when they hold equal elements in the same order.
- Two numbers are equal when they have the same value, so `1` equals `1.0`.
- An empty map and an empty list are equal, because some languages have one type for both.
- The empty value of the language is null. A language with two empty values, such as `null` and `undefined`, reads both as null, as a result, a list element and a map value.
- No other two types are equal: null, `false`, `0`, `""` and an empty list are all different.
- A value that is not neutral data, such as an object of a class, equals nothing.

**`subset` drops each key of the result that `expect` does not list, then compares.** It goes into a map inside a map. A list and an empty map compare in full.

### Steps

`runSteps` runs the `input.steps` of a case and gives the list of results. It takes the steps, a `call` closure and an optional `project` closure:

1. `call` takes one step, with `args` as an empty list and `on` as `parent` when the step leaves them out. It returns the raw result.
2. The runner keeps each raw result, so that `same` can compare two of them. `same` never reaches `call`.
3. `project` takes the step and the raw result, and gives neutral data. It does not run for `same` or for a step with `catches`.

| The step                                                      | Result                                                                                      |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| throws, with `catches`                                        | the shared name of the throwable, and the next step runs                                    |
| throws, and it is the last step                               | the throwable leaves `runSteps`, so it can satisfy `throws` or `fails`                      |
| throws, and it is an earlier step                             | a `VectorFailure`: ``Step <index> `<call>` threw before the last step: `<name>`: <reason>`` |
| raises a defect, or throws a `VectorFailure`, in any position | it leaves `runSteps` unchanged. `catches` does not catch it                                 |
| holds a key other than `call`, `args`, `on` and `catches`     | a `VectorDefect`                                                                            |
| is `same`, and names a step that did not run yet              | a `VectorDefect`                                                                            |

`call` throws a `VectorDefect` for a call that it does not map.

`runNestedSteps` runs a list of steps inside a call, such as the steps of a factory. It takes the steps and `call`, and it returns nothing. A throw leaves it from any position, because the outer call then throws.

---

## The parity checks

| Check             | Outcome when it does not pass     | Message                                                                                                                    |
| ----------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `pinnedRevision`  | `failure` for another revision    | `The architecture checkout is at <revision>, and parity.json pins <revision>`                                              |
|                   | `failure` for a local change      | `The architecture checkout has local changes: <paths>`                                                                     |
|                   | `skip`, or `failure` in CI        | `The architecture checkout is not a git checkout of its own, so its revision is unknown`                                   |
|                   | `failure` for a git command       | `Git cannot read the revision of the architecture checkout`, or `Git cannot read the changes of the architecture checkout` |
| `knownComponents` | `failure`                         | `No vectors exist for the components: <names>`                                                                             |
| `knownAdapters`   | `failure`                         | `No vectors exist for the adapters: <component>.<name>, …`                                                                 |
| `consumers`       | `failure`                         | `No test consumes: <operations>`                                                                                           |
|                   | `gap` for an undeclared component | ``Gap: parity.json does not declare the component `<component>`. `` and then `No test consumes: <operations>`              |

- A defect of the loader is the outcome `defect` of the check.
- The checks run in CI when the variable `CI` is not empty. CI clones the pinned revision, so a skip there would hide a pin that nothing checked.
- `consumers` runs once for each known component. It takes the operations that the tests consume. An undeclared component is a gap even when every operation has a consumer.
- A name in a list is in order.

The test finds the consumers. It reads each test file of the repository, and it collects the literal string that each file passes to the loader or the reporter.

---

## The harness vectors

[`test-vector-harness/`](test-vector-harness/) holds the vectors of the harness itself. **A port runs them before it consumes any other vector**, and a new language proves its harness first.

```text
convention/test-vector-harness/
├── vectors/     one file for each behavior below
├── checkouts/   small architecture checkouts, valid and broken
└── manifests/   manifests, valid and broken
```

The harness test reads these files with the JSON library of the language, and never with the harness. The files live outside `component/`, so no port reads them as a component. Each case expects a `status`, and `messageContains` lists each text that the message holds.

| File               | The test                                                                                        |
| ------------------ | ----------------------------------------------------------------------------------------------- |
| `run-case`         | builds a case of the component `sample` from the input, and gives `check` the scripted consumer |
| `run-steps`        | does the same, with a consumer that runs the steps on the scripted object                       |
| `load-cases`       | loads the operation from the named checkout with the named manifest                             |
| `from-environment` | gives the loader the path. The path is relative to `test-vector-harness/`                       |
| `parity`           | runs the named check                                                                            |
| `pinned-revision`  | builds the described repository in a temporary directory, and runs `pinnedRevision`             |

A case with `"requires": "exceptions"` does not run in a language that reports a failure as a returned value.

**A scripted consumer** has one key:

| Key              | The consumer                                                                                                           |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `returns`        | returns the value                                                                                                      |
| `returnsInput`   | returns the input that it receives                                                                                     |
| `returnsDecimal` | returns the value as the floating point type of the language                                                           |
| `throws`         | throws the framework throwable of that shared name                                                                     |
| `throwsDouble`   | throws a class that the test tree declares                                                                             |
| `nativeErrorIn`  | raises a native error in a frame of the `test`, or of the `framework`. The test picks a framework call that raises one |
| `assertionFails` | fails an assertion of the test framework                                                                               |
| `defect`         | throws a `VectorDefect` with that text                                                                                 |
| `unsupported`    | reports that the port lacks the operation, for that reason                                                             |

**The scripted object** keeps one total for each name in `on`, and it starts at 0. Its calls are:

| Call          | Takes     | Does                                                                                     |
| ------------- | --------- | ---------------------------------------------------------------------------------------- |
| `add`         | `[int]`   | adds to the total, and returns nothing                                                   |
| `total`       |           | returns the total                                                                        |
| `object`      | `[label]` | returns the object of that label, the same one each time. The projection gives the label |
| `newObject`   | `[label]` | returns a new object with that label. The projection gives the label                     |
| `throw`       | `[name]`  | throws the framework throwable of that shared name                                       |
| `nativeError` |           | raises a native error in the test                                                        |
| `unsupported` |           | reports that the port lacks the operation                                                |
| `nested`      | `[steps]` | runs the steps with `runNestedSteps`, and returns nothing                                |

The test maps no other call, so another call is a `VectorDefect`.

**In `load-cases`**, `{"copyOf": "<path>"}` in an expected input is the path of a copy. The test checks that the copy holds the content of that fixture, keeps its file name, is not the source, and is not the copy of another reference.

**In `pinned-revision`**, the test copies `checkouts/valid`, commits the copy, and writes a manifest that pins the commit. The state then changes one thing:

| State                                   | The change                                                                     |
| --------------------------------------- | ------------------------------------------------------------------------------ |
| `at-the-pin`                            | none                                                                           |
| `at-another-revision`                   | one more commit                                                                |
| `changed-vector`                        | an edit of `component/sample/vectors/greeter.greet.json`                       |
| `new-vector`                            | an untracked `component/sample/vectors/greeter.leave.json`                     |
| `new-harness-vector`                    | an untracked `convention/test-vector-harness/vectors/new.json`                 |
| `changed-elsewhere`                     | an untracked `NOTES.md` at the root                                            |
| `plain-copy`                            | the copy is not a repository                                                   |
| `inside-another-repository`             | the copy is a directory of a repository, and the manifest pins that repository |
| `git-variable-names-another-repository` | `GIT_DIR` names another repository during the check                            |
| `through-a-symbolic-link`               | the loader takes the path of a symbolic link to the copy                       |

`continuousIntegration` says whether the check runs in CI.

---

## What each port builds

Each repository that has a `parity.json` builds the parts above, runs the harness vectors, and runs the parity checks. Each part keeps its name, with the `Fixture` suffix that [`STRUCTURE.md`](STRUCTURE.md) gives a test double.

| Port       | The parts                           | The harness test and the parity test  |
| ---------- | ----------------------------------- | ------------------------------------- |
| PHP        | `tests/Tests/Fixtures/Vector/`      | `tests/Tests/Functional/Vector/`      |
| TypeScript | `tests/Tests/Fixtures/Vector/`      | `tests/Tests/Functional/Vector/`      |
| Java       | `io.valkyrja.tests.fixtures.vector` | `io.valkyrja.tests.functional.vector` |
| Go         | `vector/fixtures/`                  | `vector/`                             |
| Python     | `tests/fixtures/vector/`            | `tests/functional/vector/`            |

`VectorDefect` and `VectorFailure` take the exception suffix of the language, as `VectorDefectExceptionFixture` in PHP and `VectorDefectErrorFixture` in Go.

A language chooses only these points:

- **The shape of the reporter**: a trait, a base class, a static method or a function. In Go, one function loads an operation and runs each case as a subtest.
- **How the reporter skips**: the incomplete mark of the framework where it has one, else the skip.
- **When a fixture copy is made**: when the case loads, or when it runs.
- **A wait**: a language with asynchronous operations waits for the closure and for each step.
- **A helper that builds `call` from an object**, where the language can call a method by its name. A method that the object does not have is an operation that the port lacks.
- **The first letter of a message**, where the language starts an error message in lower case. The harness test then ignores the case of that letter.

**Go reports a failure as a returned error.** A returned error is what "throws" means above, and it is never a defect. A name agrees with any error in the chain that the error wraps. A panic is the native error of Go: raised in the test, it is a defect. Raised in the framework, it is a failure that satisfies neither `throws` nor `fails`, because an operation that must fail returns an error.
