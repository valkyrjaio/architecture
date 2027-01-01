# AGENTS.md — Valkyrja (cross-language canonical)

The **canonical, cross-language** operating guide for coding agents working in any
Valkyrja repository. It captures the rules that are **the same in every language**.

This is **Layer 1** of a three-layer guide:

1. **This file** — cross-language rules that apply everywhere.
2. **`language/<name>/AGENTS.md`** (in this repo, under `language/`) — the per-language
   deltas: exact CI commands, package roots, a summary of the conventions, the tests and
   the tools, and the document to read for each task.
   → [`php`](language/php/AGENTS.md) · [`java`](language/java/AGENTS.md) · [`go`](language/go/AGENTS.md) ·
   [`python`](language/python/AGENTS.md) · [`typescript`](language/typescript/AGENTS.md) ·
   [`kotlin`](language/kotlin/AGENTS.md)
3. **A thin `AGENTS.md` in each framework repo** — says what that repo is and
   links back here.

> A fix to a rule that applies to all languages belongs **here**. A fix specific
> to one language belongs in that language's Layer-2 file. When those and a
> deeper architecture document disagree, the architecture document wins — fix the
> guide.

> Write a rule that governs a human as well as an agent in its topic document. A
> release rule goes in [`VERSIONING.md`](convention/VERSIONING.md), and a commit rule goes in
> [`COMMIT_CONVENTION.md`](convention/COMMIT_CONVENTION.md). Point at the rule from this
> guide. This guide holds in full only the rules for how an agent works.

