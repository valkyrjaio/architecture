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

| Before you                                   | Read                                             |
| -------------------------------------------- | ------------------------------------------------ |
| add a class, a method or an overridable step | [`CONVENTIONS.md`](CONVENTIONS.md)               |
| write a test, or close a coverage gap        | [`TESTING.md`](TESTING.md)                       |
| change a CI tool, or read one of its errors  | [`CI_TOOLS.md`](CI_TOOLS.md)                     |
| add a provider, a route or a listener        | [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) |

---

## Layout & naming

- **New repositories:** scaffold each one from `project-template-python`, the source of truth for the
  structure.
- **Package root:** `valkyrja`, with a snake_case subpackage for each component. Never add an
  `__init__.py` at `src/valkyrja/`, because several repositories share that namespace.
- **Modules:** one class for each module, with the snake_case name of the class. An `__init__.py`
  holds the license header only, and every other file starts with that header.
- **Contracts:** an `ABC` with `@abstractmethod`, named `*Contract`.
- **Data objects:** `@dataclass(frozen=True)`.
- **Binding keys:** a string constant in the constants file of the component, and never a class.
- **Decorators:** they hold metadata only. Never name a class directly in an argument. Write a lambda,
  and import the module.
- **Detail:** [`CONVENTIONS.md`](CONVENTIONS.md).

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

Names are snake_case. The in-place form is for a mutable object only, so use the `get` form for a
`str`, an `int` and a `bool`. A `with_` method returns `Self`.

[`CONVENTIONS.md`](CONVENTIONS.md#method-names) gives the reasons and the examples.

### Overridable steps

A step has one leading underscore. A method with two leading underscores cannot be replaced. A static
step is a `@classmethod`. A step of an entry point is public.

[`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps) has the detail.

---

## Structure taxonomy

A check of this project enforces the taxonomy. Segments are snake_case, and Python has no `trait` segment. Do
not use `type` or `id` as an identifier, because both are builtins.

[`CONVENTIONS.md`](CONVENTIONS.md#structure-taxonomy) gives each segment.

---

## Tests

- **Location:** `tests/{unit,functional,fixtures,abstract}`. Unit paths mirror `src/`.
- **Framework:** pytest.
- **Naming:** files are named `test_*.py`. A double is named with the suffix `Fixture`, and never
  like a test.
- **Coverage: 100% (line and branch), never dropping.** Every code branch has a test.
- **Detail:** [`TESTING.md`](TESTING.md).

---

## CI tools

Run each tool from the root of the repository through its task, such as `uv run poe ruff`. `uv run
poe ruff-format` writes the format, and `uv run poe copyright-header` writes the license header. A
method has at most 25 statements and a complexity of 10. [`CI_TOOLS.md`](CI_TOOLS.md) names each
tool, and it says why the port has it.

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
