# CI Tools

The CI toolchain of a Valkyrja port: the roles, and the tools that fill them. Tools are grouped by role so equivalents across languages are easy to identify.

**The gate of each port must have a check for each role**, except automated migration and mutation testing. A role with no
ready tool takes a check that this project writes.

**Mutation testing runs on a schedule, about once a week, and never on a pull request.** It reports each mutant that no
test detects, and it blocks no change.

**Psalm, Vulture and Knip report the public API of a framework as unused, unless the port declares it.** Let each one read
the tests too. Mark the API with `@psalm-api` for Psalm, name it in a whitelist for Vulture, and list the entry files for
Knip. Error Prone reads private code only, and the Go `unused` check passes over an exported name, so neither one finds
unused public code.

---

## Dependency Isolation

Every CI tool is **isolated from application code and from every other CI tool**. Concretely, each tool:

- lives in its **own repository** and is published as its **own package** (the PHP tools are the `valkyrja/ci-phpstan`,
  `valkyrja/ci-phpunit`, `valkyrja/ci-rector`, … Composer packages; the other ports follow the same one-package-per-tool
  shape), and
- is installed into its **own per-tool directory** inside each consuming repo — `.github/ci/<tool>/`, each with its own
  `composer.json` and `vendor/` (PHP) — so a tool resolves and pins its dependency graph in complete isolation.

**Why it is done this way.** A CI tool's dependency graph must never influence — or be constrained by — the
application's dependency graph. If CI tools were installed alongside application code (a shared `require-dev`), a tool's
transitive dependency could clash with, or force a downgrade of, a real application dependency; and two tools sharing one
graph could clash with each other. Giving every tool its own package **and** its own directory removes both classes of
conflict: each tool resolves against nothing but itself. This isolation — keeping CI dependencies from clashing with
application dependencies — is the original reason the tools were split apart in the first place, and it is the property
every alternative below is measured against.

### Rejected alternatives

- **One shared `composer.json` for all CI tools** (a single `.github/ci/` project instead of per-tool directories) —
  **rejected.** It reunites every tool's dependencies into one resolver graph, reintroducing exactly the tool-vs-tool
  clash the split exists to prevent. Such clashes are _avoidable_ only if every tool is always kept perfectly up to
  date, but that is not a guarantee worth depending on — the isolated model makes the clash **structurally impossible**
  rather than merely unlikely.
- **Consolidating the per-tool repositories into a single CI repo** — **rejected**, for the same reason one level up. A
  _flat_ merge (one published package for the whole toolbox) would additionally force every consumer to pull tools it
  does not use, breaking pull-only-what-you-need. The only conflict-safe consolidation would be a monorepo that _still_
  publishes each tool as its own package via subtree splits (the Symfony/Laravel model); that preserves isolation but
  adds a split-publish pipeline whose overhead is not currently justified. The per-repo, per-package model stands until
  repository count becomes the dominant maintenance cost — and even then, only the monorepo-with-splits form is
  acceptable, never a flat merge.

---

## Role Categories

