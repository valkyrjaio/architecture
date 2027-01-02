# Python Port — Implementation Notes

> Reference docs: `THROWABLES.md`, `CONTAINER_BINDINGS.md`, `HANDLERS.md`, `DATA_CACHE.md`, `projects/sindri`, `CONTRACTS.md`,
> `PROVIDER_CONTRACTS.md`
> Port order: the dependency tiers in `convention/PORT_PARITY.md`

## Documents

| Document                                         | Holds                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------- |
| [`CONVENTIONS.md`](CONVENTIONS.md)               | the layout, the method names, the overridable steps and the segments |
| [`TESTING.md`](TESTING.md)                       | the test tree, the names, the doubles and the coverage               |
| [`CI_TOOLS.md`](CI_TOOLS.md)                     | the tools, the reason for each one, the settings and the gate        |
| [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) | the provider contracts, with full examples                           |
| [`AGENTS.md`](AGENTS.md)                         | the summary that a coding agent reads                                |

---

## Key Language Decisions

- **Module namespace:** `valkyrja`
- **ABC** enforces abstract contracts — `TypeError` on the instantiation of a class with an abstract method, except for an
  exception class (see §1)
- **`@abstractmethod`** on each method of a contract — a provider is an object, and its contract declares instance methods
- **`importlib.util.find_spec()`** for the resolution of a module to its file (see §9 for why it is not `inspect.getfile()`)
- **`ast` module** for build tool AST parsing
- **Decorators are runtime-executable**, which is why a marker must be metadata only and never self-register
- **`class_()` helper** for FQN derivation (`class` is reserved in Python)
- **ASGI (Uvicorn/Hypercorn)** as the worker mode deployment model
- **CGI mode** supported — Python is interpreted, cache optional in dev
- **Granian** (Rust-based) as an alternative for true multi-threaded workers
- GIL limits true thread parallelism — ASGI async is the idiomatic concurrency model

---

## 1. Throwables

**Reference:** `THROWABLES.md`

### Hierarchy

```python
# The root — a contract. Every throwable of the framework carries it.
class ThrowableContract(Exception, ABC):
    @abstractmethod
    def get_trace_code(self) -> str: ...


# The bases — parity names, native roots
class ValkyrjaRuntimeException(RuntimeError, ThrowableContract):
    def get_trace_code(self) -> str:
        return ThrowableFactory.get_trace_code(self)


class ValkyrjaInvalidArgumentException(ValueError, ThrowableContract):
    def get_trace_code(self) -> str:
        return ThrowableFactory.get_trace_code(self)


# One contract per component — always present
class ComponentThrowable(ThrowableContract, ABC): pass


# The bases of the component — always present
class ComponentRuntimeException(ValkyrjaRuntimeException, ComponentThrowable): pass


class ComponentInvalidArgumentException(ValkyrjaInvalidArgumentException, ComponentThrowable): pass


# Concrete — the only kind that a caller raises
class ComponentSpecificException(ComponentRuntimeException): pass


class ComponentSpecificInvalidArgumentException(ComponentInvalidArgumentException): pass
```

### Rules

- `ThrowableContract` extends `Exception`. It cannot be a plain `ABC`, because an `except` clause accepts only a subclass of
  `BaseException`. `except` with a plain `ABC` raises
  `TypeError: catching classes that do not inherit from BaseException is not allowed` when an exception reaches it.
- The root extends `Exception` and not `BaseException` directly. A class directly under `BaseException`, such as
  `KeyboardInterrupt`, is one that `except Exception` must not catch. A throwable of the framework is not such a class.
- Each base extends the native exception and the root, so `except ThrowableContract` catches every throwable of the
  framework, and `except RuntimeError` still works.
- `ValkyrjaInvalidArgumentException` extends `ValueError` for language-level catchability
- All base and categorical exceptions are abstract by rule. Python does not enforce it (see the next section).
- Every component ships each categorical even if unused
- Naming: `ComponentName*`, shared subcomponents `ParentComponentSubComponent*`
- The suffix is `*Exception`, as in `HTTPException` of FastAPI. The built-in exceptions mostly use `*Error`, and PEP 8 asks for
  it. Valkyrja uses `*Exception`, so that the names match the other ports
