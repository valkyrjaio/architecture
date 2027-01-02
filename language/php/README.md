# PHP Port — Implementation Notes

> Reference docs: `THROWABLES.md`, `CONTAINER_BINDINGS.md`, `PROVIDERS.md`, `HANDLERS.md`, `DATA_CACHE.md`,
> `projects/sindri`, `CONTRACTS.md`

The documents in `projects/` and `convention/` govern, and PHP is measured against them as every port is. Read the
component's own document before you act on a rule below.

## Documents

| Document                                         | Holds                                                                |
| ------------------------------------------------ | -------------------------------------------------------------------- |
| [`CONVENTIONS.md`](CONVENTIONS.md)               | the layout, the method names, the overridable steps and the segments |
| [`TESTING.md`](TESTING.md)                       | the test tree, the base cases, the recipes and the coverage          |
| [`CI_TOOLS.md`](CI_TOOLS.md)                     | the tools, the reason for each one, the settings and the gate        |
| [`PROVIDER_CONTRACTS.md`](PROVIDER_CONTRACTS.md) | the provider contracts, with full examples                           |
| [`AGENTS.md`](AGENTS.md)                         | the summary that a coding agent reads                                |

---

## Key Language Decisions

- **PHP is interpreted**, so the port has no build step, and a cache is optional.
- **A release has no publish step.** Packagist reads the git tag.
- **A cache made before the deployment is the primary model.** Under FPM and CGI each request boots the application again,
  and the cache shortens that boot.
- **FrankenPHP, OpenSwoole and RoadRunner keep the application in memory.** FrankenPHP runs on a Go runtime, OpenSwoole is a
  C extension with coroutines, and RoadRunner is a server in Go that passes each request to a PHP worker.
- **`::class` is the binding key.** PHP resolves the name when it compiles the file, so a key is never a string that someone
  types. Static analysis reports a class that does not exist.
- **Attributes declare a route and a listener.** They are native since PHP 8.0.
- **A handler is a closure or a method reference.** The framework calls no method through reflection.
  A provider list or an attribute holds a method reference only.
- **`nikic/php-parser`** reads the source for `sindri`. `ReflectionClass::getFileName()` gives the file of a class.

---

## 1. Throwables

**Reference:** `THROWABLES.md`

### Name every exception and throwable by the convention

Every exception and throwable across every component must follow the convention:

- Root → the interface `ThrowableContract`, with no framework prefix. Every throwable of the framework carries it, the
  bases included, so one `catch (ThrowableContract $e)` catches them all
- Component contract → `<Component>Throwable` (e.g. `ContainerThrowable`), which extends `ThrowableContract`
- Framework base → `Valkyrja*` (e.g. `ValkyrjaRuntimeException`, `ValkyrjaInvalidArgumentException`). Each base extends the
  PHP exception of the same name without the prefix, so `catch (\InvalidArgumentException $e)` also catches it
- Component → `ComponentName*` (e.g. `ContainerRuntimeException`, `HttpRuntimeException`)
- Shared subcomponent → `ParentComponentSubComponent*` (e.g. `HttpRoutingRuntimeException`,
  `CliRoutingRuntimeException`)
- Unique subcomponent → `SubComponent*` (e.g. `UploadedFileRuntimeException`); a name that reads as a
  component of its own takes the prefix even so (e.g. `HttpRequestRuntimeException`)
- Sub-subcomponent → prepend only as many parent names as the name needs to collide with nothing a
  caller sees beside it
- Suffix → `*Exception`, because PHP and its major frameworks, such as Laravel and Symfony, use it

### All base and categorical exceptions are abstract

- `ValkyrjaRuntimeException`
- `ValkyrjaInvalidArgumentException`
- Every `Component*RuntimeException`
- Every `Component*InvalidArgumentException`

```php
abstract class ValkyrjaInvalidArgumentException extends InvalidArgumentException implements ThrowableContract
{
    #[Override]
    public function getTraceCode(): string
    {
        return ThrowableFactory::getTraceCode($this);
    }
}
```

