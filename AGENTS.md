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

These hold in **every** language. Do not violate them in a port.

- **Every language works without cache.** A provider list holds **constructed
  providers**, so the framework can walk the provider tree and register everything
  at runtime, and `sindri` can read the same construction expression statically
  and resolve the type from it. Cache is a cold-start optimization, not a
  correctness requirement.
- **The framework has zero AST dependencies.** All source extraction and code
  generation lives in `sindri` (the build tool), never in the framework.
- **One data class per major component.** `sindri` aggregates every provider
  into one generated class for each major component — container, event, HTTP,
  CLI, Queue and gRPC. The framework loads one object per component at
  boot.
- **Handler signatures are typed.** Handlers are explicit
  typed closures — HTTP → `ResponseContract`, CLI → `OutputContract`, Queue →
  `JobResult`, gRPC → `ServiceResponseContract`, Listener → `any`. A route
  handler takes `(ContainerContract, RouteContract)`, and a listener handler
  takes `(ContainerContract, map<string, mixed>)` because a listener has no
  route. The route is also set on the container before the handler runs, so it is
  reachable both ways; the request is reachable from the container only.
  A handler attribute is a **metadata marker only**, never an active registrar.
  Detail:
  [`HANDLERS.md`](convention/HANDLERS.md).
- **`AppConfig` is the build tool entry point.** No `valkyrja.yaml`. The app
  config class already lists the component providers; `sindri` reads it via AST.
- **A component config holds only component-wide settings.** Each adapter
  gets its own config contract, and a default implementation when its
  settings have a usable default. The component's service provider publishes
  each contract as a separate container binding. A component config that
  holds every adapter config forces an application to construct
  configuration for adapters that the application never uses. An adapter
  contract prefixes every property with the adapter name, so one application
  config class can implement several adapter contracts. See §4.
- **No provider-reference constants class.** A provider list constructs its
  providers inline so `sindri` can read the construction expression and resolve
  the type from it. A constants class holding provider references would hide that
  expression. (Binding-_key_ constants files are a different thing, and are fine
  where the language needs them — see §4.)
- **A design must be expressible in every language.** A solution that depends on
  a feature only one language has is not a design. Before a shape is settled,
  state how each port expresses it. The rule and its worked example:
  [`PORTS.md`](convention/PORTS.md).
- **Route middleware is appended, never deduplicated.** Across every protocol
  (HTTP, CLI, gRPC, Queue), both the runtime collector and `sindri` codegen _append_ each
  registered middleware in order — they never dedupe. If the same middleware is
  scheduled twice at a stage it runs twice (including the qualified- vs
  simple-name spelling of one class); a duplicate is the developer's bug, not the
  framework's to silently fix, and the generated cache must mirror reflection
  exactly. Never add `distinct` / `array_unique` / `!contains` to middleware
  collection.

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
    describes it. The component's `README.md` is the usual one, because each
    component documents its configuration and its container bindings there.
    Never leave the documents for a later sweep.
    A document that describes the old behavior is worse than no document,
    because the reader trusts it. This is the same failure that rule 10
    describes for a comment: the file now asserts something that is false. A
    later sweep also loses the reason for each edit, because the sweep is one
    large commit that no longer sits next to the change it explains.
    **The documentation is part of the definition of done.** A pull request that
    changes an env constant, a config property, a container binding, or a
    contract is not complete while a `README.md` still lists the old one.
    A breaking change on `master` also adds its entry to the upgrade guide. See [`UPGRADE_GUIDES.md`](convention/UPGRADE_GUIDES.md).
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
    pull request description, and a review reply. Warning: a wrong claim
    outlives wrong code, because the next reader trusts prose and does not
    check it.
17. **Know how a call fails before you wrap it.** Name each way the call fails
    before you write the guard. A call reports a failure through a return
    value, through a warning, and through a throwable. A call can also do part
    of the work and report the count instead of a failure. Handle each one. A
    guard written from memory handles the failure the author remembered. See
    §7.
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

