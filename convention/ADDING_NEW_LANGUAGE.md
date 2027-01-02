# Adding a New Language Port

A practical, end-to-end playbook for bringing Valkyrja to a new language —
covering everything from studying the existing ports, to the architecture
documents, to the `template` repo, to the reusable CI workflows and rulesets in
`.github`, to the framework/build-tool repos themselves.

> **How to read this.** The body (§0–§9) is written to be **language-agnostic** —
> it describes the process and the invariants that hold for _any_ port.
> [§10](#10-what-differs-between-the-ports) compares the
> ports where a language changes a step. Write what you find for your own language
> in `language/<lang>/`, with the reason.

---

## 0. Mental model — what actually gets created

A language port is not one repo; it is a **set of repos plus org-level wiring**.
Before touching anything, understand the moving parts:

| Piece                  | Where it lives                                       | Purpose                                                                                    |
| ---------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| **Architecture docs**  | `architecture/language/<lang>/`                      | Layer-2 decisions, provider contracts, agent guide                                         |
| **Template repo**      | `valkyrjaio/project-template-<lang>`                 | The scaffold every new repo of that language is cloned from                                |
| **Reusable workflows** | `valkyrjaio/.github/.github/workflows/_*-<lang>.yml` | The CI + release machinery every repo calls                                                |
| **Ruleset**            | `valkyrjaio/.github/rulesets/<lang>/`                | Required-status-check branch protection                                                    |
| **Framework repo**     | `valkyrjaio/valkyrja-<lang>`                         | The runtime (zero AST/build deps)                                                          |
| **Build tool repo**    | `valkyrjaio/sindri-<lang>` (naming varies)           | Dev-only cache generator (AST / compiler API)                                              |
| **Application repo**   | `valkyrjaio/application-<lang>` (naming varies)      | The runnable example app users clone; wired against the _published_ framework + build tool |
| **Entry adapters**     | `entry/*` in the framework repo                      | Server adapters for the language's ecosystem                                               |
| **Org config**         | `SUPPORTED_LANGUAGES` var, org secrets               | Publishing credentials, language enablement                                                |

**The documents in `projects/` and `convention/` are the reference.** When any port disagrees with them on
structure, naming, or tests, the port is the defect.
For a _new_ language, first pick the **closest existing port** to crib from — a
statically-typed/compiled language mirrors the compiled ports; a
dynamic/interpreted one mirrors the interpreted ports. The `template` repos of all
languages are near-identical in shape, so **diffing two of them is the fastest way
to learn the skeleton**. Then diff the closest port's **three "real" repos** the same
way — `template` shows the bare skeleton, `application` shows a fully-wired runnable app,
and `sindri` shows the code-gen — so you see the same conventions at three levels of
completeness before you write a line.

---

## 1. Phase 0 — Study and decide (before writing any code)

Read these in the architecture repo, in order: `README.md`,
[`AGENTS.md`](../AGENTS.md) (cross-language canon), [`PORTS.md`](PORTS.md),
[`THROWABLES.md`](THROWABLES.md), [`CONTAINER_BINDINGS.md`](CONTAINER_BINDINGS.md),
[`HANDLERS.md`](HANDLERS.md), [`DATA_CACHE.md`](DATA_CACHE.md),
[`COMPONENT_CONFIG.md`](COMPONENT_CONFIG.md),
[`projects/sindri`](../projects/sindri/README.md), [`STATIC_METHODS.md`](STATIC_METHODS.md),
[`TESTING_METHODOLOGY.md`](TESTING_METHODOLOGY.md), then the closest language's
`language/<lang>/` folder.

Then **decide and write down** (these become the Layer-2 docs in Phase 1):

- **Package root / namespace** and the **casing convention** for the whole tree.
- **How code is shared across repos.** Every component repo contributes into one
  shared namespace; decide the language's mechanism for that (module/package
  system, namespace declaration, etc.). Get it right from repo #1 or you will
  refactor every repo later. _(Some ecosystems have a subtle rule here — see
  [§10](#10-what-differs-between-the-ports).)_
- **Contracts mechanism** (native interface vs an abstract-base equivalent). Keep
  the `*Contract` name suffix regardless.
- **Binding keys — string constants vs class/type references.** Decided by the
  language's _import semantics_: **any language where merely naming a class forces
  its module to load must use string-constant keys**; only languages with a
  compile-time constant reference (no load) may use references. Get this wrong and
  the cold-start / cache design breaks.
- **Throwable hierarchy → native roots.** Map the abstract branches onto the
  language's native exception/error roots. Keep the parity name suffix — _though
  the suffix word itself can differ per language (see [§10](#10-what-differs-between-the-ports))._
- **Structure-taxonomy segment spelling.** The taxonomy (`Contract`, `Provider`,
  `Factory`, `Constant`, `Exception`/error, `Throwable`, `Abstract`, `Enum`,
  `Type`, …) is defined in [`STRUCTURE.md`](STRUCTURE.md). Spell each segment in the
  language's idiom, and **escape any segment that collides with a reserved word or
  a standard-library name** (a trailing underscore is the established convention).
  Drop segments for constructs the language lacks.
- **Attributes** — whether the port reads them. No port has to
  ([`PORT_PARITY.md`](PORT_PARITY.md#attributes-are-not-part-of-the-baseline)). In a port that
  does, the handler marker is **inert metadata**, never a self-registrar.
- **Build tool AST strategy** — which parser/analyzer the build tool uses.
- **Build tool packaging / distribution** — how the build tool ships as a runnable
  CLI (bundled script, compiled binary, published console-entry, …) and how the
  `application` and every other repo invoke it.
- **Generated-file seeding** — the build tool emits per-app cache files that are
  gitignored; decide how a fresh clone stays green (ship `.example` twins + the
  ecosystem's install hook that copies them into place).
- **Deployment model / entry adapters** — the server story and whether a
  CGI/serverless mode exists.

> ⚠️ **Verify any "load-bearing" language feature actually exists and is stable
> today.** Before you lean on a feature, confirm it's real and shipped; prefer
> designs that stay correct _without_ the optimistic feature. ([§10](#10-what-differs-between-the-ports)
> has an example.)

---

## 2. Phase 1 — Architecture docs (`architecture/language/<lang>/`)

These are **Layer-2** guides — the per-language deltas from the cross-language
canon. Create the folder with:

- **`README.md`** — the implementation notes of the port: the key language decisions,
  the throwables, the deployment models, and each place where the language needs its own
  answer.
- **`PROVIDER_CONTRACTS.md`** — the provider contract interfaces with real code
  examples (component/service/route/listener providers, data classes). A port that reads
  attributes shows the handler markers too.
- **`CONVENTIONS.md`** — the layout, the method names, the overridable steps, and the
  spelling of each segment.
- **`TESTING.md`** — the test tree, the base cases, the fixtures, and how the port
  measures the coverage.
- **`CI_TOOLS.md`** — the tools, the reason for each one, the settings and the gate.
- **`RELEASING.md`** — what the release of the port adds to the shared documents. Write it only when
  the port adds something.
- **`AGENTS.md`** — the Layer-2 agent guide. It holds a summary, and it names the
  document to read for each task. Follow the sibling structure exactly:
  _Layout & naming_ → _Exceptions_ (a summary of `README.md`) → _Structure taxonomy_ (a summary of
  `CONVENTIONS.md`) → _Tests_ (a summary of `TESTING.md`) → _CI tools_
  (a summary of `CI_TOOLS.md`) → _CI gate_ → _language-specific notes_ (a summary of `README.md`).
- **`PORT_PARITY.md`** — the baseline the port reaches, in `convention/`.

Then **update the shared docs** so the language is discoverable:

- Add the language to each table in `convention/` that compares the languages. The tables
  of [`PORTS.md`](PORTS.md) are the first ones. Write the decisions of the
  port in `language/<name>/README.md`, with the reason for each one.
- Add its package names to [`PACKAGE_NAMING.md`](PACKAGE_NAMING.md).
- Add its doc link to the language lists in the top-level `README.md` and
  [`AGENTS.md`](../AGENTS.md).

> **Keep the docs internally consistent.** Names drift over time and per-language
> docs fall behind. When you add a language, reconcile stale names and broken
> doc-links across _all_ of that language's files, and make sure the
> cross-language canon and the Layer-2 doc agree — **the canon wins; fix the
> Layer-2 doc.**

---

## 3. Phase 2 — The `template` repo (`project-template-<lang>`)

This is the first concrete artifact and the source of truth for repo/file/class
structure. Clone a sibling `template` and translate it.

**Top-level metadata** (near-identical across languages): `AGENTS.md` (a thin
pointer to the two canonical guides), `README.md`, `VERSION.md` (`vNN.0.0`),
`CHANGELOG.md`, `LICENSE.md`, `.editorconfig`, `.gitattributes`, `.gitignore`,
plus the language's version pin.

**Root manifest as a facade.** The root build/package file exposes a **shortcut
per CI tool** that delegates into that tool's directory. The mechanism is
whatever the ecosystem offers — a scripts block, a dedicated task runner, or a
`Makefile`. **The reusable workflows call these shortcuts by name, so the names
are a contract.**

**Per-tool CI isolation under `.github/ci/<tool>/`.** The cornerstone convention:
**each tool gets its own dependency manifest and committed lockfile, with any
installed dependencies gitignored** — so tools never share dependency versions.
Some ecosystems have no per-repo installed-deps directory (a global cache
instead), and one tool can cover several roles from one directory — see [§10](#10-what-differs-between-the-ports).

**Choose the tool set** to cover the roles of
[`CI_TOOLS.md`](CI_TOOLS.md#role-categories), mapping from the closest existing
port:

- **Lint / format**
- **Type / static analysis**
- **Architecture** (segment/naming enforcement)
- **Limits on a method** ([`EXTENSIBILITY.md`](EXTENSIBILITY.md#length-and-complexity))
- **Security**
- **Dead code**
- **Tests + coverage**
- **Migration / codemods** (optional)
- **Mutation testing** (on a schedule, never on a pull request)

**Every role except migration and mutation testing needs a check in the gate.**
Where no ready tool exists, write the check in the port. Some languages cover
several roles with one tool, collapsing multiple CI jobs into one (see [§10](#10-what-differs-between-the-ports)).

**Placeholder source + info file.** A placeholder source namespace with an info
class carrying `VERSION` and `VERSION_BUILD_DATE_TIME` (the release workflow
rewrites these). Use `.gitkeep` to hold otherwise-empty dirs.

**Test skeleton.** Mirror the cross-language test taxonomy (unit / functional /
fixtures / abstract) plus an abstract base test case — _adapted to the language's
idiom (some ecosystems co-locate tests rather than using a parallel tree; see
[§10](#10-what-differs-between-the-ports))_. **If the coverage gate can't pass an empty suite, add one tiny smoke
test** so a freshly-cloned template is green.

**Workflows** (`.github/workflows/`): `ci.yml` (calls the `_*-<lang>.yml`
reusables), `update-dependencies.yml`, `release-new-version.yml`,
`create-version-branch.yml`, `rebase-from-master.yml`, `rebase-to-master.yml`,
`cherry-pick-commits.yml`, `restore-branch-from-backup.yml`. The callers
reference the language-agnostic reusables and the language-specific
`_*-<lang>.yml`. Let pinning follow (see Phase 3 ordering note, and §8 on
automatic ref-pinning).

**VALIDATE THE GATE LOCALLY before committing.** Run the full CI gate through the
root facade on the actual template. This is the one part you _can_ verify without
GitHub Actions, and it catches the real bugs (lint rules that fight idiomatic
code, empty-suite coverage failures, task-runner env/path wiring). Don't skip it.

---

## 4. Phase 3 — Reusable workflows in `.github`

> **Base branch:** branch from `NN.x` (e.g. `26.x`) in `.github`, and open the pull
> request into `NN.x`. Every repository pins a release cut from that branch. New
> work in the language's own repositories targets `master`, and a bug fix there
> targets the lowest affected `NN.x` that the port supports. Until the port
> supports a version line, a bug fix targets `master` too. A bug fix in a `ci-*`
> repository always targets the lowest affected `NN.x` that a repository pins.

**Tool workflows** — one `_<tool>-<lang>.yml` per CI tool. Mirror a sibling.
Every one follows the same shape:

1. `workflow_call` with a toolchain-version input, a `ci-directory`, and a
   required `paths` (dorny/paths-filter `ci`/`files` keys).
2. checkout → generate app token (for PR comments) → `dorny/paths-filter` →
   "restore CI code from base if only source changed" → set up the toolchain
   **with caching keyed on the lockfile** → run the tool **via the root facade
   shortcut** → post/clear a PR comment on failure/success.
3. `name: Z Reusable <Tool>` — the **`Z ` prefix is mandatory** (sorts reusables
   to the bottom of the Actions list; a workflow enforces the convention).

**The release chain** — reuse the agnostic building blocks, only port the
language-specific pieces:

- Reuse as-is: `_get-version`, `_get-version-for-release`, `_update-version-files`,
  `_release`.
- Port: `_create-<lang>-release.yml`, `_create-<lang>-version-branch.yml`,
  `_version-branch-<lang>.yml`, `_check-outdated-<lang>-dependencies.yml`,
  `_update-<lang>-info-files.yml`, `_update-<lang>-dependencies.yml`, and (if the
  ecosystem publishes — see below) `_<lang>-release-<registry>-publish.yml`.
- The info-file and version-branch workflows rewrite the version into the info
  file **and**, if the manifest carries a version field, the manifest. _(Some
  ecosystems encode the major version in the module path rather than a manifest
  field — see [§10](#10-what-differs-between-the-ports).)_

**Publishing varies wildly by ecosystem** — plan for one of:

- **Token-based** — store a registry token as an **org secret**; the publish
  workflow reads it. Note the tool's expected env var often differs from the
  secret name.
- **OIDC / trusted publishing** — no stored secret; short-lived credential via
  `id-token: write`.
- **No publish step at all** — some ecosystems serve packages straight from the
  git tag, so there is no publish reusable, no credential, and no publish job.

When a publish workflow exists it has **no caller in `.github`** — it is wired as
a second **`publish` job (`needs: release`)** in each _framework/package_ repo's
`release-new-version.yml`, **not** in the template (templates omit it). See the
existing framework repos for the pattern, and [§10](#10-what-differs-between-the-ports) for the ecosystems.

**Concurrency discipline (when multiple agents work in `.github` at once).** Keep
each language branch **additive**: add `_*-<lang>.yml` and `rulesets/<lang>/`. The
real rule for shared files (e.g. `_enforce-repo-settings.yml`): **don't co-edit a
shared file that has _live_ concurrent work touching it.** If a parallel port is
still in flight on that file, do your shared-file edit as a separate later PR; if
that port has already merged and never touched the file, bundling the edit into
your PR is fine. When the local clone is shared with another agent, **work in a
dedicated `git worktree`** off `NN.x` so your branch/index can't collide.

**Ordering note.** The template (Phase 2) references reusables that don't exist
until this phase. Either order works: build the template first and accept its
GitHub CI is red until the reusables merge (fine — you validated the gate
locally), or build the reusables first.

---

## 5. Phase 4 — Rulesets and enforcement

**Create `rulesets/<lang>/Required <Lang> PR Checks.json`** by mirroring a
sibling. Key fields:

- `name: "Required <Lang> PR Checks"`, `enforcement: active`, conditions include
  `~DEFAULT_BRANCH` and `refs/heads/??.x`.
- `required_status_checks` contexts use the format **`"<Job Name> / <Job Name>"`**
  — the caller's job `name` and the reusable's job `name` must match. Include one
  context per CI job (however many the language's tooling produces).
- **Omit `id`** for a new ruleset. On apply, tooling strips to
  `{name, target, enforcement, conditions, rules, bypass_actors}` and matches by
  `name`, so `id`/`source` are cosmetic.

**Two wiring points — you need both:**

1. **`_create-repo.yml`** applies `rulesets/<lang>/` to **new** repos
   _automatically_, gated on the repo-name suffix being in the org
   **`SUPPORTED_LANGUAGES`** variable. Confirm the language suffix is in that var.
2. **`_enforce-repo-settings.yml`** applies rulesets to **existing** repos via
   **hardcoded per-language blocks**. Add a `[[ "$REPO_NAME" =~ -<lang>$ ]]` block
   mirroring the existing ones. This is a **shared-file edit** — apply the
   concurrency rule from §4.

**Document the checks for contributors.** `.github/CONTRIBUTING.md` has a
_Running CI Locally_ section with a per-language subsection. Fill in the
subsection of your language with a table of each CI check and the local command
that runs it via the root facade. This is the human-facing twin of the ruleset's
required status checks; **the two lists must stay in sync** (same checks, one
for machines, one for humans).

The repo-name **suffix** (e.g. `-python`, `-go`) is load-bearing for both
detection points — pick it in Phase 0 and use it consistently in every repo name.

---

## 6. Phase 5 — Framework, build tool, and adapter repos

With the scaffolding in place, port the runtime and its dev tooling. All three repos
below are **cloned from the `template`** and inherit its root facade, per-tool CI
isolation, and workflow set.

**Repo release ordering (chicken-and-egg).** The build tool depends on the _published_
framework, and the `application` (Phase 6) depends on the _published_ framework **and**
build tool. So the natural order is **framework → build tool → application**. During
development, don't wait on releases: wire the downstream repo to the local upstream with
a composite/workspace build (the same pattern the adapters use — see
[`GRPC.md`](../projects/valkyrja/grpc/GRPC.md), under "The adapter"), verify it compiles and greens,
then release upstream and bump the pin.

### Framework repo (`valkyrja-<lang>`)

- **Component port order:** the dependency tiers in
  [`PORT_PARITY.md`](PORT_PARITY.md).
- **Port code and tests together**, mirroring the source repo's test layout and
  mapping the framework (PHPUnit → the target's runner). Target **100% coverage**
  (branch where the language/tooling supports it — see [§10](#10-what-differs-between-the-ports)).
- The framework repo is **runtime-only, zero AST/build deps**; all code-gen lives
  in the dev-only build tool.
- If the ecosystem publishes, the framework repo's `release-new-version.yml` gets
  the two-job structure (`release` + `publish`), unlike the template.
- Add `entry/*` server adapters per the deployment decision.

### Build tool repo (`sindri-<lang>`)

The build tool is the **dev-only cache generator** that keeps the framework AST-free: it
statically analyzes an application and emits pre-computed data classes the framework loads
at boot, so dispatch needs **zero reflection**. It is **itself a Valkyrja application** —
it uses the framework's own container and CLI — so it is built from the `template` like any
other repo and depends on the _published_ framework. It reads the framework's provider
contracts, and the attributes in a port that has them.

- **Pipeline shape** (mirror the module layout the component's document defines): `Ast/` — readers that
  parse (never execute) the app's `Config`, walk the provider tree
  (component/service/route/listener providers), and read the routes of each protocol,
  returning immutable result/data types. A port that reads attributes also has a reader for
  the route/param/middleware attributes. `Generate/` — the
  orchestrator that drives read → generate; `Generator/` — one generator per output cache
  file; plus its own `Cli/Command`, `Provider`, `Constant`, and `Throwable` trees.
- **What `sindri generate <config-path>` does:** read the app `Config` → walk its providers
  → extract container bindings, per-protocol routes, and event listeners → emit the cache
  data classes (one per concern: container, event, and each protocol's routing) that
  **extend the framework's base data classes**. Write **only when content changes** so a
  no-op run is clean.
- **Read, never execute.** The tool works from source/AST, so it must resolve imports and
  class→file references itself; it tolerates only the simple literal shapes the providers
  actually use (arrays/objects of class references). This is what lets it run before the
  app is runnable.
- **The AST engine is per-language.** Which parser/analyzer and code-emitter the
  tool uses (e.g. a compiler-API wrapper vs. the stdlib AST module vs. an analysis
  framework) is a language decision recorded in Phase 0 and detailed in `language/<lang>/README.md`.
- **Distribution.** Ship it as a runnable CLI via a `bin`/console entry (some ecosystems
  bundle to a single self-contained executable; others expose an installed console
  script) so every consuming repo invokes it by the same command name through the root
  facade.

### Entry adapters

Add `entry/*` server/worker adapters per the deployment decision — thin translation
layers over the published framework plus a native driver/server library, per
[`ADDING_A_MODULE.md`](ADDING_A_MODULE.md) §Adapters.

---

## 7. Phase 6 — The application starter repo (`application-<lang>`)

The `application` repo is the **runnable example app** users clone to start a project — a
GitHub "template" repository. It is **not** the `template` repo: `template` is the minimal
structural source-of-truth every repo is cloned from; `application` is a fully-wired,
working app that demonstrates the framework end-to-end. Build it **after** the framework
and build tool (it depends on **both**, published), cloning the sibling `application` and
translating it.

**Per-protocol sub-app anatomy.** The app is organized into one sub-app per protocol (see
[`ADDING_A_MODULE.md`](ADDING_A_MODULE.md)). Each sub-app mirrors the same shape:

- **`App`** — the entry class, extending the framework's protocol entry (HTTP/CLI/…).
- **`Config`** (+ a committed **`Config.example`** twin) — namespace, base path, version,
  data path/namespace, and the registered component providers.
- **`Controller/`** — example controllers, plus an `Abstract` base extending the
  framework's controller. `Cli/` additionally has **`Command/`** examples.
- **`Provider/`** — the component/service/data/route provider set that wires the sub-app.
- **`Data/`** — the **generated** cache classes (container, event, routing) that the build
  tool emits, each with a committed **`.example`** twin.

**Generated-file seeding.** The generated `Config` and `Data/*` are gitignored; commit
`.example` twins and an install hook (per the Phase 0 decision) that copies each `.example`
into place on a fresh clone, so the app type-checks/tests green before the build tool is
ever run. Expose **`sindri:<proto>` regen shortcuts** through the root facade (one per
sub-app `Config`) that re-run the build tool to refresh the cache after providers/routes
change.

**CI & tests.** Keep full `.github/ci/<tool>/` isolation and the workflow set at parity
with the `template`. Tests are the mirrored unit tree at **100% coverage** **plus
functional tests that boot the full app** and drive each protocol end-to-end (per
[`TESTING_METHODOLOGY.md`](TESTING_METHODOLOGY.md)); reusable controllers/commands are
fixtures.

---

## 8. Cross-cutting conventions (apply everywhere)

- **Definition of done:** every code branch tested, all tests pass, the _full_ CI
  gate green, coverage 100% (line and branch where supported) and never dropping.
- **Every source file** carries the license header; every file ends with a
  trailing newline; American English throughout.
- **Commits:** `[Root] type: Imperative description.` (trailing period) — see
  [`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md). For adding a whole language's
  workflows the sibling history uses the **language root** (e.g. `[Go] feat:`);
  the very first commit of a brand-new repo stays `[Initial] Initial commit.`,
  which needs no type since it is pushed directly and never sits in a PR.
- **PR titles:** the root and the type of the whole change, plus `(#123)` when
  an issue tracks the work, **no** trailing period. Neither the root nor the
  type has to match any one branch commit. The release bump reads the type on
  the title, and never the type on a branch commit. A change that adds a
  capability or marks the public API as deprecated takes `feat` or `deprecate`
  on the title. A change that breaks a public contract takes `!` on the title,
  immediately before the colon, even when no branch commit carries the marker.
  Fill the PR template (Description, Types of changes, Changes — bold path —
  em dash — what changed).
- **Branch targeting:** a bug fix to existing code, or a correction to an
  existing document → lowest affected `NN.x` that the port supports; everything
  else, and every fix in a port with no supported `NN.x` → `master`. The
  `.github` repository takes new work on `NN.x`, and a `ci-*` repository takes
  bug fixes there (see Phase 3). Branch prefixes:
  `feature/`, `improvement/`, `fix/`, `docs/`.
- **Ask before each write action** — before committing, before pushing, before
  opening a PR (creating a branch needs no prompt).
- **Template workflow-ref pinning is automatic.** Pin the template's `_*-<lang>.yml`
  refs to the current `.github` release SHA as the siblings do; regardless of what
  you pin to, `_update-workflow-refs.yml` rewrites every `valkyrjaio/.github/...@<ref>`
  (any ref, including `@master`) to the latest release SHA and opens a PR in each
  consuming repo on every `.github` release. So you never hand-maintain these.

---

## 9. Master checklist

**Phase 0 — decide**

- [ ] Read the architecture canon + the closest existing language's `<lang>/`
- [ ] Namespace root + casing; cross-repo namespace-sharing mechanism
- [ ] Contracts mechanism; binding-key strategy (string vs reference)
- [ ] Throwable→native-root mapping; taxonomy segment spelling + escapes
- [ ] Handler/metadata mechanism; build-tool AST strategy; deployment model
- [ ] Build-tool packaging/distribution; generated-file seeding (`.example` + install hook)
- [ ] **Verify every "load-bearing" language feature actually exists today**

**Phase 1 — architecture docs**

- [ ] `architecture/language/<lang>/{README,CONVENTIONS,PROVIDER_CONTRACTS,TESTING,CI_TOOLS,AGENTS}.md`
- [ ] Add the language to each table in `convention/` that compares the languages, and its names to `PACKAGE_NAMING.md`
- [ ] Add the doc link to the language lists in `README.md` and `AGENTS.md`
- [ ] Reconcile stale names / broken links; canon vs Layer-2 agreement

**Phase 2 — template repo**

- [ ] Metadata + editor/git config + version pin
- [ ] Root facade with per-tool shortcut tasks
- [ ] `.github/ci/<tool>/` isolation (manifest + committed lockfile, deps ignored)
- [ ] Placeholder source + info file; test skeleton (+ smoke test if needed)
- [ ] Every workflow that §3 lists
- [ ] **Run the full gate locally and make it green**

**Phase 3 — .github reusables** _(branch off `NN.x`; worktree if shared)_

- [ ] `_<tool>-<lang>.yml` per tool (`Z Reusable` names, lockfile-cached)
- [ ] Release chain + `_update-<lang>-dependencies.yml` + publish workflow (if any)
- [ ] Registry credential decided; org secret named (if publishing)
- [ ] Additive branch; shared-file edits per the concurrency rule; PR into `NN.x`

**Phase 4 — rulesets & enforcement**

- [ ] `rulesets/<lang>/Required <Lang> PR Checks.json` (contexts match job names)
- [ ] Language suffix in `SUPPORTED_LANGUAGES`
- [ ] `-<lang>$` block in `_enforce-repo-settings.yml`
- [ ] Fill in the `#### <Language>` section of `.github/CONTRIBUTING.md` (checks + local commands)

**Phase 5 — framework/build-tool/adapters** _(order: framework → build tool → application)_

- [ ] `valkyrja-<lang>` + `sindri-<lang>` from the template
- [ ] Ports in component order, code+tests together, 100% coverage
- [ ] The test vector harness package `ci-forseti-<lang>`, which passes the harness vectors before it runs any other vector ([`projects/forseti`](../projects/forseti/README.md))
- [ ] `parity.json`; every vector operation has a consumer ([`TEST_VECTORS.md`](TEST_VECTORS.md))
- [ ] `publish` job wired into the framework repo's `release-new-version.yml` (if publishing)
- [ ] Build tool: `Ast → Generate → Generator` pipeline; cache classes extend framework base
      data classes; `bin`/CLI distribution; depends on the _published_ framework
- [ ] `entry/*` adapters

**Phase 6 — application starter repo**

- [ ] `application-<lang>` from the template, against _published_ framework + build tool
- [ ] Per-protocol sub-apps (`App`, `Config`+`.example`, `Controller`(+`Abstract`), `Provider` set, `Data` cache, CLI `Command`)
- [ ] `.example` twins + install-hook seeding; `sindri:<proto>` regen shortcuts
- [ ] `.github/ci` + workflow parity with the template
- [ ] Unit tests at 100% + functional tests that boot the app end-to-end

---

## 10. What differs between the ports

Each row is a question that a new port answers, and the answers of the ports that
are an exception. The documents of each language give the reason and the detail.

| Question                                                        | The exception                                                                                                                                                                                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| How do several repositories share one namespace?                | [Python](../language/python/CONVENTIONS.md#the-namespace-package) needs an implicit namespace package, with no `__init__.py` at its root.                                                                                                        |
| Where does the major version live?                              | [Go](../language/go/RELEASING.md) holds it in the module path, so a new major rewrites each internal import.                                                                                                                                     |
| Does a release need a publish step?                             | [Go](../language/go/RELEASING.md) needs none, because the module proxy serves the git tag. [PHP](../language/php/README.md#key-language-decisions) needs none either, because Packagist reads the git tag.                                       |
| Which word ends the name of a throwable?                        | Go uses `Error` ([`THROWABLES.md`](THROWABLES.md)).                                                                                                                                                                                              |
| Does the package manager run the shortcuts of the root?         | [Python](../language/python/CI_TOOLS.md#run-a-tool) needs poethepoet, and [Go](../language/go/CI_TOOLS.md#run-a-tool) uses a `Makefile`.                                                                                                         |
| Does each tool install its dependencies in the repository?      | [Go](../language/go/CI_TOOLS.md#run-a-tool) has a global module cache, and [Java](../language/java/CI_TOOLS.md#run-a-tool) and [Kotlin](../language/kotlin/CI_TOOLS.md#run-a-tool) use the cache of Gradle. So no dependency is there to ignore. |
| Does one tool fill several roles?                               | [`golangci-lint`](../language/go/CI_TOOLS.md#why-these-tools) fills most of the static roles in Go, so they share one job and one check of the ruleset. Ruff in Python and ESLint in TypeScript fill several roles too.                          |
| Does a lint rule reject a name that parity needs?               | [`revive`](../language/go/CI_TOOLS.md#why-these-tools) does in Go, and [Ruff](../language/python/CI_TOOLS.md#why-these-tools) (`N818`) does in Python. Disable the rule, and keep the name.                                                      |
| Where do the tests live?                                        | Go holds a test beside its source ([`TESTING_METHODOLOGY.md`](TESTING_METHODOLOGY.md#2-test-organization)).                                                                                                                                      |
| Does the coverage tool measure branches?                        | Go reports statements only ([`TESTING_METHODOLOGY.md`](TESTING_METHODOLOGY.md#2-test-organization)).                                                                                                                                             |
| Does the coverage gate pass without a test?                     | pytest fails, so the [Python](../language/python/TESTING.md) template must hold a test. In [Go](../language/go/TESTING.md#coverage) the gate of the template passes, because it holds constants only.                                            |
| Which segment is a reserved word?                               | `type` in [Go](../language/go/CONVENTIONS.md#structure-taxonomy), and `abstract` and `enum` in [Java](../language/java/CONVENTIONS.md#structure-taxonomy). Kotlin uses the names of Java, for parity. Each takes a trailing underscore.          |
| Does the design need a feature that the language does not ship? | [Python](../language/python/README.md#why-not-a-lazy-import) has no implicit lazy import, so no design relies on one.                                                                                                                            |