PHP enforces the rule. `new ValkyrjaRuntimeException()` raises an `Error`, because the class is an `abstract class`.

### Every component has categorical abstracts

Every component must ship `ComponentRuntimeException` and `ComponentInvalidArgumentException` even if currently unused.

### Throw a specific concrete exception per throw site

Every throw must use a specific concrete exception named for the problem. No throwing abstract base exceptions.

---

## 2. Container Bindings

**Reference:** `CONTAINER_BINDINGS.md`

### No per-component constants files

PHP names a class natively and the compiler checks it, so a constants file of FQN strings adds a second place to get the
name wrong. Only a port whose binding keys are strings holds one. See
[`CONTAINER_BINDINGS.md`](../../convention/CONTAINER_BINDINGS.md).

### Container bindings declare their factory

A provider's `publishers()` map holds a reference to a named method, because the build tool reads that map statically. A
binding registered directly takes any callable. Neither form uses dynamic reflection-based instantiation:

```php
// Right — in a provider's publishers() map, a reference to a named method.
// The build tool reads this map, so the value has to be a value it can carry.
public function publishers(): array
{
    return [RouterContract::class => [self::class, 'publishRouter']];
}
```

```php
// Right — registered directly, where nothing reads the declaration statically.
// Any callable is fine here, an inline closure included.
$container->bind(
    RouterContract::class,
    static fn(ContainerContract $c): RouterContract => new Router(
        $c->getSingleton(MatcherContract::class)
    )
);
```

A binding made outside a provider cannot reach the generated cache, whichever form it takes.

---

## 3. Service Providers — publishers() map

**Reference:** `DATA_CACHE.md`, `CONTAINER_BINDINGS.md`, `PROVIDERS.md`

### publishers() map — the sole registration mechanism

Service providers must return a `publishers()` map of service IDs to static method references. The publishers map is the
sole source of truth. Sindri reads this map via AST:

```php
public function publishers(): array
{
    return [
        NotifierContract::class => [self::class, 'publishNotifier'],
    ];
}

public static function publishNotifier(ContainerContract $container): void
{
    $container->setSingleton(
        NotifierContract::class,
        new TeamsNotifier()
    );
}
```

Each publisher is a static method that takes the container and returns nothing. The publisher constructs the service
inline and registers the result with `setSingleton()`. A publisher that needs a dependency reads it from the container
by its contract.

### Static `make()` factory — an optional alternative

The publisher constructs the service inline, and the framework uses this form everywhere. A service class implements its
contract and carries no registration code.

A service class may instead expose a static `make()` factory that the publisher delegates to:

```php
class SlackNotifier implements NotifierContract
{
    public function __construct(protected string $webhookUrl) {}

    public static function make(ContainerContract $container, array $arguments = []): static
    {
        return new static($container->getSingleton(SlackConfigContract::class)->slackWebhookUrl);
    }
}

public static function publishNotifier(ContainerContract $container): void
{
    $container->setSingleton(NotifierContract::class, SlackNotifier::make($container));
}
```

The signature matches the `callable` that `bind()` and `bindSingleton()` accept, so `[SlackNotifier::class, 'make']`
also works as a direct binding. Use this when a class owns a construction step that more than one caller must reuse.
Otherwise construct the service in the publisher. Neither form uses reflection or autowiring.

### Binding methods available in publisher callbacks

Publisher callbacks have access to the full container binding API:

| Method                        | Use                                                                   |
| ----------------------------- | --------------------------------------------------------------------- |
| `setSingleton(id, instance)`  | Register an already-constructed singleton — most common in publishers |
| `bindSingleton(id, callable)` | Register a deferred singleton with a callable factory                 |
| `bind(id, callable)`          | Register a per-call service (fresh instance every resolution)         |
| `bindAlias(alias, id)`        | Map one service ID to another                                         |

### Provider list methods must return simple list literals