Entry points are grouped by **protocol**, and the runtime goes in the **class
name**. The framework and the starter apps follow the same rule, so a runtime
entry has the same name in both. The default entry keeps the bare name `App`,
and a runtime entry is `<Runtime>App`.

**Framework — the protocol's `Application` subcomponent holds the entries.** A
runtime that needs its own server gets a directory, and the class inside it
carries the runtime's name:

```
Http/Application/Entry/
├── App                         ← default, in-core
├── Abstract/
│   ├── App                     ← what every entry of the protocol shares
│   └── WorkerApp               ← what a persistent runtime shares
├── OpenSwoole/OpenSwooleApp
├── RoadRunner/RoadRunnerApp
└── FrankenPhp/FrankenPhpApp
```

Grpc and Queue each have the same `Application/Entry/` tree, and a protocol
added later takes it too. Cli has only `Entry/App`, because a Cli process runs
one command and exits. Java spells the tree
`http.application.entry.netty.NettyApp` and
`http.application.entry.jetty.JettyApp`, over an
`http.application.entry.abstract_.WorkerApp` that extends
`http.application.entry.abstract_.App`.

**Starter app and `template` — the protocol module holds the entries.** The
app's axis is the protocol module, which owns `Config`, the controllers, the
routing data, and the providers. Only the server driving them differs, so the
runtime entry sits beside `App`, with no directory of its own:

|         | PHP                      | Java                |
| ------- | ------------------------ | ------------------- |
| default | `App\Http\App`           | `app.http.App`      |
| variant | `App\Http\OpenSwooleApp` | `app.http.JettyApp` |

**Never name a runtime entry `App` inside a runtime directory**
(`App\Http\OpenSwoole\App`). It yields several entries named `App` inside one
protocol. The variant axis is also not always an adapter. Queue tells its
entries apart by **who initiates a delivery**. The entry for a sent job is
`PushApp`, and each processor that a runtime polls gets a `<Runtime>App` over
the abstract `PullApp`. Each one needs a name inside the Queue entries.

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
`@Override` / `noImplicitOverride`), and contracts are interfaces. Open classes,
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

**A push says the change is ready to review.** Warning: each push to a labeled
pull request spends one review round, and a change that still moves spends
several. Each round reports the same kind of finding again. Review the diff
yourself first, against these guides, the way the reviewer reads it.

Read the diff for these, because a self-review finds them and a compiler does
not. Read the branch's commits for the reversal below:

- **A claim you did not check.** See §3, rule 16.
- **A test that passes for a wrong implementation.** See
  [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md) §1.
- **A document that this change made false.** A `README.md`, a design document,
  or a doc comment describes behavior that the diff changed. A later commit on
  the branch also moves the code under prose that an earlier commit wrote. See
  §3, rule 11.
