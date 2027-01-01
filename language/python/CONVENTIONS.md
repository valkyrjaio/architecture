# Conventions in the Python port

The documents in [`convention/`](../../convention/) hold the rules that every port shares. This
document says how the Python port writes them: where a file lives, what a method is named, how a step
stays open, and how each segment is spelled.

---

## Layout

The `project-template-python` repository is the source of truth for the structure of a repository, a file and a class.
Scaffold each new repository from it.

- **The package root is `valkyrja`**, in lowercase. A component is a snake_case subpackage
  (`valkyrja.container`, `valkyrja.http`, `valkyrja.event`, `valkyrja.cli`). The root of the build
  tool is `sindri`, and the root of an application is `app`.
- **A module holds one class**, and it has the snake_case name of the class. An import names the
  module: `from valkyrja.container.manager.contract.container_contract import ContainerContract`.
- **An `__init__.py` holds the license header only**, so the import of a package runs no code of the
  application. Every other file starts with the license header too.

### The namespace package

The `valkyrja` root is an _implicit namespace package_ (PEP 420). **No repository has an
`__init__.py` at `src/valkyrja/`**, so the framework, the template and each `ci-*` package add to one
shared `valkyrja` namespace. The `Valkyrja\` namespace of PHP spreads over several repositories in
the same way. Check that the built wheel resolves the namespace.

A sub-package such as `valkyrja/container/` is a regular package with an `__init__.py`. `src/sindri/`
and `src/app/` are regular packages too, because neither one is a part of the `valkyrja` namespace.

### Unique provider names

A provider has the same name in every port, and the name is unique in the framework. The generated cache of Python does
not need that, because each function in it holds its own import. Another file does, because a second `import` of the same
simple name replaces the first one, with no error.
[`PROVIDERS.md`](../../convention/PROVIDERS.md#the-forcing-function) gives the rule.

### Classes

- **A contract is an `ABC` with `@abstractmethod`**, because Python has no `interface`. The name keeps
  the suffix `Contract` (`ContainerContract`, `ServiceProviderContract`).
- **An override has no docstring**, because `inspect.getdoc()` then returns the docstring of the contract.
- **A data object is a `@dataclass(frozen=True)`**, which is the equivalent of a readonly class.
- **A constant class carries `@final`** from `typing`, and each constant is `Final[str]`.

### Binding keys

A binding key must be a **string constant**. A class object as the key forces an early import, and it
defeats the lazy loading. Each component has its own constants file, such as
`container/constant/container_service_id.py` with `ContainerServiceId.CONTRACT`.

Use the `class_()` helper for a string that names a class. The helper builds the full name, and its
own name has an underscore because `class` is reserved. The string names the module file too, so it
is not a binding key.

### Decorators

- **`@route`, `@handler` and `@parameter` hold metadata only.** They attach `_valkyrja_routes`,
  `_valkyrja_handler` and `_valkyrja_parameter` to the function. The framework reads them in the
  bootstrap, and it skips them when it loads a cache.
- **Never name a class directly in the argument of a decorator.** Python evaluates the argument when
  it imports the module. Write a lambda, and import the module rather than the class:
  `@handler(lambda: user_provider.UserProvider.show)`. The lambda alone does not prevent a circular
  import ([`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md#why-the-decorator-takes-a-lambda)).

## Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is snake_case, as PEP 8 asks, so
an underscore follows the prefix: `is_valid_path`, `get_parsed_path`, `with_path`.

- **The in-place form is for a mutable object only.** A `str`, an `int` and a `bool` cannot change. Use the `get` form for
  them.
- **A `with_` method returns `Self`** from `typing`, so a subclass gets its own type back:

  ```python
  def with_path(self, path: str) -> Self: ...
  ```

- **The stream of an HTTP message has the two byte methods.** A `str` holds valid characters only, so the
  contract adds them ([`HTTP.md`](../../component/http/HTTP.md#the-stream)):

  ```python
  def get_bytes(self) -> bytes: ...

  def write_bytes(self, value: bytes) -> int: ...
  ```

## Overridable steps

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

## Structure taxonomy

A check on the `ast` module enforces the shared taxonomy
([`STRUCTURE.md`](../../convention/STRUCTURE.md)). This project writes the check, because
`import-linter` reads the import graph only.

A segment is a **snake_case** module or package: `contract`, `provider`, `factory`, `constant`,
`exception`, `throwable`, `abstract`, `enum`, `type`, `model`, `entity`, `security`. The suffix of a
name is the one of `STRUCTURE.md` (`*Contract`, `*ServiceProvider`, `*Exception`).

- **No segment is a keyword, but a segment can hide a standard name.** `enum` hides a module of the
  standard library, and `type` hides a builtin. This is safe under absolute imports only. Do not use
  `type` or `id` as an identifier, because both are builtins.
- **Each kind has its own form in Python.** An interface is an `ABC`, an abstract class is an `ABC`
  with `@abstractmethod`, and an enum is an `enum.Enum`.
- **Python has no trait**, so there is no `trait` segment. Use a mixin, through multiple inheritance.