- `except ContainerInvalidReferenceException as e:` — Python resolves top-to-bottom, specific first

### Python does not enforce an abstract exception

**Raise only a concrete exception.** Warning: `ABC` does not enforce this rule. `object.__new__` is the method that rejects
a class with an abstract method, and `BaseException` has a `__new__` of its own. So an abstract exception constructs, and
an unimplemented `@abstractmethod` on it changes nothing.

Warning: a throwable that extends a contract without one of the bases must declare `get_trace_code`. Python reports nothing
when the method is missing, and the method then returns `None`.

A base can raise an error in its constructor instead. Each abstract class then marks itself, and the constructor reads the
mark from the class that the caller named:

```python
class ValkyrjaRuntimeException(RuntimeError, ThrowableContract):
    _valkyrja_abstract = True

    def __new__(cls, *args: object, **kwargs: object) -> Self:
        # vars() reads the class itself, so a concrete subclass does not inherit the mark
        if '_valkyrja_abstract' in vars(cls):
            raise TypeError(f'{cls.__name__} is abstract')

        return super().__new__(cls, *args, **kwargs)


class ComponentRuntimeException(ValkyrjaRuntimeException, ComponentThrowable):
    _valkyrja_abstract = True
```

- **Put the check in each of the bases, and not in `ThrowableContract`.** The native exception is first in the base
  list. `RuntimeError` has a `__new__` of its own, so a `__new__` on the contract never runs for a class that extends a
  native exception.
- **Put the check in `__new__` and not in `__init__`.** A subclass that declares its own `__init__` without a call to the
  base skips a check in `__init__`.

---

## 2. Container Bindings

**Reference:** `CONTAINER_BINDINGS.md`

### String constants as keys — same as Go and TypeScript

Python requires string constants for container binding keys. Using class objects as keys forces the module to be
imported at key definition time — the class object cannot exist without its module loading. String keys avoid that
eager import entirely (see §5).

```python
# valkyrja/container/constant/container_service_id.py — one file per component
@final
class ContainerServiceId:
    CONTRACT: Final[str] = "valkyrja.container.manager.ContainerContract"


# app/constant/app_service_id.py — the keys that the application owns
@final
class AppServiceId:
    DATABASE: Final[str] = "app.service.DatabaseContract"
    USER_REPOSITORY: Final[str] = "app.repository.UserRepositoryContract"
```

```python
# bind and resolve via string constant
container.bind(
    AppServiceId.USER_REPOSITORY,
    lambda c, arguments: UserRepository(c.get_singleton(AppServiceId.DATABASE)),
)

repo = container.get(AppServiceId.USER_REPOSITORY)
# UserRepository is only *used* when the lambda runs; its top-level import still loads eagerly
```

**Write the keys of a component before its provider and its bindings.** Each binding names a key, and Python has no class
reference that can stand in for a key that does not exist yet.

### FQN helper

```python
# 'class' is reserved — use class_()
# Useful for logging and debugging, and as the start of a constant value
def class_(cls: type) -> str:
    return f"{cls.__module__}.{cls.__qualname__}"
```

Warning: the result is not a binding key. `cls.__module__` names the module file and the `contract` package, and a key
holds neither one. For `ContainerContract`, the helper returns
`valkyrja.container.manager.contract.container_contract.ContainerContract`, and the key is
`valkyrja.container.manager.ContainerContract`. Remove the two segments when you write the constant.

---

## 3. Provider Contracts

**Reference:** `PROVIDER_CONTRACTS.md`, `DATA_CACHE.md`

### Type hints

```text
get_component_providers() -> list[ComponentProviderContract]  # the components this one depends on
get_container_providers() -> list[ServiceProviderContract]  # constructed providers
get_event_providers()     -> list[ListenerProviderContract]
get_cli_providers()       -> list[CliRouteProviderContract]  # Cli's ComponentProviderContract only
get_grpc_providers()      -> list[GrpcRouteProviderContract]  # Grpc's ComponentProviderContract only
get_http_providers()      -> list[HttpRouteProviderContract]  # Http's ComponentProviderContract only
get_queue_providers()     -> list[QueueRouteProviderContract]  # Queue's ComponentProviderContract only
get_controller_classes()  -> list[type]  # classes with @route decorators
get_listener_classes()    -> list[type]  # classes with @listener decorators
get_routes()              -> list[RouteContract]  # concrete route objects
get_listeners()           -> list[ListenerContract]
publishers()              -> dict[str, Callable[[ContainerContract], None]]
```