- **A line that breaks a documentation rule.** The writing rules, the selection
  rule, and the rules for code examples, in
  [`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md).
- **A fix that answers part of the finding it came from.** A finding that lists
  criteria is a checklist. Read the fix back against the list before you resolve
  the thread.
- **A commit that reverses an earlier commit on the branch.** The diff shows
  the net text and not the reversal.
- **A failure of the call you wrapped that no guard handles.** See §3, rule 17.
  One call reports several failures, and each one takes a guard. This example
  writes the guards for the two the return value reports:

  ```php
  // fwrite returns false for a failed write, and a count below the length for
  // a partial write.
  $written = fwrite($stream, $data);

  if ($written === false) {
      throw new ComponentStreamWriteException('The stream write failed');
  }

  if ($written < strlen($data)) {
      throw new ComponentStreamWriteException('The stream wrote part of the data');
  }
  ```

**Apply a fix in the context of the whole change.** A finding quotes a few
lines. An author who reads only those lines lands a fix in a file that earlier
fixes already changed. The fix then reverses an earlier decision, or it
falsifies prose an earlier commit wrote. Read the whole file, and read the
earlier commits on the branch. Say in the commit message when a commit
reverses an earlier one.

**Write the prose last.** A `README.md` paragraph, a doc comment, and the pull
request description each describe code. Each one goes stale when the code
moves, so write each one when the code stops moving. Read each one again before
the push that carries it.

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

**A pull request that carries the `claude-review` label is not done when it
opens. It is done when the review has reported and every finding has an
answer.** The label is a request you made, so the findings are work you asked
for.

Wait for the review. It runs after the other checks, and a busy organization can
hold it for many minutes. A pull request left the moment it opens is a pull
request whose findings nobody reads.

Warning: a finding can be wrong. **Verify each one against the code and the
documentation before you act on it.** A reviewer that states a fact you can check
has given you something to check, not something to obey. A wrong finding that you
"fix" makes the change worse, and it teaches the next reader that the wrong
statement was right.

Each finding gets one of three answers:

- **The finding is right.** Read the fix back against the finding, in the
  context of the whole change. Review the fix and run the checks, then push it
  and resolve the thread in the same turn. Do not wait for the reviewer to
  confirm. See **Push work that is ready to review** above.

  A fix that answers a finding is a change, so **it gets the review**. The local
  review and the full check gate both still apply. What the review answer removes
  is the confirmation prompt before the push, and the second cold draw — nothing
  else. A fix pushed straight from the editor is how a round ends up reporting
  the fix's own defect.

- **The finding is wrong, or you disagree.** Leave the thread open and reply with
  the evidence. The user decides, not you.
- **The finding is right and out of scope.** Leave the thread open, open an
  issue, and reply with the number.

Warning: never resolve a thread to clear the list. An open thread means open
work, and resolving one that the code does not answer hides it. Resolve a thread
only when the change answers it.

The REST API cannot resolve a thread. Read the thread ids, then resolve each one
the change answers:

```bash
gh api graphql -f query='mutation { resolveReviewThread(input: {threadId: "PRRT_kwDOH…"}) { thread { isResolved } } }'
```

Resolving is an action on the pull request, so it uses the same account a push
uses.

### Current working branch

New work goes to `master`, and the next year's `??.x` branch is cut from it. A
`??.x` branch takes only bug fixes to existing code. A correction to an existing
document counts as a bug fix.

Fix a bug on the lowest affected `??.x` branch that the port supports, and open one
pull request for it. The cherry-pick workflow copies the merged fix to every higher
supported branch and to `master`. A pick that conflicts opens a pull request of its
own, and a person resolves it. See [`BRANCH_PROMOTION.md`](convention/BRANCH_PROMOTION.md).

Fix a bug on `master` when the port supports no affected `??.x` branch.
[`VERSION_SUPPORT.md`](convention/VERSION_SUPPORT.md) says which version lines each
port supports. A repository that is not a port, such as this one, uses the version
lines that at least one port supports.

The `.github` repository and the shared `ci-*` repositories are the exceptions,
because the other repositories pin their stable releases, and a stable release is
cut only from a `??.x` branch. The latest `??.x` branch of `.github` takes every
change. A bug fix in a `ci-*` repository targets the lowest affected `??.x` branch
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
The change type sets both the `prefix` and the PR's base branch. The `.github` and
`ci-*` repositories take their base branch from the exception above:

| Change type     | Target (base) branch                                              | Branch prefix  |
| --------------- | ----------------------------------------------------------------- | -------------- |
| Bug fix         | Lowest affected `??.x` that the port supports, otherwise `master` | `fix/`         |
| Improvement     | `master`                                                          | `improvement/` |
| New feature     | `master`                                                          | `feature/`     |
| Deprecation     | `master`                                                          | `deprecation/` |
| Breaking change | `master` (unless a bug fix — open issue first)                    | `breaking/`    |
| Documentation   | The bug fix target for a correction, otherwise `master`           | `docs/`        |

### Contracts land first

A component lands as two pull requests or more, and the contracts land first:

1. A **contracts pull request** adds the contracts for a component, or for one
   sub-component, and nothing else.
2. An **implementation pull request** stacks on that contracts pull request, and
   it adds the classes that satisfy the contracts.

A port that carries a whole component in one pull request is too large to
review. A reviewer cannot read the full diff with care, so the review reports
style and misses the design. A contracts pull request is small, and it decides
the shape. A reviewer reads the contracts with no implementation in the diff,
and reviews the design on its own. The same reviewer then reads each
implementation against a contract that the project agreed already.

**Split further, per sub-component, when a component is large.** Each
sub-component then gets a contracts pull request and an implementation pull
request. A contracts pull request bases on the target branch, unless it needs a
contract that another contracts pull request adds. The stack for the Queue
component reads:

| Pull request                     | Branch                                       | Base                                         |
| -------------------------------- | -------------------------------------------- | -------------------------------------------- |
| Message contracts                | `feature/queue-message-contracts`            | `master`                                     |
| Message implementation           | `feature/queue-message`                      | `feature/queue-message-contracts`            |
| Middleware and routing contracts | `feature/queue-middleware-routing-contracts` | `feature/queue-message-contracts`            |
| Middleware implementation        | `feature/queue-middleware`                   | `feature/queue-middleware-routing-contracts` |
| Routing implementation           | `feature/queue-routing`                      | `feature/queue-middleware-routing-contracts` |

Warning: an implementation pull request bases on the contracts branch, not on
the target branch. GitHub moves the base to the target branch when the contracts
pull request merges.

```bash
# Right — the implementation pull request bases on the contracts branch.
gh pr create --base feature/queue-message-contracts \
  --title "[Queue] feat: Add the queue message implementation"
```

**What belongs in a contracts pull request.** The test is whether the file
declares the shape that a caller programs against, or whether the file does the
work:

- **A contract** — the contracts pull request. The contract is what the pull
  request is for.
- **An enum** — the contracts pull request. The cases are shared vocabulary, and
  an implementation depends on them.
- **A constant holder** — the contracts pull request. A binding key names a
  contract, so the key lands with the contract. See §4, _Binding-key constants_.
- **A throwable contract** — the contracts pull request. A caller catches the
  throwable contract, so the throwable contract is part of the shape.
- **A concrete exception** — the implementation pull request that throws it. The
  exception names a failure of one implementation.

**One contracts pull request carries two sets of mutually dependent contracts.**
Two sub-components can reference each other's contracts. The Queue middleware
contracts take a routing `RouteContract`, and HTTP has the same shape. Neither
set of contracts stands on its own, so one contracts pull request adds both. The
two implementations still land as two pull requests.

**A contracts pull request does not move coverage.** A contract declares no
executable line, so a contracts pull request adds no test. The 100% rule in §3
does not block a contracts pull request, and coverage does not drop.

Warning: an enum case that holds a method is executable code. The same pull
request adds the test for that method.

**The rule governs a pull request that adds a contract.** A pull request that
adds no contract is one pull request, as before. A new adapter behind an
existing contract is one pull request, and a bug fix is one pull request.

### Cross-language changes

If a change affects more than one language port, make it in **every affected
language in the same batch** — never a deferred follow-up. A bug fixed in
one port that also exists in the others is fixed in those
at the same time, code and tests together. Open one PR per language repo.

**Warning: never cross-link the sibling PRs.** The cost of a cross-link is a
wrong merge. GitHub expands a PR reference inline, next to the commits and the
threads of the PR that holds it. A reader then reads a sibling's commit as a
commit on this PR. The same reader reads a linked issue as closed while it is
open. This project merged a PR early for that reason. Keep each PR standalone.
Report the sibling list to the person who asked for the batch, and keep the list
out of the Description.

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

Read these in order when starting or extending a port:

1. [`PORTS.md`](convention/PORTS.md) — the list of the ports, and how the languages differ
2. [`LIFECYCLE.md`](convention/LIFECYCLE.md) — the pipeline stages, their order and guarantees
3. [`STRUCTURE.md`](convention/STRUCTURE.md) — the structure taxonomy
4. [`THROWABLES.md`](convention/THROWABLES.md) — exception hierarchy
5. [`CONTAINER_BINDINGS.md`](convention/CONTAINER_BINDINGS.md) — binding keys & closures
6. [`HANDLERS.md`](convention/HANDLERS.md) — handler contracts
7. [`DATA_CACHE.md`](convention/DATA_CACHE.md) — provider contracts & cache generation
8. [`COMPONENT_CONFIG.md`](convention/COMPONENT_CONFIG.md) — the component config shape
9. [`SINDRI.md`](convention/SINDRI.md) — `sindri` implementation
10. [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md) — testing & 100% coverage
11. [`TEST_VECTORS.md`](convention/TEST_VECTORS.md) — the shared test inputs and expected results every port consumes
12. [`TEST_VECTOR_HARNESS.md`](convention/TEST_VECTOR_HARNESS.md) — the package that runs the vectors, the same in every language
13. [`PORT_PARITY.md`](convention/PORT_PARITY.md) — the baseline every port reaches
14. [`METHOD_NAMING.md`](convention/METHOD_NAMING.md) — method name prefixes
15. [`ATTRIBUTES.md`](convention/ATTRIBUTES.md) — what a route attribute declares, and what it is named
16. [`COMMENTS.md`](convention/COMMENTS.md) — what a comment may state
17. [`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md) — the writing rules for documentation prose
18. [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md) — package, registry, and source namespace names
19. [`SHELL_SCRIPTS.md`](convention/SHELL_SCRIPTS.md) — the rules for shell
20. [`COMMIT_CONVENTION.md`](convention/COMMIT_CONVENTION.md) — commit & PR title format
21. [`PR_DESCRIPTION.md`](convention/PR_DESCRIPTION.md) — what a pull request description holds
22. [`VERSIONING.md`](convention/VERSIONING.md) — version scheme & release automation
23. [`UPGRADE_GUIDES.md`](convention/UPGRADE_GUIDES.md) — the entry a breaking change adds
24. [`EXTENSIBILITY.md`](convention/EXTENSIBILITY.md) — open classes, overridable steps, and method limits