[`EXTENSIBILITY.md`](EXTENSIBILITY.md#length-and-complexity) states the limits on the length and the complexity of a method,
and the linter setting for each one.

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

---

## PHP

| Tool            | Role                       | Notes                                                            |
| --------------- | -------------------------- | ---------------------------------------------------------------- |
| PHPArkitect     | Architecture enforcement   | Enforces layer boundaries, dependency direction, naming rules    |
| PHPStan         | Static analysis            | Type inference, null safety, dead code, level 0–9 strictness     |
| Psalm           | Static analysis + security | Type safety, taint analysis, and dead code (`findUnusedCode`)    |
| PHP-CS-Fixer    | Formatting                 | Enforces PSR-12 and custom rules, auto-fixes                     |
| PHP CodeSniffer | Static analysis            | Code standards, and the limits on a method                       |
| Rector          | Automated migration        | PHP version upgrades, deprecation removal, automated refactoring |
| PHPUnit         | Testing                    | Standard PHP test runner                                         |
| Infection       | Mutation testing           | Runs on a schedule, outside the gate                             |

PHPStan and Psalm overlap but complement — PHPStan is stronger on type inference, Psalm is stronger on security taint
analysis.

---

## Java

| Tool                          | Role                       | Notes                                                                                                                                                                                                                                           |
| ----------------------------- | -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ArchUnit                      | Architecture enforcement   | Enforces package dependencies, layer rules, naming conventions as JUnit tests                                                                                                                                                                   |
| ErrorProne + NullAway         | Static analysis            | Google's compiler plugin — 400+ bug patterns caught at compile time. NullAway adds null safety. It also reports dead private code: `UnusedMethod`, `UnusedVariable` and `UnusedNestedClass`. Each is a warning by default, so set it to `ERROR` |
| Checkstyle                    | Static analysis            | The limits on a method: `MethodLength` and `CyclomaticComplexity`                                                                                                                                                                               |
| SpotBugs + FindSecBugs        | Static analysis + security | Bytecode analysis post-compilation. FindSecBugs adds OWASP/CWE security checks                                                                                                                                                                  |
| Spotless (Google Java Format) | Formatting                 | Enforces Google Java Format via Gradle/Maven plugin                                                                                                                                                                                             |
| OpenRewrite                   | Automated migration        | Java version upgrades, framework migrations, automated refactoring. Rector equivalent                                                                                                                                                           |
| JUnit 5                       | Testing                    | Standard Java test runner                                                                                                                                                                                                                       |
| PIT                           | Mutation testing           | Runs on a schedule, outside the gate. Changes the bytecode                                                                                                                                                                                      |

**ErrorProne vs SpotBugs:** <br>ErrorProne runs during compilation (catches errors before bytecode exists). SpotBugs
runs on compiled bytecode (finds different patterns, particularly concurrency and null dereference). The overlap is
partial — both are worth running. FindSecBugs is a SpotBugs plugin, not a separate tool.

**OpenRewrite** is the Java equivalent of Rector. It handles Java LTS migrations, Spring Boot upgrades, dependency
updates, and automated refactoring with a recipe-based system.

---

## Go

| Tool              | Role                                                                 | Notes                                                                                                                                |
| ----------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `go/analysis`     | Architecture enforcement                                             | An analyzer that this project writes. It checks the name, the package and the kind of each type, and the direction of the imports    |
| golangci-lint     | Static analysis, limits on a method, security, dead code, formatting | Meta-linter bundling 50+ tools: staticcheck, go vet, errcheck, gosec, revive and more. One binary, one config file (`.golangci.yml`) |
| go test           | Testing                                                              | Built into the language — no separate tool needed                                                                                    |
| gofmt / goimports | Formatting                                                           | Built into the language — gofmt is the standard, goimports adds import management                                                    |
| Gremlins          | Mutation testing                                                     | Runs on a schedule, outside the gate                                                                                                 |

golangci-lint is the de facto standard used by Kubernetes, Prometheus, and Terraform. It covers these roles in a single
tool:

- **Static analysis:** `staticcheck` (150+ checks), `go vet` (compiler-level), `errcheck` (unchecked errors)
- **Limits on a method:** `funlen` (length) and `cyclop` (complexity)
- **Security:** `gosec` (OWASP patterns, injection risks, hardcoded credentials)
- **Dead code:** `unused` linter
- **Formatting:** the `gofmt` and `goimports` formatters

No Rector/OpenRewrite equivalent — Go doesn't accumulate the same version migration debt. The language and stdlib are
stable and backwards-compatible.

```yaml
# .golangci.yml — recommended baseline
version: "2"

linters:
  enable:
    - staticcheck
    - govet
    - errcheck
    - gosec
    - revive
    - unused
    - misspell
    - funlen
    - cyclop
  settings:
    funlen:
      lines: 25
      statements: -1
      ignore-comments: true
    cyclop:
      max-complexity: 10

formatters:
  enable:
    - gofmt
    - goimports
```

---

## Python

| Tool                 | Role                         | Notes                                                                                                                            |
| -------------------- | ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `ast`                | Architecture enforcement     | A check that this project writes. It checks the name, the package and the kind of each class                                     |
| import-linter        | Architecture enforcement     | Enforces import boundaries and layer contracts                                                                                   |
| Ruff                 | Static analysis + formatting | Replaces flake8, black, isort, and many flake8 plugins. Written in Rust — 10-100x faster. Single tool for linting and formatting |
| mypy                 | Type checking                | Static type analysis against PEP 484 type hints. Validates type correctness across the entire codebase                           |
| Bandit               | Security analysis            | AST-based security scanner — hardcoded credentials, injection risks, insecure function use                                       |
| Vulture              | Dead code detection          | Finds unused functions, classes, methods, variables and imports                                                                  |
| pytest               | Testing                      | Standard Python test runner                                                                                                      |
| mutmut or Cosmic Ray | Mutation testing             | Runs on a schedule, outside the gate                                                                                             |

**The two architecture checks divide the work.** `import-linter` reads the import graph only, so the check on `ast`
enforces the structure taxonomy.

**No automated migration tool:** No Rector/OpenRewrite equivalent for Python. Migration scripts are written manually.
Not a significant gap for Valkyrja since the framework requires Python 3.14 minimum and won't accumulate legacy
migration debt.

**Ruff vs mypy:** These are complementary, not competing. Ruff handles style, lint rules, and formatting. mypy handles
type correctness. Both are required.

```toml
# pyproject.toml — recommended baseline
[tool.ruff]
line-length = 120

[tool.ruff.lint]
select = ["E", "F", "I", "N", "B", "S", "UP", "RUF", "PLR0915", "C901"]

[tool.ruff.lint.pylint]
max-statements = 25

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.mypy]
strict = true
python_version = "3.14"

[tool.pytest.ini_options]
testpaths = ["tests"]
```

---

## TypeScript

| Tool                       | Role                     | Notes                                                                                                                          |
| -------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `tsc --noEmit`             | Type checking            | The TypeScript compiler itself — full type-aware analysis across all files                                                     |
| typescript-eslint rules    | Architecture enforcement | Rules that this project writes. They check the name, the directory and the kind of each type, and the direction of the imports |
| Semgrep                    | Security analysis        | Scans the source for insecure patterns, one function at a time in the Community Edition                                        |
| ESLint + typescript-eslint | Static analysis          | Type-aware linting rules: no-floating-promises, no-unsafe-*, exhaustive checks. The backbone of production-grade TypeScript CI |
| Prettier                   | Formatting               | Formats TypeScript, JavaScript, JSON and Markdown                                                                              |
| Knip                       | Dead code detection      | Finds unused exports, files, dependencies. Helps Vercel delete ~300k lines of unused code.                                     |
| Vitest                     | Testing                  | Modern Vite-native test runner. Jest is the alternative for non-Vite projects                                                  |
| StrykerJS                  | Mutation testing         | Runs on a schedule, outside the gate                                                                                           |

**ESLint and Prettier:** Both are needed. Prettier handles the format. ESLint with typescript-eslint handles the lint
rules, which include the rules that need type information.

**Prettier, and not Biome.** Biome is faster, and a single binary handles the format and the basic lint rules. Biome cannot
replicate the rules that need type information. ESLint therefore stays in either case, and Biome would
only take the place of Prettier.

```json
// tsconfig.json — strict baseline
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true
  }
}
```

---

## Summary by Role

| Role                     | PHP                  | Java                      | Go                                 | Python                        | TypeScript              |
| ------------------------ | -------------------- | ------------------------- | ---------------------------------- | ----------------------------- | ----------------------- |
| Architecture enforcement | PHPArkitect          | ArchUnit                  | check on `go/analysis`             | check on `ast`, import-linter | typescript-eslint rules |
| Static analysis          | PHPStan, Psalm       | ErrorProne, SpotBugs      | golangci-lint                      | mypy, Ruff                    | tsc, typescript-eslint  |
| Limits on a method       | PHP CodeSniffer      | Checkstyle                | golangci-lint (`funlen`, `cyclop`) | Ruff                          | ESLint                  |
| Security analysis        | Psalm taint analysis | FindSecBugs               | gosec                              | Bandit                        | Semgrep                 |
| Formatting               | PHP-CS-Fixer         | Spotless                  | gofmt                              | Ruff                          | Prettier                |
| Dead code detection      | Psalm                | ErrorProne (private code) | `unused`                           | Vulture                       | Knip                    |
| Testing                  | PHPUnit              | JUnit 5                   | go test                            | pytest                        | Vitest                  |
| Automated migration      | Rector               | OpenRewrite               | —                                  | —                             | —                       |
| Mutation testing         | Infection            | PIT                       | Gremlins                           | mutmut or Cosmic Ray          | StrykerJS               |

---

## Per-Language Toolchain Summary

```
PHP         — PHPArkitect + PHPStan + Psalm + PHP CodeSniffer + PHP-CS-Fixer + Rector + PHPUnit + Infection
Java        — ArchUnit + ErrorProne/NullAway + Checkstyle + SpotBugs/FindSecBugs + Spotless + OpenRewrite + JUnit 5 + PIT
Go          — go/analysis + golangci-lint + go test + gofmt + Gremlins
Python      — ast + import-linter + Ruff + mypy + Bandit + Vulture + pytest + mutmut or Cosmic Ray
TypeScript  — tsc + ESLint/typescript-eslint + Semgrep + Prettier + Knip + Vitest + StrykerJS
```
