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

The suffix is `*Exception`, for parity with the other ports, so the Ruff configuration ignores `N818`. The root is the contract
`ThrowableContract`, which extends `Exception`, and each component has its own `<Component>Throwable`. The bases extend
`RuntimeError` and `ValueError`, and each one carries the root.

**Raise only a concrete exception.** Warning: `ABC` does not stop the construction of an abstract exception.

[`README.md`](README.md#1-throwables) has the detail.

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

Run each tool from the root of the repository through its task, such as `uv run poe ruff`. The limits
on a method are 25 statements and a complexity of 10. [`CI_TOOLS.md`](CI_TOOLS.md) names each tool,
and it says why the port has it.

- `uv run poe ruff-format` writes the format.
- `uv run poe copyright-header` writes the license header. Ruff only reports a wrong one.

### CI gate (run before done)

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate with `uv run poe ci`: `copyright-header-check` → `ruff-format-check` →
`ruff` → `mypy` → the check on `ast` → `import-linter` → `bandit` → `vulture` →
`pytest-coverage` (100%).

---

## Python-specific notes

- **Entries:** `App` runs CGI and Lambda. The entry of an ASGI server is `<Runtime>App`, such as `UvicornApp`, and it takes the
  same config ([detail](README.md#8-deployment-models)).
- **`sindri`** reads source with the `ast` module, and it is a dev-only dependency. It never imports the module of a provider
  ([detail](README.md#9-build-tool--sindri-python)).
- **Request data:** call `parse_qs` with `keep_blank_values=True` ([detail](README.md#11-request-data)).
- **Route regexes:** `(?P<name>…)`, with anchors and no delimiters. Compile with `re.ASCII`, and match with `re.fullmatch()`
  ([detail](README.md#12-route-regexes)).

---

More: [`README.md`](README.md), [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md),
[`PORT_PARITY.md`](../../convention/PORT_PARITY.md), and
[`CI_TOOLS.md`](../../convention/CI_TOOLS.md).