Then the component the work touches:

- [`APPLICATION.md`](component/application/APPLICATION.md) — boot, entry points and config
- [`CONTAINER.md`](component/container/CONTAINER.md) — registration and resolution
- [`EVENT.md`](component/event/EVENT.md) — dispatch and listeners
- [`HTTP.md`](component/http/HTTP.md) · [`CLI.md`](component/cli/CLI.md) ·
  [`GRPC.md`](component/grpc/GRPC.md) · [`QUEUE.md`](component/queue/QUEUE.md) — the protocols
- [`BIFROST.md`](component/bifrost/BIFROST.md) — the bridges between two components
- Every other component has a document too, grouped as a reading order in
  [`README.md`](README.md)

Then the port:

- `language/{name}/AGENTS.md` — the Layer-2 agent guide for that language
- `language/{name}/PROVIDER_CONTRACTS.md` — full contracts + examples
- `language/{name}/README.md` — port notes, and the index of the documents of that language
- `language/{name}/CONVENTIONS.md` — the layout, the method names, the overridable steps and the segments
- `language/{name}/CI_TOOLS.md` — the tools, the reason for each one, the settings and the gate
- `language/{name}/TESTING.md` — the test tree, the recipes and the coverage
- `language/{name}/RELEASING.md` — what the release of that port adds, where the port has the document
