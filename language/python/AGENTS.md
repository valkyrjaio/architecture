# AGENTS.md — Python (Layer 2)

Per-language guide for the **Python** Valkyrja repos. Read the cross-language
canonical first: [`AGENTS.md`](../../AGENTS.md). This file records the Python
**deltas**. The documents in `component/` and `convention/` are the reference;
build from those, adapting to
Python idiom. Authoritative port detail: [`README.md`](README.md),
[`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md).

**Python 3.14+ required** for modern typing and language features.

> **Cold-start note.** By default, an import runs its module at once, and no
> contract relies on a lazy import. Correctness rests on string-constant binding
> keys (see Layout & naming), and on generated values that are functions. Such a
> function holds its import in its body, so the provider module loads when the
> binding first resolves. Both hold in every Python version. Eager-import cold
> start is a known Python weakness, and the Go and TypeScript ports are the
> escape valve for Lambda-heavy workloads. [`README.md`](README.md) §5 gives the
> reasons and the rejected alternatives.

---

## Read before you start

| Before you                            | Read                                             |
| ------------------------------------- | ------------------------------------------------ |
| write a test, or close a coverage gap | [`TESTING.md`](TESTING.md)                       |
| add a provider, a route or a listener | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repos** are scaffolded from **`project-template-python`** — the source
  of truth for repo/file/class structure (canonical rule: §3.9).
- **Package root:** `valkyrja` (lowercase). Components map to snake_case
  subpackages (`valkyrja.container`, `valkyrja.http`, `valkyrja.event`,
  `valkyrja.cli`). The root of the build tool is `sindri`, and the root of an
  application is `app`.
- **One class per module.** The module has the snake_case name of the class, and
  an import names the module:
  `from valkyrja.container.manager.contract.container_contract import ContainerContract`.
  An `__init__.py` holds the license header only, so the import of a package runs
  no code of the application.
- **Namespace package (PEP 420):** the `valkyrja` root is an _implicit namespace
  package_ — **no `__init__.py` at `src/valkyrja/`** in any repo, so the
  framework, the template and each `ci-*` package contribute into the shared
  `valkyrja` namespace (the direct analog of PHP's `Valkyrja\` PSR-4 spread
  across repos). Sub-packages (`valkyrja/container/`, …) are regular packages
  with `__init__.py`. `src/sindri/` and `src/app/` are regular packages too,
  because neither one is a part of the `valkyrja` namespace.
- **Contracts:** `ABC` + `@abstractmethod` (Python has no `interface`). The
  **name keeps the `*Contract` suffix** (`ContainerContract`,
  `ServiceProviderContract`).
- **Binding keys:** **string constants** (required — class objects would force
  eager imports and defeat lazy loading). Per-component constants files
  (`container/constant/container_service_id.py` →
  `ContainerServiceId.CONTRACT`, …). The
  `class_()` helper builds an FQN string from a class (needed because `class` is
  reserved). That string names the module file too, so it is not a binding key.
- **Constant classes:** `@final` from `typing` on the class, and `Final[str]` on
  each constant.
- **Data objects:** `@dataclass(frozen=True)` (the readonly-class equivalent).
- **Route markers:** `@route` / `@handler` / `@parameter` are **metadata only** —
  they attach `_valkyrja_routes` / `_valkyrja_handler` / `_valkyrja_parameter` to
  the function; the framework reads them at bootstrap and skips them when cache
  is loaded.
- **Never name a class directly in a decorator argument.** Python evaluates the
  argument when it imports the module. Write a lambda, and import the module
  rather than the class: `@handler(lambda: user_provider.UserProvider.show)`. The
  lambda alone does not prevent a circular import
  ([`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md#why-the-decorator-takes-a-lambda)).
- **Open classes and overridable steps** follow
  [`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md).
- Every file starts with the license header.

### Exceptions

Keep the **`*Exception` name parity** even though the native bases differ. The
root is the contract `ThrowableContract(Exception, ABC)`. The bases carry
the root: `ValkyrjaRuntimeException(RuntimeError, ThrowableContract)` and
`ValkyrjaInvalidArgumentException(ValueError, ThrowableContract)`. Each component
adds `<Component>Throwable(ThrowableContract)`, its abstract bases, and its
concrete `Component<Specific>Exception` classes. Detail:
[`README.md`](README.md) §1 and [`THROWABLES.md`](../../convention/THROWABLES.md).

- **Only a concrete exception is raised, and Python does not enforce it.** `ABC`
  does not stop the instantiation of an exception class. Each of the bases can
  raise `TypeError` in its constructor instead ([`README.md`](README.md) §1).
- **The Ruff configuration ignores `N818`.** That rule demands the `Error` suffix
  on an exception, and the name parity above requires `*Exception`.

### Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is snake_case, as PEP 8 asks, so
an underscore follows the prefix: `is_valid_path`, `get_parsed_path`, `with_path`.

- **The in-place form is for a mutable object only.** A `str`, an `int` and a `bool` cannot change. Use the `get` form for
  them.
- **A `with_` method returns `Self`** from `typing`, so a subclass gets its own type back:

  ```python
  def with_path(self, path: str) -> Self: ...
  ```

### Overridable steps

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) says which class is open and which step an application replaces.

Python has no access modifier. One leading underscore means `protected`, by
convention. Two leading underscores mean `private`. Python adds the name of the
class to that method, so an override in a class with another name never runs.

A static step is a `@classmethod`, because a `@staticmethod` receives no class.

```python
# Wrong — a subclass cannot replace this step.
def __get_text(self, message: str) -> str: ...
```

```python
# Right — self._get_text() reaches the override.
def _get_text(self, message: str) -> str: ...
```

---

## Structure taxonomy

The cross-language taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)) applies with
**snake_case** module/package segments (`contract`, `provider`, `factory`,
`constant`, `exception`, `throwable`, `abstract`, `enum`, `type`, `model`,
`entity`, `security`). Name suffixes match `STRUCTURE.md` (`*Contract`,
`*ServiceProvider`, `*Exception`, …).

Python nuances:

- **No hard-keyword collisions**, but segment and identifier names can shadow
  the stdlib and builtins — `enum` and `type` shadow the stdlib module /
  builtin, and `type` / `id` are builtins to avoid as identifiers. Safe only
  under absolute imports; keep aware. `class` is reserved → use the `class_()`
  helper for class-reference strings.
- **`interface` → `ABC`**, **abstract class → `ABC` + `@abstractmethod`**, **enum
  → `enum.Enum`**. **No traits** — use mixins/multiple inheritance; no `trait`
  segment.
- **A check on the `ast` module enforces the taxonomy.** This project writes it,
  because `import-linter` reads the import graph only.

---

## Tests

- **Location:** `tests/{unit,functional,fixtures,abstract}`. Unit paths mirror `src/`.
- **Framework:** pytest.
- **Naming:** files are named `test_*.py`. A double is named with the suffix `Fixture`, and never
  like a test.
- **Coverage: 100% (line and branch), never dropping.** Every code branch has a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## Build & CI tools

- **Build tool (`sindri-python`):** stdlib only, with `ast` for the source (no external AST
  lib); reads the `@route`/`@handler`/`@parameter` calls and the provider tree, generates
  the cache data file of each major component. Dev-only; the framework has zero AST deps.
- **CI:** a check on `ast` (structure taxonomy) · `import-linter` (module boundaries) · **Ruff** (lint + format) ·
  **mypy** (`strict`) · **Bandit** (security) · **Vulture** (dead code) · **pytest** (+ coverage).
- **Isolation & how to run:** each tool lives under its own `.github/ci/<tool>/`
  with its own `pyproject.toml` + `uv.lock` — the **uv** analog of PHP's per-tool
  `composer.json`/`vendor` and TS's `package.json`/`node_modules` (uv maps to those
  toolchains 1:1). The directory of `import-linter` is `.github/ci/importlinter`,
  and its task sets `PYTHONPATH=src`.
- **Root tasks:** `uv` has no scripts block, so **poethepoet** supplies one. Each
  task is in `[tool.poe.tasks]` in the root `pyproject.toml`. Run a tool from the
  repository root through its task, such as `uv run poe ruff`. The task runs
  `uv run -q --project .github/ci/<tool> …`. Use `--project` and not
  `--directory`, because `--directory` changes the working directory, and the
  paths `src` and `tests` then do not resolve. `-q` hides the messages of `uv`
  and keeps the output of the tool.

```bash
uv run poe ci               # the full gate
uv run poe ruff-format      # write the format
uv run poe copyright-header # write the license header
```

### Why these tools

- **The check on `ast` and `import-linter` divide the work.** `import-linter` reads the import graph only. So a check that
  this project writes reads the source with `ast`, and it enforces the structure taxonomy.
- **Ruff and mypy** do different work, and the port needs both. Ruff does the format and the lint rules, and it takes the
  place of flake8, black and isort. mypy checks the types.
- **Bandit** does the security analysis. It finds hardcoded credentials, injection risks and insecure calls. So Ruff does
  not select its own security rules (`S`).
- **Vulture reports the public API of the framework as unused.** Name the API in a whitelist, and let Vulture read the tests
  too.
- **No tool does an automated migration.** The port requires a recent Python version, so it has no old code to migrate.
  Write a script for a migration.
- **mutmut or Cosmic Ray** does the mutation testing.

Each tool has a `pyproject.toml` of its own. Ruff must have these rules and limits. mypy runs with `strict = true`.

```toml
# .github/ci/ruff/pyproject.toml
[tool.ruff]
line-length = 120

[tool.ruff.lint]
select = ["E", "F", "I", "N", "UP", "B", "C4", "SIM", "RUF", "CPY001", "PLR0915", "C901"]
ignore = ["N818"]
preview = true
explicit-preview-rules = true # a preview rule runs only when its own code selects it

[tool.ruff.lint.pylint]
max-statements = 25

[tool.ruff.lint.mccabe]
max-complexity = 10
```

### Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the limits.

**Ruff** counts statements, not lines. Set `max-statements` to 25, and
`max-complexity` to 10.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate with `uv run poe ci`: `copyright-header-check` → `ruff-format-check` →
`ruff` → `mypy` → the check on `ast` → `import-linter` → `bandit` → `vulture` →
`pytest-coverage` (100%).

Ruff reports a wrong license header (`CPY001`) and corrects nothing. The
`valkyrja-ruff-header` command of the `valkyrja-ci-ruff` package writes the
header, and the `copyright-header` task runs it.

---

## Python-specific notes

- **Namespace packages (PEP 420):** no `__init__.py` at `src/valkyrja/` (see
  Layout & naming).
- **Source shipping is free.** Unlike Java (`-sources.jar`) and TypeScript (ship
  `.ts`), Python ships `.py` by default, so the cache-optional runtime always has
  source available for provider-tree traversal.
- **Entry points / deployment:** each `valkyrja.<protocol>.application.entry.<runtime>`
  package wraps one **ASGI** server — **Uvicorn / Hypercorn / Granian**
  (Rust-based) — as the worker deployment model. These packages are the analog of
  Java's `jetty`, `netty` and `tomcat` entries. The class is `<Runtime>App`, such
  as `UvicornApp`. Python additionally supports a **CGI / Lambda** mode (cache
  optional in dev, required in prod), and the default entry `App` runs it. An
  application holds one entry for each mode, and both share its config and its
  providers. `run` takes the config: `App.run(Config())`. The GIL limits true
  thread parallelism — async ASGI is the idiomatic concurrency model.
- **`sindri` (build tool)** resolves a class to its source from the import
  statements and `importlib.util.find_spec()`, parses via stdlib `ast`, and emits
  the cache data class of each major component through `string.Template`. Dev-only; the framework has zero AST/build deps.
- **Dynamic route regexes: `(?P<name>…)`, anchored, no delimiters, matched with
  `fullmatch`.** Python's `re` **cannot** use the `(?<name>…)` named-group
  spelling that Java and TypeScript use. It raises
  `re.PatternError: unknown extension ?<i` for a group named `id`. Named groups
  must be written `(?P<name>…)`, so `Regex.START_CAPTURE_GROUP_NAME` is `?P<`, not `?<`;
  the rest of the group syntax (`(`, `(?:`, `)`, `)?`, `>`) is identical.
  Anchors are `^` / `$` with **no** delimiters — `re.compile` takes a bare
  pattern, and PHP's `/^…$/` would be read as literal slashes (PHP needs them
  because `preg_match` requires them; see [`php/AGENTS.md`](../php/AGENTS.md)).
  `\/` is a valid escape for a literal `/`, so `Regex.PATH` carries over
  unchanged. Match with **`re.fullmatch()`**, not `re.match()`: `$` also matches
  just before a trailing newline, so `re.match` lets `/users/42\n` satisfy a
  `^…$` route — `fullmatch` (or ending with `\Z`) closes that. Read captured
  parameters with `m.group('name')` / `m.groupdict()`.
- **The query, the form, the cookies and the uploaded files.** The value lists of
  [`HTTP.md`](../../component/http/HTTP.md) match what `urllib.parse.parse_qs`
  returns with `keep_blank_values=True`. Without that argument, `parse_qs` drops
  each empty value, and the collection must keep it. A `dict` keeps the order of
  insertion, so the names stay in the order each name first appears. `parse_qs`
  reads a query or a URL-encoded form only. Cookies and uploaded files have the same
  shape, and each one needs its own parser.
- **Compile each route regex with `re.ASCII`.** In a `str` pattern, `\d` and `\w`
  match every Unicode digit and letter. Without the flag, `Regex.NUM` and
  `Regex.ID` accept `١٢`, and `Regex.ALPHA_NUM_UNDERSCORE` accepts `é`. PHP
  matches ASCII only for the same constants, because its pattern has no `u`
  modifier.

  ```python
  # Wrong — this matches the Arabic digits.
  re.compile(r'^\/users\/(?P<id>\d+)$').fullmatch('/users/١٢')

  # Right — no match, so the route answers 0 to 9 only.
  re.compile(r'^\/users\/(?P<id>\d+)$', re.ASCII).fullmatch('/users/١٢')
  ```

---

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md), and
[`CI_TOOLS.md`](../../convention/CI_TOOLS.md).
