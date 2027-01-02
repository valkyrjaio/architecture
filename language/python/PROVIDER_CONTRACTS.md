# Valkyrja Provider Contracts — Python

## Overview

**Minimum Python version: 3.14+** for modern typing and language features. These contracts do **not** rely on lazy
imports (see _Imports and Cold Start_ below).

These points shape the Python provider contracts:

- Decorators are **metadata markers** — they attach the route and its handler to methods at import time but do NOT
  self-register routes. The framework reads metadata during bootstrap; skips it when loading from cache.
- `importlib.util.find_spec(module)` resolves a module to its source file, and it does not run that module
- No `::class` needed — `X()` creates an instance directly; Python classes are first-class callables
- ABC enforces abstract contracts — `TypeError` raised on the instantiation of a class with an abstract method
- Instance methods throughout — providers are instantiated and their methods called directly
- The `publishers()` map names each publisher method — the build tool reads that map from AST
- `class_` helper available (trailing underscore because `class` is reserved) for FQN string derivation. The result is
  not a binding key ([`README.md`](README.md#fqn-helper))

---

## Imports and Cold Start

By default, an import runs its module at once: a top-level
`from valkyrja.http.routing.provider.http_routing_service_provider import HttpRoutingServiceProvider`
**executes that module's body eagerly** at import time. No contract relies on a lazy import. The contracts rely on
these facts, which hold in every Python version:

- **Cache means the provider tree is never walked at runtime.** When Sindri's cache is active,
  `get_container_providers()` / `get_controller_classes()` / etc. are never called, so the provider modules they would
  import are never imported at boot. The generated cache file references bindings by **string key**, and
  each value is a **function that holds the import** of its provider. So loading the file imports only the constants
  modules — not the providers. A lambda does not do this ([`README.md`](README.md) §5).
- **String binding keys avoid importing the bound class.** A string-literal key loads nothing; a class-object key would
  force the import. This is plain Python, and it holds in every version.

The contracts do not avoid the imports of a provider module itself: once a provider module is imported (no cache, or
because a binding or a route of it resolves), its top-level imports load eagerly. For cold-start-sensitive (e.g. Lambda)
workloads, the Go or TypeScript port is the escape valve.

The provider methods that must return live class objects — `get_controller_classes()` and `get_listener_classes()`
(returning `[MyController]` / `[MyListener]`) — need those classes, so the provider module imports them eagerly. Where a
string key is sufficient downstream, `publishers()` string keys keep those bindings free of forced class imports.
[`README.md`](README.md) §5 gives the reason that no contract uses a lazy import.

---

## Type Hints

Provider list methods return **instances**, not class objects:

| Method                      | Return type                                      | Reasoning                                                    |
| --------------------------- | ------------------------------------------------ | ------------------------------------------------------------ |
| `get_component_providers()` | `list[ComponentProviderContract]`                | Returns the component providers that this one depends on     |
| `get_container_providers()` | `list[ServiceProviderContract]`                  | Returns provider instances called directly by the framework  |
| `get_event_providers()`     | `list[ListenerProviderContract]`                 | Returns provider instances called directly by the framework  |
| `get_cli_providers()`       | `list[CliRouteProviderContract]`                 | Returns provider instances called directly by the framework  |
| `get_grpc_providers()`      | `list[GrpcRouteProviderContract]`                | Returns provider instances called directly by the framework  |
| `get_http_providers()`      | `list[HttpRouteProviderContract]`                | Returns provider instances called directly by the framework  |
| `get_queue_providers()`     | `list[QueueRouteProviderContract]`               | Returns provider instances called directly by the framework  |
| `get_controller_classes()`  | `list[type]`                                     | Returns class objects carrying `@route` decorated methods    |
| `get_listener_classes()`    | `list[type]`                                     | Returns class objects carrying `@listener` decorated methods |
| `get_routes()`              | `list[RouteContract]`                            | Returns concrete route data objects                          |
| `get_listeners()`           | `list[ListenerContract]`                         | Returns concrete listener data objects                       |
| `publishers()`              | `dict[str, Callable[[ContainerContract], None]]` | Maps binding key to publisher function reference             |

The getter of a protocol is on the `ComponentProviderContract` of that protocol only.

`list[type]` is used for controller and listener class lists because those classes do not implement a provider contract
— they carry decorators. `list[type]` is the honest and accurate type for any list of Python class
objects.

---

## ComponentProviderContract

The aggregator of a component or of a subcomponent. Returns lists of sub-provider **instances** by category. Build
tool reads return values directly from AST — must be simple list literals with no conditional logic. The application
config lists the component providers. Each list element must be a `X()` call expression — Sindri reads `Call.func` (a
`Name` node) to extract the provider class name.

```python
# package: valkyrja.application.provider.contract
from abc import ABC, abstractmethod
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from valkyrja.application.kernel.contract.application_contract import ApplicationContract
    from valkyrja.container.provider.contract.service_provider_contract import ServiceProviderContract
    from valkyrja.event.provider.contract.listener_provider_contract import ListenerProviderContract


class ComponentProviderContract(ABC):
    @abstractmethod
    def get_component_providers(self, app: 'ApplicationContract') -> list['ComponentProviderContract']:
        """
        Declare this component's dependencies on other components.
        The framework ensures listed components are registered before this one.
        Must return a simple list literal — no conditional logic.
        """
        ...

    @abstractmethod
    def get_container_providers(self, app: 'ApplicationContract') -> list['ServiceProviderContract']:
        """
        Get the component's container service providers.
        Must return a simple list literal — no conditional logic.
        """
        ...

    @abstractmethod
    def get_event_providers(self, app: 'ApplicationContract') -> list['ListenerProviderContract']:
        """
        Get the component's event listener providers.
        Must return a simple list literal — no conditional logic.
        """
        ...
```

Each protocol has its own contract in its `application.provider.contract` package, under the same name. The protocol
contract subclasses the shared `ComponentProviderContract`, which a module alias qualifies, and adds one abstract
getter. The Cli, Grpc and Queue contracts have the same shape as the HTTP contract:

```python
# package: valkyrja.http.application.provider.contract
from abc import abstractmethod
from typing import TYPE_CHECKING

from valkyrja.application.provider.contract import component_provider_contract as application_contract

if TYPE_CHECKING:
    from valkyrja.application.kernel.contract.application_contract import ApplicationContract
    from valkyrja.http.routing.provider.contract.http_route_provider_contract import HttpRouteProviderContract


class ComponentProviderContract(application_contract.ComponentProviderContract):
    @abstractmethod
    def get_http_providers(self, app: 'ApplicationContract') -> list['HttpRouteProviderContract']:
        """
        Get the component's HTTP route providers.
        Must return a simple list literal — no conditional logic.
        """
        ...
```

A component implements only the protocol contracts for which it returns routes. A component with no routes subclasses
`ComponentProviderContract` alone. The HTTP application collects HTTP route providers only from the component providers
for which `isinstance(component, http_application_contract.ComponentProviderContract)` is true, where
`http_application_contract` is the module alias of
`valkyrja.http.application.provider.contract.component_provider_contract`.

### AppHttpComponentProvider Implementation

```python
from valkyrja.application.provider.contract.component_provider_contract import ComponentProviderContract
from valkyrja.http.application.provider.contract import component_provider_contract as http_application_contract
from valkyrja.http.application.provider.http_application_component_provider import HttpApplicationComponentProvider


class AppHttpComponentProvider(http_application_contract.ComponentProviderContract):
    def get_component_providers(self, app: ApplicationContract) -> list[ComponentProviderContract]:
        return [
            HttpApplicationComponentProvider(),  # the components that every HTTP application needs
        ]

    def get_container_providers(self, app: ApplicationContract) -> list[ServiceProviderContract]:
        return [
            UserServiceProvider(),
        ]

    def get_event_providers(self, app: ApplicationContract) -> list[ListenerProviderContract]:
        return [
            UserListenerProvider(),
        ]

    def get_http_providers(self, app: ApplicationContract) -> list[HttpRouteProviderContract]:
        return [
            UserHttpRouteProvider(),
        ]
```

---

## ServiceProviderContract

Container bindings provider. `publishers()` returns a map of binding key to publisher method reference. The build tool
reads the map from AST, and it finds the module of each method reference from the imports of the file. A publisher
carries no decorator — the map is the declaration the tool reads.

The map must be a simple dict literal, with no conditional logic. Each value must be a reference to a static method on the
same class.

```python
# package: valkyrja.container.provider.contract
from abc import ABC, abstractmethod
from collections.abc import Callable
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from valkyrja.container.manager.contract.container_contract import ContainerContract


class ServiceProviderContract(ABC):
    @abstractmethod
    def publishers(self) -> dict[str, Callable[['ContainerContract'], None]]:
        """
        Return a map of binding key to publisher method reference.
        Must return a simple dict literal — no conditional logic permitted.
        """
        ...
```

### UserServiceProvider Implementation

The keys are string constants, and Sindri writes them as module-level imports in the cache. The values are method
references, and Sindri writes each one as a function that holds the import of the provider.

```python
from app.constant.app_service_id import AppServiceId
from app.repository.user_repository import UserRepository
from valkyrja.container.manager.contract.container_contract import ContainerContract
from valkyrja.container.provider.contract.service_provider_contract import ServiceProviderContract


class UserServiceProvider(ServiceProviderContract):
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

---

## HttpRouteProviderContract

HTTP route provider. The sources: annotated controller classes (scanned for `@route` decorated methods) and
explicit route object definitions. Routes are complete data structures — they cannot be expressed as a publisher-style map
without losing the metadata the router requires.

`get_controller_classes()` returns live class objects, so the provider module imports the controller modules eagerly (see
_Imports and Cold Start_). With cache active, the framework never calls this method. The provider module, and so the
controllers, then load only when a route of that provider resolves.

```python
# package: valkyrja.http.routing.provider.contract
from abc import ABC, abstractmethod
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from valkyrja.http.routing.data.contract.route_contract import RouteContract


class HttpRouteProviderContract(ABC):
    @abstractmethod
    def get_controller_classes(self) -> list[type]:
        """
        Get a list of attributed controller or action classes.
        Returns empty list if using explicit routes only.
        Must return a simple list literal — no conditional logic permitted.
        """
        ...

    @abstractmethod
    def get_routes(self) -> list['RouteContract']:
        """
        Get a list of explicit route definitions.
        Must return a simple list literal — no conditional logic permitted.
        """
        ...
```

### UserHttpRouteProvider Implementation

Each handler is a static method on this same class. So Sindri reads the handler from this file only, and every import that a
handler needs is in this file. Sindri finds the file of `UserController` from the import statement, and then scans it for
`@route` decorated methods.

```python
from app.constant.app_service_id import AppServiceId
from app.http.controller import user_controller
from valkyrja.http.routing.data.route import Route
from valkyrja.http.routing.provider.contract.http_route_provider_contract import HttpRouteProviderContract


class UserHttpRouteProvider(HttpRouteProviderContract):
    def get_controller_classes(self) -> list[type]:
        return [
            user_controller.UserController,
        ]

    def get_routes(self) -> list[RouteContract]:
        return [
            Route(path='/health', name='health', handler=UserHttpRouteProvider.show_health),
        ]

    @staticmethod
    def index_users(c: ContainerContract, route: RouteContract) -> ResponseContract:
        return c.get_singleton(AppServiceId.USER_CONTROLLER).index(route)

    @staticmethod
    def show_user(c: ContainerContract, route: RouteContract) -> ResponseContract:
        return c.get_singleton(AppServiceId.USER_CONTROLLER).show(route)

    @staticmethod
    def show_health(c: ContainerContract, route: RouteContract) -> ResponseContract:
        return c.get_singleton(AppServiceId.HEALTH_CONTROLLER).show(route)
```

### Controller with @handler Decorator

`@route` declares the route, and `@handler` names the static method that handles it. Both are **metadata markers only** —
they do not self-register routes at import time. They attach metadata to the method. The framework reads this metadata
during bootstrap (no cache) and skips it entirely when loading from cache.

This is intentional and consistent with PHP's attributes — both are inert metadata that the framework
reads when needed, not active registrars.

The build tool reads the decorator calls from the AST, and the framework reads the `_valkyrja_*` attributes from the
function. The decorator names the handler method, which lives on the provider, because a class body cannot reference the
class it is defining. The body of the controller method is the runtime implementation.

```python
def handler(handler_ref):
    """Name the method that handles the route."""

    def decorator(func):
        func._valkyrja_handler = handler_ref  # metadata only — no registration
        return func

    return decorator
```

```python
from app.http.provider import user_http_route_provider


class UserController:
    @route(path='/users', name='users.index')
    @handler(lambda: user_http_route_provider.UserHttpRouteProvider.index_users)
    def index(self, route: RouteContract) -> ResponseContract: ...

    @route(path='/users/{id}', name='users.show')
    @parameter(name='id', regex=Regex.ID)
    @handler(lambda: user_http_route_provider.UserHttpRouteProvider.show_user)
    def show(self, route: RouteContract) -> ResponseContract: ...
```

### Why the Decorator Takes a Lambda

Python evaluates a decorator argument when it defines the class, which is when it imports the module. The provider imports
the controller to list it, and the controller names the provider for its handler. So the two modules import each other. The
one that loads second finds a module that is not complete, and Python raises `ImportError` or `AttributeError`.

**These rules together prevent this, and no rule is enough alone:**

- **Import the module, not the class**, in both files. An import of the class reads it from the module at once, and the
  class does not exist yet.
- **Wrap the reference in a lambda.** The lambda reads the class when the framework calls it, and every module is complete
  then.

```python
# Wrong — the lambda defers the use of the name, but the import statement reads the name first
from app.http.provider.user_http_route_provider import UserHttpRouteProvider


@handler(lambda: UserHttpRouteProvider.index_users)
def index(self, route: RouteContract) -> ResponseContract: ...
```

```python
# Right — the module import reads no name, and the lambda reads it later
from app.http.provider import user_http_route_provider


@handler(lambda: user_http_route_provider.UserHttpRouteProvider.index_users)
def index(self, route: RouteContract) -> ResponseContract: ...
```

`@handler` accepts a lambda only. A direct reference works when the modules happen to load in the right order, and it fails
when an unrelated import changes that order. One form that always works is better than two forms where one is a trap. PHP
and Java do not need this, because their class references are inert.

### Why Not Self-Registration

Python decorators execute at module import time. If a decorator self-registered routes, importing a controller
module would immediately register its routes. An import is not a request to register: only the classes that a provider
lists are scanned.

The cache does not remove the problem. The cache holds a handler on a provider, and the provider module imports its
controllers. So the first resolution of a route can import a controller whose routes are already pre-built.
Self-registration would then cause double registration or conflicting state.

Metadata-first solves this cleanly: the decorator is always inert, the framework decides whether to read the metadata
based on whether cache is loaded.

---

## CliRouteProviderContract

```python
# package: valkyrja.cli.routing.provider.contract
from abc import ABC, abstractmethod
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from valkyrja.cli.routing.data.contract.route_contract import RouteContract


class CliRouteProviderContract(ABC):
    @abstractmethod
    def get_controller_classes(self) -> list[type]:
        """
        Get a list of attributed controller or action classes.
        Must return a simple list literal — no conditional logic permitted.
        """
        ...

    @abstractmethod
    def get_routes(self) -> list['RouteContract']:
        """
        Get a list of explicit CLI route definitions.
        Must return a simple list literal — no conditional logic permitted.
        """
        ...
```

---

## ListenerProviderContract

The listener classes carry `@listener` decorated methods, and `@handler` names the static method that handles the event.
The eager import of `get_controller_classes()` applies to `get_listener_classes()` too. Listeners carry the event id, a name
and the handler together, so a key/body map cannot express them.

```python
# package: valkyrja.event.provider.contract
from abc import ABC, abstractmethod
from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from valkyrja.event.data.contract.listener_contract import ListenerContract


class ListenerProviderContract(ABC):
    @abstractmethod
    def get_listener_classes(self) -> list[type]:
        """
        Get a list of attributed listener classes.
        Must return a simple list literal — no conditional logic permitted.
        """
        ...

    @abstractmethod
    def get_listeners(self) -> list['ListenerContract']:
        """
        Get a list of explicit listener definitions.
        Must return a simple list literal — no conditional logic permitted.
        """
        ...
```

---

## Data Classes — @dataclass

Route data, listener data, and parameter data objects use `@dataclass` — the Python equivalent of PHP readonly classes
and Java records. `frozen=True` makes them immutable:

```python
from collections.abc import Callable
from dataclasses import dataclass, field
from typing import Any


@dataclass(frozen=True, kw_only=True)
class Parameter:
    name: str
    regex: str
    cast: Cast | None = None
    is_optional: bool = False
    should_capture: bool = True
    default: Any = None
    value: Any = None  # set by the matcher


@dataclass(frozen=True, kw_only=True)
class Route:
    path: str
    name: str
    handler: Callable[[ContainerContract, RouteContract], ResponseContract]
    request_methods: list[RequestMethod] = field(default_factory=lambda: [RequestMethod.HEAD, RequestMethod.GET])
    route_matched_middleware: list[str] = field(default_factory=list)
    route_dispatched_middleware: list[str] = field(default_factory=list)
    throwable_caught_middleware: list[str] = field(default_factory=list)
    sending_response_middleware: list[str] = field(default_factory=list)
    response_sent_middleware: list[str] = field(default_factory=list)
    request_struct: RequestStructContract | None = None
    response_struct: ResponseStructContract | None = None


@dataclass(frozen=True, kw_only=True)
class DynamicRoute(Route):
    parameters: list[ParameterContract]
    regex: str = ''  # the processor builds it from the path and the parameters


@dataclass(frozen=True, kw_only=True)
class Listener:
    event_id: str
    name: str
    handler: Callable[[ContainerContract, dict[str, Any]], Any]
```

- **`kw_only=True`** lets `DynamicRoute` add a field with no default after the defaults of `Route`. Python rejects that order
  for a positional field.
- **A middleware is a string key**, as every binding is, because the container resolves it.
- **A listener names its event by id**, and an event returns its own id through `EventContract`. A class object as the id
  would force the import of the event module, the same as for a binding key.

`frozen=True` prevents the reassignment of a field after construction. It does not freeze a list that a field holds, so
never change such a list in place. mypy and
pyright fully validate all field types.

---

## Build Tool Contract

Any method the build tool reads must return a single flat literal with no logic:

```python
# ✅ simple list of instances
return [UserServiceProvider(), OrderServiceProvider()]

# ✅ simple dict literal with method reference
return {AppServiceId.USER_REPOSITORY: UserServiceProvider.publish_user_repository}

# ✅ simple list of route objects
return [Route(path='/users', name='users.index', handler=UserHttpRouteProvider.index_users)]

# ❌ conditional logic
if condition:
    return [...]
return [...]

# ❌ variable accumulation
routes = []
routes.append(...)
return routes

# ❌ method calls other than constructors — a static factory is not readable either
return [RouteFactory.get('/users')]
```

---

## Handler Method Pointer Convention

Every handler is a **static method on a provider**:

- A route or a listener in a provider list names a static method on that same provider. This is the same pattern used by
  `publishers()` in service providers.
- A `@handler` decorator on a controller or a listener class names a static method on the provider that lists the class.

**Why:** Sindri reads the handlers of a provider from exactly one file. All imports for handler bodies are in that one file —
no cross-file import aggregation, no conflict detection, no registry needed.

```
✅ Method reference on the same class, in a provider list
✅ Lambda around a method reference on the provider, in a @handler decorator
✅ All type references imported in the same file

❌ Inline closures or lambdas as the handler in route/listener definitions
❌ References to types not imported in the current file
❌ Handler methods on a different class, in a provider list
```

---

## Design Note — Why Routes Cannot Use a Publisher-Style Map

An early consideration was expressing routes the same way as container bindings — a map of route identifier to handler
function, with the build tool reading function bodies directly. This was rejected because routes are multi-dimensional
data structures, not simple key→publisher pairs.

A route carries: request methods, path, name, parameters with their constraints and defaults, regex compilation data,
and one middleware list for each stage — all in addition to the handler. The call to the `Route`
constructor is what populates all of these fields together. Decomposing this into a key/function-body map would lose all
metadata the router needs to build its dispatcher index and compile route regexes.

The same reasoning applies to listeners — they carry the event id and a name alongside the handler. These cannot be
expressed as a flat key/body map without losing the data the event dispatcher requires.

Container bindings by contrast are simple key→publisher pairs. This is why `publishers()` works as a map but
`get_routes()` must return complete route objects.