All `getComponentProviders()`, `getContainerProviders()`, `getEventProviders()`, `getCliProviders()`,
`getHttpProviders()`, `getGrpcProviders()`, `getQueueProviders()`, `getControllerClasses()`, `getRoutes()`,
`getListenerClasses()`, `getListeners()` methods must return simple array literals with no conditional logic, variables,
or method calls other than constructors.

---

## 4. Handler Signatures

**Reference:** `HANDLERS.md`

### The typed handler signatures

A route handler takes the container and the **route**; only a listener takes a map. The handler reads the route from its
argument. Later code that does not receive the route as an argument takes it from the container, under `RouteContract`.
Warning: a stage can run without a matched route, such as `ThrowableCaught` after an early failure. The container then
holds no route, and it throws. Call `has(RouteContract::class)` first. See
[`HANDLERS.md`](../../convention/HANDLERS.md).

```php
// HTTP routes
/** callable(ContainerContract, RouteContract): ResponseContract */

// CLI routes
/** callable(ContainerContract, RouteContract): OutputContract */

// gRPC routes
/** callable(ContainerContract, RouteContract): ServiceResponseContract */

// Queue routes
/** callable(ContainerContract, RouteContract): JobResult */

// Event listeners
/** callable(ContainerContract, array<string, mixed>): mixed */
```

### The handler attributes

A controller/action method takes the `#[Handler]` attribute, and a listener method takes the `#[Handler]` attribute of
the Event component. Each attribute carries a reference to the handler method, not an inline closure, because the build
tool reads the attribute and cannot carry a function body. PHP 8.4 also rejects a closure there at compile time, because
an attribute argument has to be a constant expression. PHP 8.5 accepts a static closure, and the rule stays for the first
reason:

```php
#[Handler([UserController::class, 'showHandler'])]
#[Parameter('id', regex: '[0-9]+')]
public function show(string $id): ResponseContract {}
```

### The #[Parameter] attribute

A controller/action method of a route with dynamic segments takes a `#[Parameter]` attribute that carries the parameter
name and regex. The attribute goes on the method, or on the method parameter that receives the value. The attribute does
not repeat, so a route with two dynamic segments puts one on each method parameter:

```php
#[Handler([PostController::class, 'showHandler'])]
public function show(
    #[Parameter('user', regex: '[0-9]+')]
    string $user,
    #[Parameter('post', regex: '[0-9]+')]
    string $post,
): ResponseContract {}
```

---

## 5. File Generation → sindri

**Reference:** `projects/sindri`

### `sindri` holds the file generation and the `make:*` commands

- All file generation, scaffolding, and `make:*` commands belong in `sindri`
- The framework must have zero AST or build tooling dependencies
- `sindri` is a `require-dev` dependency only — never in production

### Cache generation in sindri

`sindri` must walk the provider tree with nikic/php-parser and generate one data class for each major component. The
framework must hold no cache generation command.

---

## 6. Provider Contracts

**Reference:** `PROVIDERS.md`, `DATA_CACHE.md`

### ComponentProviderContract and the protocol contracts

```php
interface ComponentProviderContract
{
    /**
     * Get the component providers this component depends on.
     * The framework ensures all listed components are fully registered
     * before this component's providers are registered.
     * Sindri reads this list when it walks the provider tree, in the order it
     * is declared, and reads a provider each time a list names it.
     */
    public function getComponentProviders(ApplicationContract $app): array;
    public function getContainerProviders(ApplicationContract $app): array;
    public function getEventProviders(ApplicationContract $app): array;
}

namespace Valkyrja\Http\Application\Provider\Contract;

use Valkyrja\Application\Kernel\Contract\ApplicationContract;
use Valkyrja\Application\Provider\Contract\ComponentProviderContract as ParentComponentProviderContract;

interface ComponentProviderContract extends ParentComponentProviderContract
{
    public function getHttpProviders(ApplicationContract $app): array;
}
```

The `ComponentProviderContract` of `Cli\Application\Provider\Contract`, `Grpc\Application\Provider\Contract` and
`Queue\Application\Provider\Contract` has the same shape, and each adds the getter for its protocol. A component
implements only the protocol contracts for which it returns routes.

