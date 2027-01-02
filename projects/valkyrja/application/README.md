# Application

Implements
[`APPLICATION.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/application/APPLICATION.md).

## Introduction

The Application component holds what every protocol's application shares. It
holds the shared config, the shared application contract, the boot that every
entry point runs, and the light component provider.

Each protocol builds its own application on this component. The protocol's
`Application` subcomponent holds that application, its entry points, its
component provider and its config contract. So an application that installs
Http installs this component, the Container and the Event components, and Http
builds on them.

| Protocol | README                                              |
| -------- | --------------------------------------------------- |
| HTTP     | [Http Application](../http/application/README.md)   |
| CLI      | [Cli Application](../cli/application/README.md)     |
| gRPC     | [Grpc Application](../grpc/application/README.md)   |
| Queue    | [Queue Application](../queue/application/README.md) |

The framework requires one config class of the application, and one component
provider that the config names. The framework assembles everything else from them.

There is **no configuration file format**. No YAML, no JSON, no INI. The config
is a class, so the language checks it and the build tool reads it without
running it.

`ApplicationContract` is what an application resolves to reach the boot's
result. The boot registers it on the container.
[Container](../container/README.md) covers contracts, bindings and the resolve
operations.

## Writing the application config

An application declares one config class, and that class carries the protocol's
config contract. Where the port ships a class holding the defaults, extend it
and set what the application changes. Where the port's config is a value type,
implement the contract instead.

```text
class Config extends HttpConfig {

    construct() {
        super(
            namespace: "App",
            dir: "/srv/orders",
            version: "1.0.0",
            environment: "production",
            debugMode: false,
            timezone: "UTC",
            key: "a secret this environment holds",
            dataPath: "src/App/Http/Data",
            dataNamespace: "App.Http.Data",
            providers: [
                new AppHttpComponentProvider(),
            ],
        )
    }
}
```

The config passes each base setting in rather than redeclaring it as a static
default. So the config is plain code, and each setting takes an environment
variable, a deployment secret or a computed value where the application needs
one.

### The base config

`ConfigContract` declares what every application config carries.

| Property        | Holds                                               | Default                        |
| --------------- | --------------------------------------------------- | ------------------------------ |
| `namespace`     | the application's own source namespace              | `App`                          |
| `dir`           | the application's source directory                  | —                              |
| `version`       | the application's own version                       | the framework's own version    |
| `environment`   | which environment this is                           | `production`                   |
| `debugMode`     | whether the application reports detail on a failure | off                            |
| `timezone`      | the default timezone                                | `UTC`                          |
| `key`           | the application secret                              | none                           |
| `dataPath`      | where the generated data classes are written        | a path under the application   |
| `dataNamespace` | the namespace matching that path                    | the namespace for that path    |
| `providers`     | the component providers to register                 | the framework's own aggregator |
| `callbacks`     | the publish callbacks to run                        | none                           |

`ApplicationInfo` holds the framework's own version, its build time and the art
it prints. `version` defaults to the version there, and an application sets its
own.

Warning: the shipped `dir` is never the project root. Set `dir` to the project
root in every application config.

Warning: `key` has no default. A default key is a published key, because every
installation of the framework carries the same one. Set `key` to a secret of the
application's own. The Crypt component throws when it runs with no key.

`start` sets the default timezone from `timezone`. An invalid `timezone` id
throws `ApplicationInvalidTimezoneIdException`.

The contract that carries `applicationName` varies. A port holds it on the base
config, or on the config of the protocol that prints it. A port that shows no
identity declares it nowhere. The name is read where an identity is shown, and
nothing else reads it.

### One config contract per protocol

Each protocol's `Application` subcomponent holds the config contract for that
protocol, and the protocol's README lists what it adds. Every one of them
extends `ConfigContract`, so one class carries the base settings and the
protocol's own.

An application serves each protocol from an entry point of its own, with a
config class of its own. So a project that serves HTTP and the CLI writes two
config classes, and each one names the component provider for its protocol.

### Overriding a component's config

Your application has one config class. Where it implements a component's config
contract, that component's provider binds your class. Where it does not, the
provider binds the component's own default. So implementing a contract is how
you override, and implementing nothing leaves every default in place.

```text
class Config extends HttpConfig implements LogConfigContract, CacheConfigContract {
    defaultLogger = NullLogger
    defaultCache = NullCache
}
```

Each component's provider resolves `ConfigContract` and asks whether that
object also satisfies the component's own config contract. It binds your class
on a yes, and the component's default on a no. Each component's README holds the publisher that does it, and the
properties that component reads.

One property per setting, prefixed with the component or the adapter it
configures, so one class implements as many contracts as the application needs.
[`COMPONENT_CONFIG.md`](../../../convention/COMPONENT_CONFIG.md) holds the prefix
rules and the order a config declares its properties.

## Listing the component providers

`providers` is the whole list the framework registers. An application names one
provider of its own, as the config above does, and that provider names what it
depends on.

**`providers` replaces rather than extends.** A config that declares the list
declares the whole list. The framework merges nothing into it, because a silent
merge makes the registered set unpredictable.

### A component provider declares its own dependencies

A component provider says what one component contributes. It names the component
providers it depends on, and then the providers it adds for each kind.

`ComponentProviderContract` declares what every component has:

| Operation               | Returns                                           |
| ----------------------- | ------------------------------------------------- |
| `getComponentProviders` | the component providers this component depends on |
| `getContainerProviders` | the component's service providers                 |
| `getEventProviders`     | the component's listener providers                |

Each operation takes the application, so a provider that varies by environment
reads the environment from it.

A component with no routes implements `ComponentProviderContract` alone:

```text
class AppComponentProvider implements ComponentProviderContract {

    getComponentProviders(app) {
        return [
            new ApplicationComponentProvider(),
        ]
    }

    getContainerProviders(app) {
        return [
            new AppServiceProvider(),
        ]
    }

    getEventProviders(app) {
        return [
            new AppListenerProvider(),
        ]
    }
}
```

A component with routes implements the component provider contract of each
protocol it serves. Each protocol's `Application` subcomponent holds that
contract, and the protocol's README shows it.

### The light component provider

`ApplicationComponentProvider` names the Container and the Event components, and
nothing else. Each protocol's component provider names it first, and then names
the components that protocol's application needs. So an application names its
protocol's component provider rather than listing components itself.

A Cli command that reads another protocol boots that protocol's own
application. A bridge holds the command, and an application adds the bridge on
purpose ([Bifrost Cli Http](../bifrost/cli/http/README.md)).

### The framework walks the tree

The walk is depth first and post-order. A provider's whole dependency subtree
registers before the provider itself, so anything a provider depends on is
already registered when it runs.

The config's order decides precedence among siblings. A later provider's binding
for the same id replaces an earlier one's, so order the list by what depends on
what.

The walk registers a provider each time the tree names it, and it never dedupes.
A provider that two parents name registers under each parent, in the order of
the tree. A cycle throws `ApplicationProviderCycleException`:

```text
class AppHttpComponentProvider implements ComponentProviderContract {
    getComponentProviders(app) {
        // AppHttpRoutingComponentProvider names AppHttpComponentProvider, so the walk throws.
        return [new AppHttpRoutingComponentProvider()]
    }
}
```

A provider list holds **constructed providers**, and it carries no conditional
logic. The build tool reads the construction expression without running it.
[`PROVIDERS.md`](../../../convention/PROVIDERS.md) holds the shape each list
takes.

## Pointing a runtime at an entry point

An entry point is the class a runtime starts. Each protocol's `Application`
subcomponent holds the entry points for that protocol, and the protocol's README
names them. Pick the one for the runtime being deployed, and point the runtime
at it.

`run` takes the config and returns nothing. It boots, resolves the protocol's
handler, builds the unit of work from the runtime, and runs it.

### Extending an entry point

Each step of the boot is an operation on the entry point. So an application
subclasses its protocol's entry, replaces the step it needs, and points the
runtime at its own class.

An application replaces these steps most often. `defaultExceptionHandler` is the
handler `start` installs at step 1, before the container holds anything.
`bootstrapThrowableHandler` is the handler the entry installs afterward, from
the config.

```text
// App is the Http entry point, Http/Application/Entry/App.
class OrdersApp extends App {

    static defaultExceptionHandler() {
        new OrderThrowableHandler().enable()
    }
}
```

```text
OrdersApp.run(new Config())
```

A step is a static operation where the language dispatches a static call on the
class the caller named. In every other port a step is an operation on an instance,
so the application constructs the entry point and calls `run` on it. This covers
each `run` call and each static step in the protocol READMEs too
([`EXTENSIBILITY.md`](../../../convention/EXTENSIBILITY.md#static-methods)).

Every step is public, so a runtime that cannot subclass the entry calls the steps
in order itself.

## Booting

`start` is what every entry point shares. It does this, in this order:

1. Installs a default throwable handler, where `debugMode` is on.
2. Records the time the application started.
3. Sets the project's base path from `dir`.
4. Sets the default timezone from `timezone`. An id that does not exist throws
   `ApplicationInvalidTimezoneIdException`.
5. Constructs the provider collection, and the container with it.
6. Constructs the protocol's application.
7. Registers the config, the provider collection, the container and the application
   on the container.
   The application goes in under the shared contract and under its protocol's
   contract.
8. Registers the config under its protocol's config contract.
9. Runs each callback the config names.
10. Loads the container data into the provider collection.

One class in each protocol supplies step 6, step 8, and the protocol binding in
step 7. That class is `Entry/Abstract/App` in Http, Grpc and Queue, and `Entry/App`
in Cli. The shared boot does every other step.

Steps 5 through 10 are one operation of their own, `app`. It takes the config
and returns the booted application. `start` runs steps 1 through 4 and then
calls `app`. Steps 1 through 4 change the whole process, and `app` changes
nothing outside the container it builds. So a caller that already runs in a
booted process, such as a Cli command that reads another protocol, calls the
protocol entry's `app` rather than `start`. The caller keeps its own throwable
handler, base path, start time and timezone.

The protocol's own entry point then takes over. It installs the configured
throwable handler where `debugMode` is on, resolves the handler for the
protocol, builds the unit of work, and runs it.

An application that wants the boot's result without running a unit of work calls
`start` itself:

```text
// App is the Http entry point, Http/Application/Entry/App.
app = App.start(new Config())

container = app.getContainer()
```

### What the application answers

`ApplicationContract` is what every application answers:

| Operation                  | Answers                                        |
| -------------------------- | ---------------------------------------------- |
| `getContainer`             | the container this application built           |
| `getProviders`             | every component provider the tree collected    |
| `getContainerProviders`    | the service providers collected from the tree  |
| `getEventProviders`        | the listener providers collected from the tree |
| `publishProviderCallbacks` | runs the config's publish callbacks            |
| `getEnvironment`           | which environment this is                      |
| `getDebugMode`             | whether debug mode is on                       |
| `getVersion`               | the application's version                      |

Each protocol's entry boots that protocol's own application. Its
`ApplicationContract` extends this one and adds the reader for the protocol's
routes, and the protocol's README names it.

`getProviders` walks the tree on the first call and keeps the result. The other
collecting operations read that result, and each one keeps its own collection.
So a second call reads the collection rather than building it again.

```text
app = container.getSingleton(ApplicationContract)

// Every component provider the config's list reached.
providers = app.getProviders()
```

## Booting without the cache, and then with it

**Every port boots with no generated data at all.** The provider tree is
walkable at run time, so build and test the application that way first.

With nothing generated, the boot finds no container data. It registers each
service provider the tree collected on the provider collection, and then stores the result as the container
data. The boot ends with a collection that holds every publisher.

The cache is a cold-start optimization. A process that handles one unit of work
and then exits pays the whole boot cost every time. That process is where the
generated data earns its place. A persistent runtime pays the cost once.

To boot with the cache, register the generated data in a callback the config
names. The boot runs every callback before it loads the container data, so the
data is already there and the boot walks nothing:

```text
class Config extends HttpConfig {

    construct() {
        super(
            // ...the rest of the config
            callbacks: [
                [AppHttpComponentProvider, "publishData"],
            ],
        )
    }
}
```

```text
class AppHttpComponentProvider implements ComponentProviderContract {

    static publishData(app) {
        app.getContainer().setSingleton(ContainerData, new AppContainerData())
    }

    // ...the component provider operations
}
```

An application that wants the generated data in one environment and the walk in
another branches on `getDebugMode` inside that callback. The build tool writes
one generated class per component, and
[`DATA_CACHE.md`](../../../convention/DATA_CACHE.md) names each one.

Warning: a binding registered outside a provider reaches the uncached run only.
The build tool reads providers, so it never sees that binding. Register every
binding in a provider.

## Resolving a path inside the project

`Directory` resolves a path inside the project. The boot sets the base path from
the config's `dir`, and every operation resolves from there.

| Operation                   | Returns                               |
| --------------------------- | ------------------------------------- |
| `basePath`                  | the project root                      |
| `appPath`                   | the application directory             |
| `srcPath`                   | the source directory                  |
| `dataPath`                  | the data directory                    |
| `envPath`                   | the environment directory             |
| `publicPath`                | the directory the web server serves   |
| `resourcesPath`             | the resources directory               |
| `storagePath`               | the storage directory                 |
| `frameworkStoragePath`      | the framework's own storage directory |
| `frameworkStorageCachePath` | the framework's cache directory       |
| `logsStoragePath`           | the log directory                     |
| `testsPath`                 | the test directory                    |
| `vendorPath`                | the dependency directory              |
| `path`                      | a path with the separator prepended   |

Every operation takes an optional path to append, and returns the resolved path.

A port declares an operation for each directory its own layout holds, and none
for a directory it does not.

```text
root = Directory.basePath()

template = Directory.resourcesPath("views")

logs = Directory.logsStoragePath()
```

Each segment is a value the application sets, so a project laid out differently
sets the segment rather than every path that uses it:

```text
Directory.srcPath = "lib"
```

Warning: a relative path that a call site builds itself reads the current
working directory, which the runtime decides. Resolve every path inside the
project through `Directory`.

## The child application

A persistent runtime keeps one process alive across many units of work. A
**child application** gives each unit of work its own scope over one shared
parent.

The boot happens once, in the parent. Each unit of work then gets a child, and
nothing the child registers reaches the parent. A child container gives the
container the same scope ([Container](../container/README.md)).

A child is constructed with a parent of the same protocol and the child
container. It answers `getContainer` with the child container, and it forwards
every other operation to the parent, the protocol's reader included. So the
boot's result is read once and shared, and only the container is per-request.

Each protocol that runs in worker mode has its own child and its own worker
base, and the protocol's README covers both. Cli runs one command per process,
so it has neither.

Warning: a value written to the parent container reaches every later unit of
work. Do not write to the parent container after the worker's boot returns.
Register a per-request value on the child.

An entry point that serves one unit of work per process needs none of this. The
process is the scope.

## Service registration

The component ships no service provider. The boot registers what the rest of the
framework resolves, before any provider runs:

| Binding                             | Is                                                  |
| ----------------------------------- | --------------------------------------------------- |
| `ConfigContract`                    | the application's own config class                  |
| the config's class                  | the same object, under its own name                 |
| `ContainerContract`                 | the container the boot built                        |
| `ApplicationContract`               | the application the boot built                      |
| the protocol's application contract | the same application, under the protocol's contract |
| the protocol's config contract      | the same config, under the protocol's contract      |

**One config object, under several ids.** `ConfigContract` is what a component's
provider resolves to ask whether the application overrides that component's
settings. The protocol's config contract is what the protocol's handler resolves
to read the middleware for each stage. The config's own class is what
application code resolves to read a property that no contract declares.

The component's own provider is a **component** provider.
`ApplicationComponentProvider` names components rather than bindings, and
[The light component provider](#the-light-component-provider) says what it
names.

It declares its component list and nothing else. It adds no binding, no
listener and no route of its own, so every other operation returns an empty
list.

The container's own service provider is what turns the collected service
providers into bindings. It registers each one on the provider collection and stores the
result as the container data, which is the uncached boot's last step.