### ComponentProviderContract

```python
class ComponentProviderContract(ABC):
    @abstractmethod
    def get_component_providers(self, app: ApplicationContract) -> list[ComponentProviderContract]: ...

    @abstractmethod
    def get_container_providers(self, app: ApplicationContract) -> list[ServiceProviderContract]: ...

    @abstractmethod
    def get_event_providers(self, app: ApplicationContract) -> list[ListenerProviderContract]: ...


# package valkyrja.http.application.provider.contract
class ComponentProviderContract(application_contract.ComponentProviderContract):
    @abstractmethod
    def get_http_providers(self, app: ApplicationContract) -> list[HttpRouteProviderContract]: ...
```

The `ComponentProviderContract` in the `application.provider.contract` package
of Cli, Grpc and Queue subclasses the shared contract the same way, through a
module alias, and each adds the getter for its protocol. A component implements only the
protocol contracts for which it returns routes.

### The protocol application

The application contract of a protocol is an abstract base class that subclasses the
shared `ApplicationContract`. The class of the protocol subclasses the shared class,
which holds the shared logic.

The application finds the components of its protocol with `isinstance`. A
Python class has a base only when the class, or a parent, names that base. A module
alias tells two classes of the same name apart.

### ServiceProviderContract

```python
class ServiceProviderContract(ABC):
    @abstractmethod
    def publishers(self) -> dict[str, Callable[[ContainerContract], None]]: ...
```

The `publishers()` map names each publisher method, and the build tool reads that map from AST:

```python
def publishers(self) -> dict[str, Callable[[ContainerContract], None]]:
    return {
        AppServiceId.USER_REPOSITORY: UserServiceProvider.publish_user_repository,
    }


@staticmethod
def publish_user_repository(container: ContainerContract) -> None:
    container.set_singleton(
        AppServiceId.USER_REPOSITORY,
        UserRepository(container.get_singleton(AppServiceId.DATABASE)),
    )
```

### HttpRouteProviderContract

```python
class HttpRouteProviderContract(ABC):
    @abstractmethod
    def get_controller_classes(self) -> list[type]: ...  # classes with @route decorators

    @abstractmethod
    def get_routes(self) -> list[RouteContract]: ...
```

All provider methods must return simple list/dict literals — no conditional logic.

---

## 4. Handler Signatures

**Reference:** `HANDLERS.md`

### One Callable type alias for each handler

A route handler takes the container and the **route**. Only a listener takes a
map, because a listener has no route. See
[`HANDLERS.md`](../../convention/HANDLERS.md).

```python
from collections.abc import Callable
from typing import Any

# HTTP route
Callable[[ContainerContract, RouteContract], ResponseContract]

# CLI route
Callable[[ContainerContract, RouteContract], OutputContract]

# gRPC route
Callable[[ContainerContract, RouteContract], ServiceResponseContract]

# Queue route
Callable[[ContainerContract, RouteContract], JobResult]

# Event listener
Callable[[ContainerContract, dict[str, Any]], Any]
```

### The handler lives on the route contract

There is no handler contract per concern. The route contract declares
`get_handler` and `with_handler`, and `with_handler` returns a copy rather than
modifying the route, per
[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md).

### Decorators on controller methods

```python
from app.http.provider import user_http_route_provider


class UserController:
    @route(path='/users/{id}', name='users.show')
    @parameter(name='id', regex=Regex.ID)
    @handler(lambda: user_http_route_provider.UserHttpRouteProvider.show_user)
    def show(self, route: RouteContract) -> ResponseContract: ...
```