Example implementation:

```php
use App\Provider\UserServiceProvider;
use Valkyrja\Http\Application\Provider\Contract\ComponentProviderContract;
use Valkyrja\Http\Application\Provider\HttpApplicationComponentProvider;
use Valkyrja\Session\Provider\SessionComponentProvider;

class AppHttpComponentProvider implements ComponentProviderContract
{
    public function getComponentProviders(ApplicationContract $app): array
    {
        return [
            new HttpApplicationComponentProvider(),  // the components that HTTP needs
            new SessionComponentProvider(),          // the application uses Session
        ];
    }

    public function getContainerProviders(ApplicationContract $app): array
    {
        return [
            new AppHttpServiceProvider(),
            new UserServiceProvider(),
        ];
    }

    public function getEventProviders(ApplicationContract $app): array
    {
        return [new AppHttpListenerProvider()];
    }

    public function getHttpProviders(ApplicationContract $app): array
    {
        return [new AppHttpRouteProvider()];
    }
}
```

### The protocol application

The application contract of a protocol is an interface that extends the shared
`ApplicationContract`. The class extends the shared class in the `Abstract`
segment, and the class implements the protocol contract. An abstract class can hold the
shared logic, and an interface cannot.

The application finds the components of its protocol with `instanceof`. A PHP
class implements an interface only when the class, or a parent, names that
interface. A `use` alias tells two classes of the same name apart in one file.

### The route provider contracts

`CliRouteProviderContract`, `GrpcRouteProviderContract` and `QueueRouteProviderContract` have the same shape.

```php
interface HttpRouteProviderContract
{
    public function getControllerClasses(): array;
    public function getRoutes(): array;
}
```

### ListenerProviderContract

```php
interface ListenerProviderContract
{
    public function getListenerClasses(): array;
    public function getListeners(): array;
}
```

---

## 7. Application Config as Build Tool Entry Point

**Reference:** `projects/sindri`, `DATA_CACHE.md`

### No valkyrja.yaml needed

The application config class is the build tool entry point — it already lists all component providers. No separate yaml
file required. Each protocol that the application serves has its own config class:

```php
namespace App\Http;

use App\Http\Provider\AppHttpComponentProvider;
use Valkyrja\Http\Application\Data\HttpConfig;

// The HTTP config — this IS the build tool entry point
final class Config extends HttpConfig
{
    public function __construct()
    {
        parent::__construct(
            namespace: 'App',
            dir: __DIR__ . '/../../..',
            dataPath: 'src/App/Http/Data',
            dataNamespace: 'App\\Http\\Data',
            providers: [
                new AppHttpComponentProvider(),
            ],
        );
    }
}
```

Sindri reads the class and does not run it. It reads `namespace`, `dir`, `dataPath`, `dataNamespace` and `providers` from
the `parent::__construct()` call. So pass each one there by name, as a literal. `dir` can also join `__DIR__` to a
literal.

### No component provider constants class

A constants class that provides string aliases for component provider class references must not be created. It would
allow developers to write `HttpConstants::HTTP_COMPONENT_PROVIDER` in the config which the build tool cannot resolve
from AST.

A binding-key constants file that a port genuinely needs is a different thing, and is unaffected. PHP needs none.

### All provider list methods return constructed providers

Every provider list method (`getComponentProviders`, `getContainerProviders`, `getHttpProviders` etc.) returns a literal
list of constructed providers — never a constant reference, and never a `::class` string, which the declared
provider-contract array type does not accept. A publish callback is the separate case that takes a method reference.

---

## 8. Contracts

### A contract is an `interface`

A class lists each contract after `implements`. PHP checks the class when the class loads, and a missing method is a fatal
error. The static analysis finds the same failure before the code runs.

```php
interface ChannelContract
{
    public function send(string $message): int;

    public function close(): void;
}

class MailChannel implements ChannelContract
{
    public function send(string $message): int
    {
        return 1;
    }

    public function close(): void
    {
    }
}
```

An interface is the contract, and an abstract class is not, because a class can implement many interfaces and can extend
only one class:

```php
class MailChannel implements ChannelContract, Stringable
```

### An abstract class shares an implementation

A base implements the contract and holds the code that its subclasses share. It can leave a method of the contract out,
because the contract declares the method already. The name of the base has no prefix, because its namespace has the
`Abstract` segment.

```php
namespace App\Channel\Abstract;

abstract class Channel implements ChannelContract
{
    /** @param list<string> $messages */
    public function sendAll(array $messages): int
    {
        return array_sum(array_map($this->send(...), $messages));
    }
}
```

### The types of a contract

A contract can declare a union type (`int|string`), an intersection type (`ChannelContract&Stringable`) and a nullable
type (`?string`). PHP checks each one when the method runs. A type that PHP cannot declare, such as `list<string>`, goes in
the doc comment, and only the static analysis checks it.

---

## 9. Route Regexes

**The regex of a dynamic route must keep its PCRE delimiters.** `Regex::START` and `Regex::END` are `/^` and `$/`, so the
cache holds a regex such as `/^\/users\/(?<id>[0-9]+)$/`. The `Matcher` calls `preg_match($regex, $path)`, and PCRE takes a
pattern with delimiters. For a bare `^…$`, `preg_match` reads `^` as the
delimiter. It fails with "No ending delimiter '^' found" and returns `false`, and not the `0` of a pattern that matches
nothing.

[`HTTP.md`](../../projects/valkyrja/http/HTTP.md#permitted-variation) permits a port whose engine takes no delimiters to store the
bare pattern. So do not remove the delimiters of PHP to match another port, and do not carry them into a port that cannot
use them.

---

## 10. Log

**`PsrLogger` does not replace the file adapter.** `Psr\Log\LoggerInterface` writes nothing itself. `PsrLogger` writes a
file only because the service provider gives it a Monolog logger with a `StreamHandler`, and Monolog is an optional package.
The file adapter must work without a package. [`LOG.md`](../../projects/valkyrja/log/LOG.md) defines that adapter.

---

## 11. Entries

**In the framework, each runtime that needs its own server must have a directory of its own.** The class inside it
carries the name of the runtime. HTTP has this tree:

```text
Http/Application/Entry/
├── App                         ← default, in-core
├── Abstract/
│   ├── App                     ← what every entry of the protocol shares
│   └── WorkerApp               ← what a persistent runtime shares
├── OpenSwoole/OpenSwooleApp
├── RoadRunner/RoadRunnerApp
└── FrankenPhp/FrankenPhpApp
```

**In a starter app and in the template, the runtime entry must sit beside `App`**, in the namespace of the
protocol. The default HTTP entry is `App\Http\App`, and the entry for OpenSwoole is `App\Http\OpenSwooleApp`. Never write
`App\Http\OpenSwoole\App`. [`APPLICATION.md`](../../projects/valkyrja/application/APPLICATION.md#entry-points) gives the reason.

---

## 12. Structs

**A request struct is an enum, and each case is one field.** The name of a field is the name of its case. In a backed enum,
it is the value of the case.

**A field whose name is not a valid PHP identifier needs a string-backed enum.** A case cannot have the name `tags[]`, so
the value of the case holds it. PHP requires a value for each case of a backed enum, so every other field states its name too:

```php
enum SearchRequestStruct: string implements RequestStructContract
{
    use QueryRequestStruct;

    case term = 'term';
    case tags = 'tags[]';

    protected function getListFields(): array
    {
        return [self::tags->value];
    }
}
```

The trait says what the struct reads: `QueryRequestStruct` reads the query, `ParsedBodyRequestStruct` the form, and
`JsonRequestStruct` the parsed JSON. In an enum without values, return `self::tags->name`.

**`getListFields` and `validateOneValue` in the enum take no `#[Override]`.** Both methods come from the trait, and the
contract declares neither. PHP stops with a fatal error for the attribute on such a method.
[`HTTP.md`](../../projects/valkyrja/http/HTTP.md#one-value-or-a-list) defines both methods.
