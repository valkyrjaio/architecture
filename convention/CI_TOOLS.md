# CI Tools

This document states the roles of the gate, and how a port installs its tools.

**The gate of each port must have a check for each role**, except automated migration and mutation testing. A role with no
ready tool takes a check that this project writes.

**Mutation testing runs on a schedule, about once a week, and never on a pull request.** It reports each mutant that no
test detects, and it blocks no change.

**A tool that finds dead code can report the public API of a framework as unused.** Psalm, Vulture and Knip do, so the
port must declare the API to the tool, and the tool must read the tests too. The tools of Java, Kotlin and Go pass over
public code, so no tool of these ports finds unused public code.

---

## Dependency Isolation

Every CI tool is **isolated from application code and from every other CI tool**. Each tool:

- lives in its **own repository**, and is published as its **own package**
- is installed into its **own directory** in each repository that uses it, `.github/ci/<tool>/`, with a manifest and a lock
  of its own

**Why it is done this way.** A CI tool's dependency graph must never influence — or be constrained by — the
application's dependency graph. If CI tools were installed alongside application code, a tool's
transitive dependency could clash with, or force a downgrade of, a real application dependency; and two tools sharing one
graph could clash with each other. Giving every tool its own package **and** its own directory removes both classes of
conflict: each tool resolves against nothing but itself. This isolation — keeping CI dependencies from clashing with
application dependencies — is the original reason the tools were split apart in the first place, and it is the property
every alternative below is measured against.

### Rejected alternatives

- **One shared manifest for all CI tools** (a single `.github/ci/` project instead of per-tool directories) —
  **rejected.** It reunites every tool's dependencies into one resolver graph, reintroducing exactly the tool-vs-tool
  clash the split exists to prevent. Such clashes are _avoidable_ only if every tool is always kept perfectly up to
  date, but that is not a guarantee worth depending on — the isolated model makes the clash **structurally impossible**
  rather than merely unlikely.
- **Consolidating the per-tool repositories into a single CI repo** — **rejected**, for the same reason one level up. A
  _flat_ merge (one published package for the whole toolbox) would additionally force every consumer to pull tools it
  does not use, breaking pull-only-what-you-need. The only conflict-safe consolidation would be a monorepo that _still_
  publishes each tool as its own package via subtree splits; that preserves isolation but
  adds a split-publish pipeline whose overhead is not currently justified. The per-repo, per-package model stands until
  repository count becomes the dominant maintenance cost — and even then, only the monorepo-with-splits form is
  acceptable, never a flat merge.

---

## Role Categories

[`EXTENSIBILITY.md`](EXTENSIBILITY.md#length-and-complexity) states the limits on the length and the complexity of a method,
and the linter rule for each one. `language/<name>/CI_TOOLS.md` gives the setting.

| Role                         | Description                                                                    |
| ---------------------------- | ------------------------------------------------------------------------------ |
| **Architecture enforcement** | Validates the structure taxonomy and the dependency direction between packages |
| **Static analysis**          | Bug detection, type inference, code correctness without execution              |
| **Limits on a method**       | The length and the cyclomatic complexity of a method                           |
| **Security analysis**        | Vulnerability scanning, OWASP patterns, taint analysis                         |
| **Formatting**               | Code style and formatting — automated, enforced in CI                          |
| **Automated migration**      | Automated refactoring, version upgrades, deprecation removal                   |
| **Dead code detection**      | Unused exports, files, dependencies, variables                                 |
| **Testing**                  | Unit and integration test runner                                               |
| **Mutation testing**         | Changes the code in small steps, and reports each change that no test detects  |

Two tools can share a role, and one tool can fill several. `language/<name>/CI_TOOLS.md` names the tools of
the port, and says what each one does there.

---

## Summary by Role

A `—` means that the guide of the language names no tool for the role. The gate requires no tool for automated migration
and for mutation testing.

| Role                     | PHP                  | Java                           | Go                                 | Python                        | TypeScript              | Kotlin                |
| ------------------------ | -------------------- | ------------------------------ | ---------------------------------- | ----------------------------- | ----------------------- | --------------------- |
| Architecture enforcement | PHPArkitect          | ArchUnit                       | check on `go/analysis`             | check on `ast`, import-linter | typescript-eslint rules | Konsist               |
| Static analysis          | PHPStan, Psalm       | ErrorProne, NullAway, SpotBugs | golangci-lint                      | mypy, Ruff                    | tsc, typescript-eslint  | detekt                |
| Limits on a method       | PHP CodeSniffer      | Checkstyle                     | golangci-lint (`funlen`, `cyclop`) | Ruff                          | ESLint                  | detekt                |
| Security analysis        | Psalm taint analysis | FindSecBugs                    | gosec                              | Bandit                        | Semgrep                 | Semgrep               |
| Formatting               | PHP-CS-Fixer         | Spotless                       | gofmt                              | Ruff                          | Prettier                | ktlint, Spotless      |
| Dead code detection      | Psalm                | ErrorProne (private code)      | `unused` (unexported names)        | Vulture                       | Knip                    | detekt (private code) |
| Testing                  | PHPUnit              | JUnit                          | go test                            | pytest                        | Vitest                  | JUnit                 |
| Automated migration      | Rector               | OpenRewrite                    | —                                  | —                             | —                       | OpenRewrite           |
| Mutation testing         | Infection            | PIT                            | Gremlins                           | mutmut or Cosmic Ray          | StrykerJS               | —                     |