`@route` declares the route, and `@handler` names the static method that handles it. Without `@route` there is no path and
no name to register. `@handler` takes a lambda, because Python evaluates a decorator argument when it imports the module
([`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md#why-the-decorator-takes-a-lambda)).

`@route` also takes one argument for each other field of the route, and an optional `handler`, which is a lambda too. An
application names the handler on `@route` or on `@handler` ([`ATTRIBUTES.md`](../../convention/ATTRIBUTES.md)), and
`@handler` wins when a method has both.

The **route is a parameter** of the handler, and it is also set on the container before the
handler runs. The handler reads the route from its argument. Later code that does not receive the route as an argument
takes it from the container, under the key of `RouteContract`. A handler takes `ServerRequestContract`
from the container only, because the request is never a handler parameter.

Warning: a stage can run without a matched route, such as `ThrowableCaught` after an early failure. The container then
holds no route, and it raises. Call `has()` with the key first.

---

## 5. Python Imports and Cold Start

Eager imports are a well-known Python cold-start cost. FastAPI, Django, and Flask all pay it; large applications on AWS
Lambda have reported multi-second cold starts. By default, an import runs its module at once, and no contract relies on
a lazy import. The container design holds these rules for correctness:

- **String-constant binding keys** avoid importing the bound class at key-definition time. This is plain Python, true in
  every version: a string literal loads nothing, whereas a class-object key forces the import.

  ```python
  # class object key — forces module import when the dict key is evaluated
  {UserRepositoryContract: lambda: ...}  # UserRepositoryContract accessed → loads

  # string key — no import triggered
  {'app.repository.UserRepositoryContract': lambda: ...}  # string literal — nothing loads
  ```

- **A generated value is a function that holds its import.** The provider module then loads when the binding first
  resolves, and not when the cache loads. This is plain Python too: an `import` statement in a function body runs when the
  function runs.

  ```python
  # Wrong — the name is evaluated when the dict is built, so the file must import the provider at the top
  {AppServiceId.USER_REPOSITORY: UserServiceProvider.publish_user_repository}


  # Right — the provider module loads at the first call
  def _app_provider_user_service_provider_publish_user_repository() -> Callable[[ContainerContract], None]:
      from app.provider.user_service_provider import UserServiceProvider

      return UserServiceProvider.publish_user_repository


  {AppServiceId.USER_REPOSITORY: _app_provider_user_service_provider_publish_user_repository}
  ```

  The function is required wherever the language has **no compile-time reference to a type**, which is the permitted
  variation in `convention/CONTAINER_BINDINGS.md`. A port whose reference is resolved by the compiler names the method
  directly and loads nothing.

**Why not a lambda as the value?** A lambda defers the _lookup_ of a name, and never its _import_. With
`lambda: UserServiceProvider.publish_user_repository`, the file has two choices, and both fail. An import at the top of the
file loads the provider with the cache. No import at all raises `NameError` at the first call. A lambda cannot hold an
`import` statement, so the value is a `def`.

**Why not a lambda as the key?** The deferral trick that works for values cannot work for keys — Python must evaluate
every key at dict-construction time to know where to store the value, and would have to re-call a key-lambda on every
lookup. **String constants are the correct and final answer for binding keys** (same as Go and TypeScript);
per-component constants files are required. Accepted and closed.

None of this removes the **top-level `import` of a provider's own dependencies**: once a provider module loads, its
module-level imports load eagerly.

### Why not a lazy import

By default, Python has no implicit lazy import. PEP 690 proposed one, and the Python project rejected it. So a design that expects a
top-level import to wait for the first use of the name is wrong: the import runs at once.

PEP 810 adds an explicit form, `lazy import` and `lazy from … import …`, in Python 3.15. Python 3.14 is the minimum version
of this port, and the form is a syntax error there. So the framework and the generated files do not use it, and the
function that holds its import gives the same deferral in every version.

An application that requires Python 3.15 can use the form in its own modules, and no contract changes for it. Know where it
does not help. Python loads the module at the first use of the name, so a name that the module body itself uses loads at
once:

- a base class, and a decorator argument with no lambda
- a list element or a dictionary key at module level, such as `{MyClass: …}`
- an `isinstance`, `hasattr` or `getattr` call at module level, and each other read of an attribute there

The same use in a method body loads the module when the method runs. `get_controller_classes()` and
`get_listener_classes()` are such methods.

### What the cache provides

```
Without cache — every boot:
  ✗ Traverse the provider tree
  ✗ Scan the decorators across all controllers
  ✗ Build the route dispatcher index (regex compilation, path indexing)
  ✗ Register all container bindings

With cache — every boot:
  ✓ Load one pre-built data class per major component
  ✓ Skip provider-tree traversal, annotation scanning, and route-index construction
```

Cache removes the framework's own boot work. It does **not** eliminate Python's module-import cost — that is the
language's cold-start weakness.

### The Multi-Language Escape Valve

For Lambda-heavy workloads where cold start is the binding constraint, the **Go or TypeScript** port gives compiled /
fast-start runtimes within the same framework ecosystem — same architecture, same patterns, different runtime. This is
the recommended answer for cold-start-sensitive deployments.

---

## 6. Container — Uniform Deferred Format

The provider collection's internal map of publishers always stores a function that takes nothing and returns the publisher — whether
populated from a service provider at runtime or loaded from a cache data file. This makes the internal format identical in
both paths, and resolution always calls the function with no conditional logic.

### One Job for Each Party

**Service provider** — uses string constant key, plain method reference value. No wrapper:

```python
class UserServiceProvider(ServiceProviderContract):
    def publishers(self) -> dict[str, Callable[[ContainerContract], None]]:
        return {
            AppServiceId.USER_REPOSITORY: UserServiceProvider.publish_user_repository,
        }

    @staticmethod
    def publish_user_repository(c: ContainerContract) -> None:
        c.set_singleton(
            AppServiceId.USER_REPOSITORY,
            UserRepository(c.get_singleton(AppServiceId.DATABASE)),
        )
```

**Provider collection** — wraps the method reference in a lambda when it registers a provider. A lambda is enough here, because the
provider module is loaded already:

```python
class ProviderCollection(ProviderCollectionContract):
    def __init__(self) -> None:
        self._publishers = {}
        self._published = set()

    def register(self, provider: ServiceProviderContract) -> None:
        for key, publisher in provider.publishers().items():
            # p=publisher keeps the value of this turn of the loop
            self._publishers[key] = lambda p=publisher: p

    def set_from_data(self, data: ContainerData) -> None:
        # the cache data has the same format already, so it replaces the publishers as it is
        self._publishers = dict(data.publishers)
        self._published = set()

    def is_deferred(self, key: str) -> bool:
        return key in self._publishers and key not in self._published

    def publish(self, container: ContainerContract, key: str) -> None:
        if key in self._published or container.is_singleton(key) or container.is_service(key):
            return

        if key not in self._publishers:
            raise ContainerInvalidReferenceException(key)

        # the publisher sets the service on the container, and it returns nothing
        self._publishers[key]()(container)
        self._published.add(key)


class Container(ContainerContract):
    def __init__(self, providers: ProviderCollectionContract) -> None:
        self._providers = providers

    def get_singleton(self, key: str) -> object:
        if key not in self._instances and self._providers.is_deferred(key):
            self._providers.publish(self, key)

        return self._instances[key]
```

The example leaves out the bindings, the aliases and the failures. Keep the publishers apart from the bindings, because the
two have different results: a publisher registers a service, and a factory returns one.

**sindri** (the build tool) — reads `publishers()` from AST. Writes constant keys as module-level imports (load at boot).
Writes each method reference as a function that holds the import of its provider (loads only when the binding resolves).
The name of each function holds the module path of the provider and the name of the publisher. Providers in different
modules can declare a publisher of the same name, and a second `def` of one name replaces the first without an error.
The function of a route handler or a listener handler takes its name the same way.
Cache matches the internal format of the provider collection exactly:

```python
from app.constant.app_service_id import AppServiceId  # loads at boot


def _app_provider_user_service_provider_publish_user_repository() -> Callable[[ContainerContract], None]:
    from app.provider.user_service_provider import UserServiceProvider  # loads at the first resolution

    return UserServiceProvider.publish_user_repository


class AppContainerData(ContainerData):
    def __init__(self) -> None:
        super().__init__(
            publishers={
                AppServiceId.USER_REPOSITORY: _app_provider_user_service_provider_publish_user_repository,
            },
        )
```

The resolution path (`get`, `get_singleton`, `get_service`) is uniform with no conditionals. The service provider stays
clean with no framework-specific wrapper syntax.

---

## 7. Decorators — Metadata Markers, Not Self-Registrars

Python decorators execute at import time — but a marker must **not** self-register routes. It must be a
metadata marker only:

```python
def handler(handler_ref):
    def decorator(func):
        func._valkyrja_handler = handler_ref  # metadata only — no registration
        return func

    return decorator
```

**Why not self-registration:** the import of a controller is not a request to register it. Without the cache, the provider
names the classes to scan, and a decorator that registers would add the routes of every controller that any module
imports. With the cache, a provider that loads for its handler can import the controller. The decorator would then add a
route that the cache holds already, which causes double registration or conflicting state.

**Write the provider list first, and the decorators second.** The list of routes is the portable declaration. A decorator
is a second way to fill the same collection, so it needs the route, the collection and the provider contract before it.

**How it works without cache:** The framework scans controller classes for `_valkyrja_routes` metadata during
bootstrap. It reads the metadata and registers routes from it.

**How it works with cache:** The framework loads cache data files directly and never calls `get_controller_classes()` or
scans for `_valkyrja_routes`. Decorator metadata is never read.

The `@handler` decorator carries a reference to the handler method for build tool extraction. The build tool reads the
`@route(…)`, `@handler(…)` and `@parameter(…)` calls from the AST, and it takes the class and the method from the body of
the lambda. The `_valkyrja_*` attributes exist only after the module runs, so only the framework reads them.

### `@route` can repeat on a method

One method can answer two routes, so the metadata is a list. Python applies the lowest decorator first. Insert each route
at the front, so the list keeps the order of the source. The example leaves out the other fields of the route:

```python
def route(path: str, name: str, handler: Callable[[], Callable[..., Any]] | None = None):
    def decorator(func):
        routes = func.__dict__.setdefault('_valkyrja_routes', [])
        routes.insert(0, {'path': path, 'name': name, 'handler': handler})
        return func

    return decorator
```

### Accessing the metadata at runtime

The framework reads the metadata from each method during bootstrap (no cache path):

```python
import inspect


def scan_controller_for_routes(controller_class: type) -> list[dict]:
    """Get each route that a method of the controller class declares."""
    routes = []

    # vars() keeps the order of the source, and inspect.getmembers() sorts by name
    for method in filter(inspect.isfunction, vars(controller_class).values()):
        for declared in getattr(method, '_valkyrja_routes', []):
            handler_ref = getattr(method, '_valkyrja_handler', None) or declared['handler']

            routes.append({
                **declared,
                # the lambda runs here, when every module is loaded
                'handler': handler_ref() if handler_ref else None,
                'parameter': getattr(method, '_valkyrja_parameter', None),
            })

    return routes
```

The cached run reads the routes in the order of the source, so the uncached run must read them in the same order.
`vars()` leaves out an inherited method, and the build tool reads the source of the class itself. A controller method is an
instance method, because `vars()` holds a static method as a `staticmethod` object. The example leaves out the failure of a
route that names no handler.

### `@parameter` does not repeat on a method

A path with one captured segment takes `@parameter` on the method:

```python
def parameter(name: str, regex: str):
    def decorator(func):
        if hasattr(func, '_valkyrja_parameter'):
            raise TypeError(f'{func.__qualname__} declares @parameter twice')

        func._valkyrja_parameter = Parameter(name=name, regex=regex)
        return func

    return decorator
```

A path with more than one captured segment places one marker on each method parameter. Python has no decorator for a
parameter, so the marker is metadata in `Annotated`. `annotationlib.get_annotations(method, format=Format.FORWARDREF)`
reads it. Do not use `typing.get_type_hints()`: it raises `NameError` when another annotation names a class that the
module imports under `TYPE_CHECKING` only:

```python
@route(path='/{year}/{month}', name='archive.show')
@handler(lambda: archive_http_route_provider.ArchiveHttpRouteProvider.show_archive)
def show(
    self,
    year: Annotated[int, Parameter(name='year', regex=Regex.NUM)],
    month: Annotated[int, Parameter(name='month', regex=Regex.NUM)],
) -> ResponseContract: ...
```

**Why not a list of parameters on the method?** A decorator that appends to a list can repeat, so every segment could
declare its parameter on the method. The form is rejected for Http, because
[`HTTP.md`](../../projects/valkyrja/http/HTTP.md) lets the middleware attribute repeat, and not the parameter attribute. A Cli
command is different: `@argument_parameter` and `@option_parameter` repeat on the method.

Each marker that a decorator attaches is a plain value on the function object — readable via `hasattr` / `getattr`
anywhere the function is accessible.

---

## 8. Deployment Models

### CGI / Lambda

- Cache optional in dev — full provider tree traversal at boot
- Cache required for production — build tool generates `AppHttpRoutingData` etc.

### Worker (ASGI)

- Uvicorn, Hypercorn or Granian. Gunicorn can also start several Uvicorn processes, and each process boots once
- Single bootstrap per process — cache optional
- ASGI entrypoint:

```python
async def __call__(self, scope, receive, send):
    await self.dispatch(scope, receive, send)
```

The entry of each server must live in `valkyrja.<protocol>.application.entry.<runtime>`, and its class must be named
`<Runtime>App`, such as `UvicornApp`.

### CGI and Worker mode

Framework supports both via different entry points. Developer writes application once. Each entry takes the config, and
each one is a class that an application can extend:

```python
# CGI and Lambda — the default entry
from app.http.app import App

App.run(Config())

# Worker — one entry for each ASGI server
from app.http.uvicorn_app import UvicornApp

UvicornApp.run(Config())
```

`App` extends `valkyrja.http.application.entry.app.App`, and `UvicornApp` extends
`valkyrja.http.application.entry.uvicorn.uvicorn_app.UvicornApp`. The boot steps are class methods, because a
`@staticmethod` receives no class and an override of a step then never runs
([`CONVENTIONS.md`](CONVENTIONS.md#overridable-steps)).

### How the port differs from FastAPI

FastAPI is the framework that a Python developer compares with the port:

- FastAPI resolves the dependencies of a handler for each request. In Valkyrja, a request of a
  worker reuses each singleton that the parent container holds as a built instance. The child container of the
  request builds any other singleton once, for that request only
  ([The child container](../../projects/valkyrja/container/CONTAINER.md#the-child-container)).
- FastAPI has no cache of its routes on disk. Valkyrja writes one, and it skips the walk of the providers.
- FastAPI assumes a worker that lives long. Valkyrja supports CGI and a worker equally, so the cache helps most in a
  serverless application, where each cold start pays for the boot.

---

## 9. Build Tool — sindri (Python)

**Reference:** `projects/sindri`

- Separate PyPI package: `valkyrja-sindri`, because another project owns the name `sindri` on PyPI. The import root is
  `sindri`.
- Dev dependency only — never in production. The framework has no dependency on a parser or a code generator
- A Python package ships its `.py` files, so the source of each provider is always there to read. Java needs a
  `-sources.jar` for that
- Uses `ast` (stdlib) + `importlib` (stdlib) — no external AST library needed
- `collect_imports()` reads the import statements of a file, which gives the module of each class name
- `importlib.util.find_spec(module).origin` resolves that module to its source file
- `ast.parse()` + `ast.walk()` for provider tree and decorator extraction
- Generated files use `string.Template` for output

**Why not `inspect.getfile()`:** it is the closest equivalent of PHP's `ReflectionClass::getFileName()`, but it takes a live
class. The tool must then import the module of each provider and controller, and an import runs the module. The tool reads
a declaration, and it never runs one. `find_spec()` finds the file of a module and does not run that module:

```python
spec = importlib.util.find_spec('app.provider.user_service_provider')
tree = ast.parse(Path(spec.origin).read_text())
```

Warning: `find_spec()` imports the parent packages, so it runs each `__init__.py` above the module. Keep an `__init__.py`
free of code.

### Build tool flow

```
AppConfig → component providers
        ↓
collect_imports() → module of each provider class
        ↓
importlib.util.find_spec(module).origin → source file path
        ↓
ast.parse(source) → AST, for each provider in the tree
        ↓
extract the @route, @handler and @parameter calls
        ↓
resolve type references to FQN
        ↓
ProcessorContract for regex compilation
        ↓
string.Template → generate AppHttpRoutingData etc.
        ↓
deploy with generated files
```

---

## 10. Contracts

### A contract is an `ABC`

Python has no `interface`. A contract is a class that extends `ABC`, and each method has `@abstractmethod`. Python checks a
class when code constructs it, and a missing method raises `TypeError`.

```python
from abc import ABC, abstractmethod


class ChannelContract(ABC):
    @abstractmethod
    def send(self, message: str) -> int:
        """Send a message, and return the number of receivers."""

    @abstractmethod
    def close(self) -> None:
        """Close the connection."""


class MailChannel(ChannelContract):
    def send(self, message: str) -> int:
        return 1

    def close(self) -> None:
        pass


class BadChannel(ChannelContract):
    pass


BadChannel()  # TypeError — the class does not implement close and send
```

Warning: Python does not do this check for an exception. Section 1 has the reason.

Write `class ChannelContract(ABC)`, and not `class ChannelContract(metaclass=ABCMeta)`. The result is the same, and the
first form reads as what it is.

A class can extend many contracts, and it must implement the methods of each one:

```python
class MailChannel(ChannelContract, ClosableContract): ...
```

### A base shares an implementation

A base extends the contract and `ABC`, and it holds the code that its subclasses share. Its name has no `Abstract`, because
its package has the `abstract` segment.

Python permits a body on an abstract method. **A contract never has one**
([`CONTRACTS.md`](../../convention/CONTRACTS.md#what-a-contract-is)), and the method of a contract holds its docstring or
`...` only. An abstract method of a base can have a body. A subclass must still declare the method, and it can call the body
with `super()`:

```python
class Channel(ChannelContract, ABC):
    @abstractmethod
    def describe(self) -> dict[str, str]:
        return {'kind': 'channel'}


class MailChannel(Channel):
    def describe(self) -> dict[str, str]:
        return super().describe() | {'transport': 'mail'}

    def send(self, message: str) -> int:
        return 1

    def close(self) -> None:
        pass
```

### Python does not check the types

`@abstractmethod` checks that a method exists. It does not check the parameters or the return type. The type checker does
that check before the code runs. An application that needs the check at run time can use a library such as `beartype`.

---

## 11. Request Data

The query, the form, the cookies and the uploaded files are collections that hold a list of values for each name
([`HTTP.md`](../../projects/valkyrja/http/HTTP.md)). `urllib.parse.parse_qs` returns the same shape:

- **Call it with `keep_blank_values=True`.** Without that argument it drops each empty value, and the collection must keep it.
- **A `dict` keeps the order of insertion**, so the names stay in the order each name first appears.
- **`parse_qs` reads a query or a URL-encoded form only.** Cookies and uploaded files have the same shape, and each one needs
  its own parser.

---

## 12. Route Regexes

- **A named group must be `(?P<name>…)`.** `re` rejects the `(?<name>…)` of Java and TypeScript with
  `re.PatternError: unknown extension ?<i`, for a group named `id`. So `Regex.START_CAPTURE_GROUP_NAME` is `?P<`. The rest of
  the group syntax (`(`, `(?:`, `)`, `)?`, `>`) is the same. Read a parameter with `m.group('name')` or `m.groupdict()`.
- **The pattern has the anchors `^` and `$`, and no delimiters.** `re.compile` takes a bare pattern, and it reads the slashes
  of `/^…$/` as literal characters. `\/` is a valid escape, so `Regex.PATH` is the same as in PHP.
- **Match with `re.fullmatch()`, and not with `re.match()`.** `$` also matches before a newline at the end, so `re.match` lets
  `/users/42\n` match a `^…$` route. A pattern that ends with `\Z` closes that too.
- **Compile each route regex with `re.ASCII`.** In a `str` pattern, `\d` and `\w` match every Unicode digit and letter.
  Without the flag, `Regex.NUM` and `Regex.ID` accept `١٢`, and `Regex.ALPHA_NUM_UNDERSCORE` accepts `é`. PHP matches ASCII
  only for the same constants, because its pattern has no `u` modifier.

```python
# Wrong — this matches the Arabic digits.
re.compile(r'^\/users\/(?P<id>\d+)$').fullmatch('/users/١٢')

# Right — no match, so the route answers 0 to 9 only.
re.compile(r'^\/users\/(?P<id>\d+)$', re.ASCII).fullmatch('/users/١٢')
```