> **Before contributing, also read
> [`CONTRIBUTING.md`](https://github.com/valkyrjaio/.github/blob/26.x/CONTRIBUTING.md)**
> — the submission process, running CI locally, the commit/PR conventions, and
> branch targeting. This guide is the technical companion to it.

---

## Read before you start

This guide gives each rule in a short form. Read the document before the work, because it has the full rule, the reasons
and the examples:

| Before you                            | Read                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| start or extend a port                | the documents in the order below this table                                                                                                                                                                                                                                                                                                                                              |
| add a language                        | [`ADDING_NEW_LANGUAGE.md`](convention/ADDING_NEW_LANGUAGE.md), [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md), [`CI_TOOLS.md`](convention/CI_TOOLS.md)                                                                                                                                                                                                                              |
| add a repository                      | [the shape of a repository](convention/ADDING_NEW_LANGUAGE.md#3-phase-2--the-template-repo-project-template-lang), [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md), and [`REPOSITORY_NAMING.md`](https://github.com/valkyrjaio/.github/blob/26.x/REPOSITORY_NAMING.md) and [`COPYRIGHT_HEADER.md`](https://github.com/valkyrjaio/.github/blob/26.x/COPYRIGHT_HEADER.md) in `.github` |
| add a component or a protocol         | [`ADDING_A_MODULE.md`](convention/ADDING_A_MODULE.md), [`COMPONENT_CONFIG.md`](convention/COMPONENT_CONFIG.md), [`PROVIDERS.md`](convention/PROVIDERS.md), [contracts land first](convention/PULL_REQUESTS.md#contracts-land-first), and the document of the component                                                                                                                   |
| change a component                    | the document of the component, and [`UPGRADE_GUIDES.md`](convention/UPGRADE_GUIDES.md) for a breaking change                                                                                                                                                                                                                                                                             |
| add a class, a contract or a method   | [`STRUCTURE.md`](convention/STRUCTURE.md), [`CONTRACTS.md`](convention/CONTRACTS.md), [`METHOD_NAMING.md`](convention/METHOD_NAMING.md), [`EXTENSIBILITY.md`](convention/EXTENSIBILITY.md), [`STATIC_METHODS.md`](convention/STATIC_METHODS.md)                                                                                                                                          |
| add an exception                      | [`THROWABLES.md`](convention/THROWABLES.md)                                                                                                                                                                                                                                                                                                                                              |
| add a provider, a binding or a config | [`PROVIDERS.md`](convention/PROVIDERS.md), [`CONTAINER_BINDINGS.md`](convention/CONTAINER_BINDINGS.md), [`COMPONENT_CONFIG.md`](convention/COMPONENT_CONFIG.md)                                                                                                                                                                                                                          |
| add a handler or an attribute         | [`HANDLERS.md`](convention/HANDLERS.md), [`ATTRIBUTES.md`](convention/ATTRIBUTES.md)                                                                                                                                                                                                                                                                                                     |
| add a middleware, a stage or an entry | [`LIFECYCLE.md`](convention/LIFECYCLE.md), [`APPLICATION.md`](component/application/APPLICATION.md#entry-points)                                                                                                                                                                                                                                                                         |
| change the build tool or the cache    | [`SINDRI.md`](convention/SINDRI.md), [`DATA_CACHE.md`](convention/DATA_CACHE.md)                                                                                                                                                                                                                                                                                                         |
| write a test, or close a coverage gap | [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md), [`TEST_VECTORS.md`](convention/TEST_VECTORS.md), [`TEST_VECTOR_HARNESS.md`](convention/TEST_VECTOR_HARNESS.md)                                                                                                                                                                                                            |
| write a document or a comment         | [`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md), [`COMMENTS.md`](convention/COMMENTS.md)                                                                                                                                                                                                                                                                                   |
| write a shell script                  | [`SHELL_SCRIPTS.md`](convention/SHELL_SCRIPTS.md)                                                                                                                                                                                                                                                                                                                                        |
| add or change a CI tool               | [`CI_TOOLS.md`](convention/CI_TOOLS.md)                                                                                                                                                                                                                                                                                                                                                  |
| add or change a workflow              | [`AGENTS.md` of `.github`](https://github.com/valkyrjaio/.github/blob/26.x/AGENTS.md)                                                                                                                                                                                                                                                                                                    |
| commit, or open a pull request        | [`PULL_REQUESTS.md`](convention/PULL_REQUESTS.md), [`COMMIT_CONVENTION.md`](convention/COMMIT_CONVENTION.md), [`PR_DESCRIPTION.md`](convention/PR_DESCRIPTION.md)                                                                                                                                                                                                                        |
| push a change, or answer a review     | [`REVIEWS.md`](convention/REVIEWS.md)                                                                                                                                                                                                                                                                                                                                                    |
| choose a version, or cut a release    | [`VERSIONING.md`](convention/VERSIONING.md), [`VERSION_SUPPORT.md`](convention/VERSION_SUPPORT.md), [`BRANCH_PROMOTION.md`](convention/BRANCH_PROMOTION.md)                                                                                                                                                                                                                              |

Then read the guide of the language, `language/<name>/AGENTS.md`, which has the same kind of table.

When you start or extend a port, read these in order:

1. [`PRINCIPLES.md`](convention/PRINCIPLES.md) — what holds in every language, and why
2. [`PORTS.md`](convention/PORTS.md) — the list of the ports, and how the languages differ
3. [`PORT_PARITY.md`](convention/PORT_PARITY.md) — the baseline every port reaches
4. [`LIFECYCLE.md`](convention/LIFECYCLE.md) — the pipeline stages, their order and guarantees
5. [`STRUCTURE.md`](convention/STRUCTURE.md) — the structure taxonomy
6. [`THROWABLES.md`](convention/THROWABLES.md) — the exception hierarchy
7. [`CONTAINER_BINDINGS.md`](convention/CONTAINER_BINDINGS.md) — binding keys and closures
8. [`PROVIDERS.md`](convention/PROVIDERS.md) — the provider hierarchy and its contracts
9. [`HANDLERS.md`](convention/HANDLERS.md) — handler contracts
10. [`DATA_CACHE.md`](convention/DATA_CACHE.md) — the generated data classes
11. [`COMPONENT_CONFIG.md`](convention/COMPONENT_CONFIG.md) — the component config shape
12. [`SINDRI.md`](convention/SINDRI.md) — the build tool
13. [`METHOD_NAMING.md`](convention/METHOD_NAMING.md) — method name prefixes
14. [`ATTRIBUTES.md`](convention/ATTRIBUTES.md) — what a route attribute declares, and what it is named
15. [`EXTENSIBILITY.md`](convention/EXTENSIBILITY.md) — open classes, overridable steps, and method limits
16. [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md) — testing and 100% coverage
17. [`TEST_VECTORS.md`](convention/TEST_VECTORS.md) — the shared test inputs and expected results
18. [`TEST_VECTOR_HARNESS.md`](convention/TEST_VECTOR_HARNESS.md) — the package that runs the vectors

Then read the document of the component, and the guide of the language.

---

## 1. What Valkyrja is

Valkyrja is a single framework that is ported to several languages.

**An application behaves the same in every language.** This is the promise that
the component documents exist to keep. [`README.md`](README.md#the-promise) states what the
promise binds, and the question to ask of every change.

**The documents in this repository are the reference.** `component/` defines each
component and `convention/` defines each rule that holds across all of them.
Every port is built from those definitions, which is what keeps the ports from
drifting apart: there is one description of the framework, and one
implementation of it per port.

So **no port is the reference**. When a port and a document disagree, the port
is the defect: fix the port. When the document is the one that is wrong, change
the document first, then every port together in one batch (see §7).

[`PORTS.md`](convention/PORTS.md) lists the ports, in the order of their
priority. [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md) gives the package
names and the source namespaces.

Each language has parallel repos: the **framework** (runtime, zero build/AST
dependencies), **sindri** (the dev-only build tool that generates the cache), an
`application` example, a `template` skeleton, and `entry/*` server adapters. The
build tool is called `sindri` and is never a production dependency.

The **`template` repo is the structural source of truth** — it defines how a
repo's directories, files, and classes are laid out. Every new repo in that
language is scaffolded from it (see §3, rule 9).

Use the shared vocabulary (app, module, component, tool) consistently — see
[VOCABULARY.md](https://github.com/valkyrjaio/.github/blob/26.x/VOCABULARY.md).

---

## 2. Core architectural principles

These hold in **every** language. Do not violate them in a port. [`PRINCIPLES.md`](convention/PRINCIPLES.md) gives each
one in full, with its reasons.

- **Every language works without cache.** A provider list holds constructed providers. Cache is a cold-start
  optimization, not a correctness requirement.
- **The framework has zero AST dependencies.** All source extraction and code generation lives in `sindri` (the build
  tool), never in the framework.
- **One data class per major component.** `sindri` aggregates every provider into one generated class for each.
- **Handler signatures are typed.** HTTP → `ResponseContract`, CLI → `OutputContract`, Queue → `JobResult`, gRPC →
  `ServiceResponseContract`, Listener → `any`. A route handler takes `(ContainerContract, RouteContract)`, and a listener
  handler takes `(ContainerContract, map<string, mixed>)`. The route is also set on the container before the handler
  runs. The request is reachable from the container only. A handler attribute is a **metadata marker only**, never an
  active registrar. See [`HANDLERS.md`](convention/HANDLERS.md).
- **`AppConfig` is the build tool entry point.** No `valkyrja.yaml`.
- **A component config holds only component-wide settings.** Each adapter gets its own config contract, which prefixes
  every property with the adapter name. The service provider publishes each contract as a separate container binding. See
  §4.
- **No provider-reference constants class.** A provider list constructs its providers inline, so that `sindri` can read
  them. Binding-_key_ constants files are a different thing. See §4.
- **A design must be expressible in every language.** Before a shape is settled, state how each port expresses it. See
  [`PORTS.md`](convention/PORTS.md).
- **Route middleware is appended, never deduplicated**, in every protocol, in the runtime collector and in `sindri`
  codegen. The same middleware scheduled twice at a stage runs twice. Never add `distinct` / `array_unique` /
  `!contains` to middleware collection.

Full detail: the component document for the component you are working in, and
[`README.md`](README.md).

---

## 3. Golden rules for every change

**Definition of done — non-negotiable, across the board, in every language and
every repo.** A change is not finished until, for the repo you touched:

- **Every code branch is tested** — _branch_ coverage, not just line coverage.
  Every path, guard, and error branch gets a test (use synthetic inputs to reach
  defensive guards that normal input can't). ("Branch" here means a code
  path, not a git branch.)
- **Every declared shape is tested.** Coverage cannot see a shape no test
  declares, so a syntax-tree reader that silently drops one still reports 100%. A
  construct an application can declare several ways gets a test for each way. See
  [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md).
- **All tests pass.**
- **Every CI check passes** — the _full_ gate (static analysis, formatting,
  architecture, migration, tests), never a subset.
- **Coverage is and stays 100%** — line _and_ branch. It must never drop.

### Coverage is per file, and you must measure it

The 100% rule is **per file, not an aggregate**, and it binds both directions:
every file you add is at 100% on its own, and every file you touch stays at
100%. A green gate is not proof, so read the coverage report yourself, per
file, before you call a change done. Code that genuinely cannot be covered is
excluded narrowly, in the coverage tool's own config, with a comment saying
why. The full rules: [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md).

Then:

1. **Port code and its tests together**, never as a later pass. Mirror the source
   repo's test layout and map the framework (e.g. PHPUnit → Vitest: `assertSame`
   → `toBe`, data providers → `it.each`, `setUp` → `beforeEach`).
2. **End every file with a trailing newline.**
3. **American English** in all prose and identifiers ("color", "normalize"), and
   **Simplified Technical English** in documentation prose, with a code example
   for every rule that has a code shape (see §8).
4. **Every source file carries the license header** (see §5).
5. **Target the right branch** (see §7) — a bug fix to existing code goes to the
   lowest affected `??.x` that the port supports, and everything else goes to
   `master`. A correction to an existing document counts as a bug fix. The
   `.github` repository and the `ci-*` repositories are the exceptions.
6. **Run the full CI gate** for the language you touched before considering the
   work done — exact commands are in your language's Layer-2 guide.
7. **One branch and one PR per change.** Create a new branch off the correct
   target branch, then commit with the `[Root] type:` message, push, and open a PR
   (base = that target branch) with the template filled out. **Ask for
   confirmation before committing, before pushing, and before opening the PR.**
   Keep each branch/PR small and atomic. A new component is more than one
   change, and the contracts land in their own pull request first. See §7.
8. **Cross-language changes propagate.** If a change affects more than one port,
   make it in every affected language in the _same_ batch (code and tests
   together). Open each PR standalone, and never cross-link the siblings. See
   §7.
9. **New repos are scaffolded from the language's `template` repo** — the source
   of truth for repo layout and file/class structure. Start from it; never
   hand-assemble a repo's structure. Your Layer-2 guide names the template repo.
10. **Never comment transient state.** A comment in code or config must stay
    true indefinitely, so a temporary condition never goes in a comment.
    Automation rewrites values, not the prose around them, so the comment
    becomes an assertion that is now false. Put the explanation in the PR
    description instead ([`PR_DESCRIPTION.md`](convention/PR_DESCRIPTION.md)). The squash
    merge writes the description into git history as the commit body, so
    nothing is lost. Full rules, the decision-or-condition test, and examples:
    [`COMMENTS.md`](convention/COMMENTS.md).
11. **Update the documentation in the same pull request.** A change to behavior,
    to configuration, or to a public API also updates every document that
    describes it. The component's `README.md` is the usual one.
    Never leave the documents for a later sweep.
    **The documentation is part of the definition of done.** A pull request that
    changes an env constant, a config property, a container binding, or a
    contract is not complete while a `README.md` still lists the old one.
    A breaking change on `master` also adds its entry to the upgrade guide. See
    [`UPGRADE_GUIDES.md`](convention/UPGRADE_GUIDES.md). The reasons:
    [`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md#keep-a-document-true).
12. **A workflow caller in GitHub Actions obeys the organization's rule on
    secrets.** The rule forbids `secrets: inherit` and states what a caller
    passes instead. The rule governs every repo, because each repo has its own
    callers in `.github/workflows/ci.yml`. Read the rule before you add or edit
    a caller:
    [`AGENTS.md` in `valkyrjaio/.github`](https://github.com/valkyrjaio/.github/blob/26.x/AGENTS.md).
13. **A comment states what the code cannot show.** Keep a comment to one or
    two lines: the constraint, the invariant, or the reason the obvious
    approach fails. Density is itself a defect. Comment the one line in ten
    that needs a comment. Full rules and examples:
    [`COMMENTS.md`](convention/COMMENTS.md).
14. **A doc comment states what the method does, and it stays true for every
    override.** A doc comment describes the method, not one implementation of
    the method, because every override inherits the comment. Keep the inherited
    block as it is when you override a method; change only the parameter and
    return annotations. Implementation detail never goes in a doc comment.
    Inside a body, clear code takes no comment. A comment there explains what is
    unclear, or why the code does something this particular way. Rule 10
    describes the same failure for a comment that states a current condition;
    rule 13 limits how much a comment says. Full rules and examples:
    [`COMMENTS.md`](convention/COMMENTS.md).
15. **A type declaration carries no doc comment.** A class, a contract, a
    trait, an enum, and a struct explain themselves:
    [`STRUCTURE.md`](convention/STRUCTURE.md) encodes the kind in the name and the
    segment, and each method's doc comment — one sentence that
    enhances the signature, plus the annotations — states what the type does.
    The one exception is a test fixture's one-line block, which says what the
    fixture is for. Full rules and examples: [`COMMENTS.md`](convention/COMMENTS.md).
16. **Verify a claim before you write it.** A sentence about another file is a
    claim, and you check a claim rather than assert it. Open the file, and read
    the code the sentence describes. This governs a comment, a `README.md`, a
    pull request description, and a review reply. The reason:
    [`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md#keep-a-document-true).
17. **Know how a call fails before you wrap it.** Name each way the call fails
    before you write the guard. A call reports a failure through a return
    value, through a warning, and through a throwable. A call can also do part
    of the work and report the count instead of a failure. Handle each one. A
    guard written from memory handles the failure the author remembered. See
    [`REVIEWS.md`](convention/REVIEWS.md#review-your-own-diff-before-you-push)
    for an example.
18. **Push work that is ready to review.** Review your own diff before you push
    it. See §7.

---

## 4. Naming conventions (identical across languages)

### Throwables / exceptions

Recursive collision rule: `Valkyrja*` → `ComponentName*` → `SubComponent*`, and
prepend parent names until the name **collides with nothing a caller sees beside
it**. A name that reads as a component of its own takes the prefix even where the
framework holds that name once.

- All base and categorical exceptions are **abstract**; only concrete, specific
  exceptions are thrown.
- Every component always ships `ComponentRuntimeException` and
  `ComponentInvalidArgumentException`, even if currently unused.
- Each language maps the framework base onto its native root — see the Layer-2
  guide (e.g. Java extends `IllegalArgumentException`; TypeScript extends `Error`
  and sets `this.name`).

Detail: [`THROWABLES.md`](convention/THROWABLES.md).

### Providers

The same recursive shape, and the test stays framework-wide uniqueness, which a
throwable's does not — the forcing function is the single generated data-cache
file that references providers from many components at once. Identical names
collide where that file imports the classes by their simple names at the top.
Every port uses the same unique names, also one whose generated file avoids the
collision.

Pattern: `ComponentName[SubComponent]TypeProvider`, where `Type` is one of
`Component` (the aggregator of a component or of a subcomponent), `Service`
(container bindings), `HttpRoute`, `CliRoute`, `GrpcRoute`, `QueueRoute`,
`Listener`. Examples: `HttpServerComponentProvider`,
`HttpServerServiceProvider`, `CliServerCliRouteProvider`. App-defined overrides
prepend `App`/`User` (e.g. `AppHttpServerServiceProvider`), never bare
`HttpServerServiceProvider` or `ServiceProvider`.

### Contracts

Interfaces are suffixed `Contract` (`ContainerContract`, `RouterContract`) and
live in a `Contract/` (or `.contract`) subpackage. The concrete implementation
takes the bare name (`Container`, `Router`); shared behavior goes in an
`Abstract/` base.

### Application entry points

Entry points are grouped by **protocol**, and the runtime goes in the **class name**, in the framework and in the starter
apps. The default entry keeps the bare name `App`, and a runtime entry is `<Runtime>App`:

- **Framework** — `<Protocol>/Application/Entry/App`, and `<Protocol>/Application/Entry/<Runtime>/<Runtime>App` for a
  runtime that needs its own server. What the entries share is in `Entry/Abstract/App` and
  `Entry/Abstract/WorkerApp`. Cli has only `Entry/App`.
- **Starter app and `template`** — the runtime entry sits beside `App` in the protocol module, with no directory of its
  own: in PHP, `App\Http\App` and `App\Http\OpenSwooleApp`.

**Never name a runtime entry `App` inside a runtime directory** (`App\Http\OpenSwoole\App`). Queue tells its entries
apart by **who initiates a delivery**: the entry for a sent job is `PushApp`, and each processor that a
runtime polls gets a `<Runtime>App` over the abstract `PullApp`.

[`APPLICATION.md`](component/application/APPLICATION.md#entry-points) gives the reasons, and
[what each entry holds](component/application/APPLICATION.md#each-entry-builds-its-own-protocols-application).
Where a language needs its own spelling, `language/<name>/README.md` gives it.

### Structure taxonomy (enforced)

A class's _kind_ is encoded three ways at once — its **name suffix**, the
**segment** (namespace/package/directory) it lives in, and its **modifier** —
and all three must agree, bidirectionally. An architecture check in the gate of
each port verifies the spec. For `Abstract`, `Enum`, and `Trait` the segment
carries the meaning, so the name must not repeat it — an abstract `Stream` is
`Abstract\Stream`, never `AbstractStream`. `language/<name>/CONVENTIONS.md`
gives the per-language spelling. The full table, the test-class rules, the author-docblock
rule, and the examples:
[`STRUCTURE.md`](convention/STRUCTURE.md).

### What a data object holds

A data object holds data and the behavior of its own state. A message, a model,
an entity, a type, and a config are all data objects. A data object does not
hold a static method: a **factory** takes construction, a **support class**
takes a calculation or a rendering, and an **enum** is exempt. One static
method stays on the data object — a named constructor that returns its own
type. A contract declares no static method, in any port. The full rules, the
examples, and the replacement for static metadata:
[`STATIC_METHODS.md`](convention/STATIC_METHODS.md).

### Component config

A component gets one `ComponentNameConfigContract` for the settings that
apply to the whole component, and each adapter gets its own
`ComponentName<Adapter>ConfigContract`. The component config does not hold
the adapter configs, and an adapter contract prefixes every property with
the adapter name. When two components would declare the same property for
the same adapter, the component whose domain the adapter belongs to keeps
the bare name and every other one carries its own component name, in every
property of that contract. Compare the names with every component name
removed. An adapter only one component configures never reaches the rule,
and neither do two components that name nothing alike, which is why
`MailMailgunConfigContract` holds `$mailgunDomain` and
`ViewPhpConfigContract` holds `$phpPath`. A subcomponent name counts as the
adapter name, because `Client` names a subcomponent of Http and of Queue
alike, so each of those carries its own component name too. These rules do
not reach an application config. A contract whose settings have a usable
default has a default implementation that drops the `Contract` suffix.

A component whose subcomponents configure separately gets one contract for
each of them, and an adapter of that subcomponent carries an adapter name as
well, so the extra name tells the two apart. A contract lives in the
`Data\Contract\` segment of whatever it configures, and a default
implementation lives in the `Data\` segment beside it. A contract with no
usable default gets none, and the service provider throws instead of binding
one. The service provider publishes each contract as its own container
binding. The full rules and examples:
[`COMPONENT_CONFIG.md`](convention/COMPONENT_CONFIG.md).

### Method naming

The prefix on a method name tells a reader what the method does, and whether the caller's
own value changes. `validate` reports a failure, `isValid` returns a boolean, `parse`
changes the argument, `getParsed` returns a copy, `set` modifies the host, and `with`
returns a clone.

Two per-language caveats matter most. Most languages cannot honor the in-place
convention for an immutable type. **Go reports a failure with a returned
`error`, not a throw**, so a Go signature carries an extra return value.

The prefixes, and how the languages differ: [`METHOD_NAMING.md`](convention/METHOD_NAMING.md).
"Method names" in `language/<name>/CONVENTIONS.md` gives the detail of each language.

### Route attributes

A route attribute declares one argument for each field of the route it builds. The route
data class is the one statement of what a route holds, so the attribute adds no argument
the route cannot hold. A field the framework derives takes no argument, and a composed
field takes one argument for each of its parts. The handler is one of those arguments, and
it is optional, because a convenience attribute declares the same field. A convenience
attribute declares one field apart from the route attribute, and the port reads both
spellings into the one field. An application must name the handler on one attribute or
the other.

Three rules generate every attribute name, so a port chooses no name for itself. An
attribute that builds a data class takes that class's name, an attribute that declares one
field takes that field's name, and an attribute that declares a fixed value of a field
takes that value's name. A port spells the argument list its own way, and the argument
names stay the route's.
**A language that cannot hold the value holds a reference to it**, so Java spells a
handler as the class and the method name.

The document names no component's own attribute or data class, because a rule that
carries a real name goes false when that name changes. The rules and the per-language
spelling: [`ATTRIBUTES.md`](convention/ATTRIBUTES.md).

### Binding-key constants

Per-component constants files (never one central file). The key is modeled on
how the port imports the class: the source file's directory path, written the
way that language writes a namespace, with the `Contract` segment removed
because the class name ends in `Contract` already. The key is therefore
language-specific — TypeScript writes
`Valkyrja.Container.Manager.ContainerContract`, and Go and Python write
`valkyrja.container.manager.ContainerContract`. PHP holds `::class`
strings, Java holds `.class` objects, Go/Python/TypeScript hold string
literals. Detail: [`CONTAINER_BINDINGS.md`](convention/CONTAINER_BINDINGS.md).

### Shell scripts

A repository in every language holds shell. A CI helper, a pre-commit hook, and
a script under `.github/ci/scripts/` are all shell, and every script runs under
`bash`. The rules:

- Use `[[ ]]` for a test, never `[ ]`.
- Give every `case` a default branch.
- Write a local variable in `lower_case`.
- Put a list of arguments in an array, never in a string.
- Give every suppression a reason.
- Match the `set` line to how the workflow runs the script.

SonarCloud and `shellcheck` enforce most of these rules.

Warning: shell inside a GitHub Actions `run:` block is invisible to both tools,
so a rule goes unenforced until the shell moves into a `.sh` file. That is a
reason to put the work in a script, not a reason to relax the rule.

The rules and their examples: [`SHELL_SCRIPTS.md`](convention/SHELL_SCRIPTS.md).

### Port order for a new component

The dependency order a port builds in is in
[`PORT_PARITY.md`](convention/PORT_PARITY.md), which supersedes the older
`Container → Event → Application → CLI → HTTP → Bin` sequence.

---

## 5. License header (every source file)

Every file begins with the header (comment syntax adapted per language), and
languages that support it declare strictness first (PHP `declare(strict_types=1);`,
TypeScript `strict` via tsconfig, Java UTF-8 + JSpecify nullness):

```
This file is part of the Valkyrja Framework package.

Copyright (c) 2016-present Melech Mizrachi

Released under the MIT License. See LICENSE.md for details.
```

The first line names the package, and each repository has its own identifier for
it. `COPYRIGHT_HEADER.md` in the `.github` repo holds the identifier for every
repository, and it is the source of truth for the header. The two lines that
follow it are the same in every repository and in every language.

The year is 2016, because the first commit in `valkyrja-php` dates to October
of 2016. Every repository uses that year, including a port that a later year
created, because each port is a translation of the same work. `LICENSE.md`
states the same year.

Other cross-language style: override methods are marked (`#[Override]` /
`@Override` / `noImplicitOverride`), and contracts are interfaces. A method does
one unit of work, and no method holds a loop inside a loop. Open classes,
overridable steps, and the limits on a method:
[`EXTENSIBILITY.md`](convention/EXTENSIBILITY.md).

---

## 6. Testing (shared shape)

Every framework repo mirrors the same test taxonomy — the layout is consistent
across languages and must be preserved in ports:

| Kind           | Holds                                                              |
| -------------- | ------------------------------------------------------------------ |
| **Unit**       | one class in isolation; path mirrors the `src` path                |
| **Functional** | boots the app / exercises several units together                   |
| **Fixtures**   | reusable doubles used _by_ tests, named `*Fixture` (never `*Test`) |
| **Abstract**   | base test cases (not themselves tests)                             |

### The test root

The taxonomy above is nested under a **dedicated test root**, so tests are never
siblings of the framework's own namespaces: PHP `Valkyrja\Tests\`, TypeScript
`tests/Tests/`, Java `io.valkyrja.tests.`. The segment matters most where the
namespace is a global identifier — without it, `io.valkyrja.fixtures.http.routing`
reads exactly like a framework package.

**Go is the only permitted deviation.** The convention of Go puts a test beside its
source (`*_test.go`, in the same package or its `_test` sibling), and only a test
there can use an unexported name. So Go has no separate test root. Its reusable
doubles still live in a `fixtures` package mirroring the source tree, with the
`*Fixture` suffix. No other port may drop the test root.

One narrow carve-out applies to languages with package-private access: a test that
genuinely needs it sits in the source package instead, and only that test. PHP has
no such concept, so its tree is uniform; Java's guide names the exception.

Rules that hold everywhere: unit-test paths mirror `src`; test classes/files use
the language's test-name convention; reusable doubles are production-shaped
classes in `Fixtures`, never named like tests. **Every code branch is tested, all
tests and the full CI gate pass, and coverage is 100% (line and branch) — per
file, for every file added or touched — and never drops** — see the Definition of
done in §3, which also states that a green gate is not proof of coverage, and
says how an unreachable line may be excluded. Per-code-shape recipes and
coverage gotchas:
[`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md). `language/<name>/TESTING.md`
gives the directory paths, the test framework and the form of each PHPUnit call.

---

## 7. Branch, commit, push & open a PR

Every change lands on its own branch as a pull request. **Ask for confirmation
before each write action — committing, pushing, and opening the PR** (creating
the branch needs no prompt). Per change:

1. **Branch** off the correct target branch with a `prefix/…` name (see **Branch
   names** below; e.g. `feature/contextual-bindings`).
2. **Commit** — after confirmation — using the `[Root] type:` message format.
3. **Push** the branch — after confirmation, and after you review your own
   diff. See **Push work that is ready to review** below.
4. **Ask whether to add the `claude-review` label**, and add it only if the user
   says so. See **Asking for a review** below.
5. **Open a PR** — after confirmation — with its **base set to that same target
   branch** and the PR template filled out (see below). Open a labeled pull
   request as a draft. See **Asking for a review** below.

Keep each branch and PR small and atomic — one focused change per PR.

Commits and PR titles carry a **root** for where the change lands and a **type**
for what kind of change it is — neither may restate the other. Full rules, the
root kinds, and worked examples:
[`COMMIT_CONVENTION.md`](convention/COMMIT_CONVENTION.md). The essentials:

```
[Root] type: Message.                 [Root] type!: Message.
[Root] type(#123): Message.           [Root] type(#123)!: Message.
```

- **Working-branch commit** — single line, trailing period required; the issue
  reference is permitted but not required. The period marks a ledger entry on a
  working branch; a permanent subject line takes none, which covers both the
  squashed PR title and any direct push to a protected branch.
- **PR title** — **no** trailing period, and the issue reference is required
  when an issue exists. The root and the type are chosen for the whole change,
  so neither has to match any one branch commit. The release bump reads the
  type on the title, and never the type on a branch commit. A change that adds
  a capability or marks the public API as deprecated takes `feat` or
  `deprecate` on the title. A change that breaks a public contract takes `!` on
  the title, even when no branch commit carries the marker.
- **Types:** `feat`, `fix`, `deprecate`, `docs`, `test`, `refactor`, `perf`,
  `style`, `build`, `ci`, `chore`, `revert`. Append `!` before the colon on
  anything that breaks a public contract. No type marks a change as automated —
  git records the author already.
- **Roots** are an **open vocabulary** governed by two rules: a root names a
  _thing_, never a kind of change or the actor that made it; and a root is never
  the repo's own identity (`[PhpCsFixer]` says nothing inside the phpcsfixer repo,
  everything inside the framework). That second rule is positional — `[Http]` is a
  root here because HTTP lives here. Examples: a module (`[Http]`), a concept
  (`[Provider]`, `[Middleware]`), `[Dependency]`, an external tool (`[Composer]`,
  `[PhpCsFixer]`), a port (`[Java]`), `[Git]` / `[Workflow]` / `[GitHub]` /
  `[Process]`, a version line (`[26.x]`), a release version (`[v26.6.1]`). Module
  roots take their source directory's spelling (`[Orm]`, not `[ORM]`). Expect the
  vocabulary to grow — when a repo has a thing worth naming, name it.
- **Breadth is not a root.** A change touching 20 modules is still about something —
  renaming every component throwable is `[Throwable]`, not `[All]`. One level down,
  the same logic replaces stacking: middleware across HTTP and CLI is
  `[Middleware]`, not `[Http][Cli]`. If no single root fits, the change is doing too
  much; split it. Stack only to narrow in a cross-language repo (`[Java][Http]`).
- There is no `[Documentation]`, `[Deprecation]`, or `[Tests]` root — the types
  carry that, which frees the root to name what the change is actually about,
  including on `ci` and `test` work (`[Http] ci:`, `[Container] test:`).
- **Root casing is exact** — write each root exactly as listed above; initialisms
  stay uppercase (`[CI]`, `[GitHub]`), never `[Ci]` / `[Github]`.
- The type is not decoration: `feat`, `deprecate`, and `!` drive the middle
  version component and everything else is a patch, so the type you choose is
  what determines the next release. See [`VERSIONING.md`](convention/VERSIONING.md).
- No body / co-author lines unless explicitly asked. This governs the commits
  _you_ write; the squash merge takes its subject from the PR title and its body
  from the PR description, which is why that description is where durable
  explanation belongs (see §3, rule 10).
- **The PR description is permanent** — the squash merge writes it into git
  history as the commit body. The description follows the
  [PR template](https://github.com/valkyrjaio/.github/blob/26.x/.github/PULL_REQUEST_TEMPLATE.md),
  it holds the what and the why, and it keeps no sentence the diff already
  shows. Full rules:
  [`PR_DESCRIPTION.md`](convention/PR_DESCRIPTION.md).

### Push work that is ready to review

**A push says the change is ready to review.** Warning: each push to a labeled pull request spends one review round.
Review the diff yourself first, and read the branch's commits too. Look for these:

- a claim you did not check (§3, rule 16)
- a test that passes for a wrong implementation
  ([`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md#a-test-cannot-take-its-expected-value-from-the-code-under-test))
- a document that this change, or a later commit on the branch, made false (§3, rule 11)
- a line that breaks a documentation rule
- a fix that answers part of the finding it came from, because a finding that lists criteria is a checklist
- a commit that reverses an earlier commit on the branch
- a failure of the call you wrapped that no guard handles (§3, rule 17)

**Apply a fix in the context of the whole change.** Read the whole file, and read the earlier commits on the branch. Say
in the commit message when a commit reverses an earlier one.

**Write the prose last**, when the code stops moving, and read it again before the push that carries it.

[`REVIEWS.md`](convention/REVIEWS.md#review-your-own-diff-before-you-push) has the reasons and the examples.

### Asking for a review

The `claude-review` label starts an automated review of the pull request. **Ask
the user before you add it, the same way you ask before a commit, a push, and a
pull request.** A review spends the user's own Claude subscription, so the user
decides, not you. Never add the label because the change looks worth reviewing.

The review starts only when the label is on the pull request at the event
that triggers it. The trigger listens for `opened`, `ready_for_review`,
`synchronize`, and `reopened`.

Warning: `gh pr create --label` adds the label after the pull request opens.
The `opened` event can arrive without the label, and the review then skips.

Open the pull request as a draft. Add the label. Then mark the pull request
ready. The `ready_for_review` event carries the label, so the review runs once:

```bash
gh pr create --draft --base master --title "…" --body-file …
gh pr edit 123 --add-label claude-review
gh pr ready 123
```

A label added to a pull request that is already open is read on the next push,
or when a draft is marked ready.
To start a review before then, close the pull request and reopen it:

```bash
gh pr close 123 && gh pr reopen 123
```

The label stays until it is removed. Each later push reviews the change again, so
tell the user that a labeled pull request keeps costing usage while the label is
on.

### Answering a review

**A pull request that carries the `claude-review` label is not done when it opens. It is done when the review has reported
and every finding has an answer.** The label is a request you made, so the findings are work you asked for. Wait for the
review, which runs after the other checks and can take many minutes.

Warning: a finding can be wrong. **Verify each one against the code and the documentation before you act on it.** Each
finding gets one of three answers:

- **The finding is right.** Read the fix back against the finding, in the context of the whole change. Review the fix and
  run the checks, then push it and resolve the thread in the same turn. Do not wait for the reviewer to confirm.

  A fix that answers a finding is a change, so **it gets the review**. The local review and the full check gate both still
  apply. What the review answer removes is the confirmation prompt before the push, and the second cold draw — nothing
  else.

- **The finding is wrong, or you disagree.** Leave the thread open and reply with the evidence. The user decides, not you.
- **The finding is right and out of scope.** Leave the thread open, open an issue, and reply with the number.

Warning: never resolve a thread to clear the list. Resolve a thread only when the change answers it.
[`REVIEWS.md`](convention/REVIEWS.md#answer-every-finding) has the reasons.

The REST API cannot resolve a thread. Read the thread ids, then resolve each one
the change answers:

```bash
gh api graphql -f query='mutation { resolveReviewThread(input: {threadId: "PRRT_kwDOH…"}) { thread { isResolved } } }'
```

Resolving is an action on the pull request, so it uses the same account a push
uses.

### Current working branch

[`PULL_REQUESTS.md`](convention/PULL_REQUESTS.md#the-target-branch) holds these rules with their reasons.

- **New work goes to `master`.** A `??.x` branch takes only bug fixes to existing code. A correction to an existing
  document counts as a bug fix.
- **Fix a bug on the lowest affected `??.x` branch that the port supports**, and on `master` when the port supports none.
  A repository that is not a port, such as this one, uses the version lines that at least one port supports.
  [`VERSION_SUPPORT.md`](convention/VERSION_SUPPORT.md) says which version lines each port supports. Open one pull
  request for the bug. The cherry-pick workflow copies the merged fix to every higher supported branch and to `master`. A
  pick that conflicts opens a pull request of its own, and a person resolves it.
- **The `.github` repository is an exception.** Its latest `??.x` branch takes every change.
- **The shared `ci-*` repositories are the other exception.** A bug fix there targets the lowest affected `??.x` branch
  that a repository still pins.

**Always `git fetch` before you branch.** The check below is not satisfiable from
memory: `origin/<branch>` is a local cache, so comparing against it without
fetching compares against whatever was true the last time you fetched. A stale
remote-tracking ref reports "up to date" and a branch cut from it silently starts
from old code — the conflict does not surface until later, on an open PR, and
every review round trip until then is against the wrong base.

So, in order: `git fetch`, then confirm the target branch is not behind its remote
(or the branch it should track); if it is behind, update it — or confirm with the
user how to proceed — and only then create the branch or worktree. Fetch **every
time you start a branch**, not once per session: another agent's PR, a release, or
a dependency-bump job may have merged while you were working, and in these repos
they frequently do.

### Branch names

`prefix/descriptive-name`, kebab-case. When an issue tracks the work, include it:
`prefix/ISSUE-{number}-descriptive-name` (e.g. `fix/ISSUE-123-header-normalization`).
The change type sets the prefix: `fix/`, `improvement/`, `feature/`, `deprecation/`, `breaking/` or `docs/`. A
correction to a document takes `docs/`, and the base branch of a bug fix. The change type also sets the base branch, as
the rules above say, and the `.github` and `ci-*` repositories take theirs from the exceptions above. In every other
repository, a breaking change targets `master` (unless a bug fix — open issue first).
[`PULL_REQUESTS.md`](convention/PULL_REQUESTS.md#the-target-branch) has the table.

### Contracts land first

[`PULL_REQUESTS.md`](convention/PULL_REQUESTS.md#contracts-land-first) holds the whole rule, with an example of a stack.

- **A component lands as two pull requests or more.** The contracts pull request lands first, and it adds nothing else.
  An implementation pull request stacks on it, and its base is the contracts branch.
- **Split a large component further**, with both pull requests for each sub-component. A contracts pull request bases on
  the target branch, unless it needs a contract that another contracts pull request adds. Two sets of contracts that
  reference each other land in one contracts pull request, and their implementations still land as two.
- **A contract, an enum, a constant holder and a throwable contract** belong in the contracts pull request. A concrete
  exception belongs in the implementation pull request that throws it. For any other file, ask whether it declares the
  shape that a caller programs against, or does the work.
- **A contracts pull request adds no test**, because a contract has no executable line. An enum case that holds a method
  is the exception, and the same pull request adds its test.
- **A pull request that adds no contract is one pull request**, such as a new adapter behind an existing contract or a
  bug fix.

### Cross-language changes

If a change affects more than one language port, make it in **every affected language in the same batch**, code and tests
together, and never as a deferred follow-up. Open one PR per language repo.

**Warning: never cross-link the sibling PRs**, because a reader then takes a commit or an issue of one PR for part of the
other. Report the sibling list to the person who asked for the batch, and keep the list out of the Description.
[`PULL_REQUESTS.md`](convention/PULL_REQUESTS.md#cross-language-changes) has the detail.

Full detail:
[CONTRIBUTING.md](https://github.com/valkyrjaio/.github/blob/26.x/CONTRIBUTING.md).

---

## 8. Documentation style — Simplified Technical English

Write documentation prose in **ASD-STE100 Simplified Technical English (STE)**,
the controlled English of aerospace maintenance manuals. Contributors whose first
language is not English read these documents, and so do coding agents. Each group
fails on the same input — long sentences, passive voice, ambiguous
pronouns, and one idea written two ways. STE removes that input.

The essentials: one instruction per sentence, the active voice, one term for one
thing, and a repeated noun instead of an ambiguous pronoun. Write a full
sentence, and give a dash-joined afterthought its own sentence. Include a
sentence only when it changes what the reader does or decides. In the
architecture repository, state what a port must do, never what a port has, lacks
or plans. A shared document names a language only for an exception, with its
reason. Every rule that has a code shape gets a generic code example, and the
example in a shared document shows PHP. Write an example, never a copy of the
source. When you edit an existing document, rewrite the paragraph you touch, not
the whole file.

The scope, the writing rules, the selection rule, the rule on the state
of a port, the rule on a count, the rule on where a statement belongs, the rule for a pointer, and
the rules for code examples:
[`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md).

---

## 9. Where to read more

The repository holds four document directories:

| Directory     | Holds                                                   |
| ------------- | ------------------------------------------------------- |
| `component/`  | one lowercase directory per component                   |
| `convention/` | a rule that holds across every component and every port |
| `language/`   | how each language implements the architecture, and why  |
| `upgrade/`    | one upgrade guide per major version                     |

A component's directory holds its contract, `<NAME>.md`, and `README.md`, the
master copy of that component's README, which every port carries. The test
vectors live in [Forseti](https://github.com/valkyrjaio/forseti), as
[`TEST_VECTORS.md`](convention/TEST_VECTORS.md) says. A protocol
component also holds one directory for each subcomponent, with the master copy of
that subcomponent's README. "How it is organized" in the repository
[`README.md`](README.md) covers each entry.

A contract carries no code example, because an example in one language becomes
the spelling a port copies instead of the contract it must satisfy. The examples
live in that component's `README.md` in each port, copied from the master.

[Read before you start](#read-before-you-start) names the documents of `convention/` for each kind of work, and the
repository [`README.md`](README.md#conventions) lists every one of them.

The component that the work touches has its own document:

- [`APPLICATION.md`](component/application/APPLICATION.md) — boot, entry points and config
- [`CONTAINER.md`](component/container/CONTAINER.md) — registration and resolution
- [`EVENT.md`](component/event/EVENT.md) — dispatch and listeners
- [`HTTP.md`](component/http/HTTP.md) · [`CLI.md`](component/cli/CLI.md) ·
  [`GRPC.md`](component/grpc/GRPC.md) · [`QUEUE.md`](component/queue/QUEUE.md) — the protocols
- [`BIFROST.md`](component/bifrost/BIFROST.md) — the bridges between two components
- Every other component has a document too, grouped as a reading order in
  [`README.md`](README.md)

The language has these documents:

- `language/{name}/AGENTS.md` — the Layer-2 agent guide for that language
- `language/{name}/PROVIDER_CONTRACTS.md` — full contracts + examples
- `language/{name}/README.md` — port notes, and the index of the documents of that language
- `language/{name}/CONVENTIONS.md` — the layout, the method names, the overridable steps and the segments
- `language/{name}/CI_TOOLS.md` — the tools, the reason for each one, the settings and the gate
- `language/{name}/TESTING.md` — the test tree, the recipes and the coverage
- `language/{name}/RELEASING.md` — what the release of that port adds, where the port has the document
