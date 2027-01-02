# Cli Application

Implements the `Application` row of
[`CLI.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/cli/CLI.md),
in the shape that
[`APPLICATION.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/application/APPLICATION.md#the-protocol-application)
defines.

## Introduction

The `Application` subcomponent boots a CLI application. It builds on the
Application component, which holds what every protocol's application shares
([Application](../../application/README.md)).

| Class                                         | Is                                                       |
| --------------------------------------------- | -------------------------------------------------------- |
| `Kernel/Contract/ApplicationContract`         | the CLI application contract                             |
| `Kernel/<Framework>`                          | the CLI application                                      |
| `Provider/Contract/ComponentProviderContract` | the contract of a component provider with CLI commands   |
| `Provider/CliApplicationComponentProvider`    | the components a CLI application needs                   |
| `Data/Contract/CliConfigContract`             | the CLI application config                               |
| `Data/CliConfig`                              | the default implementation of the CLI application config |
| `Entry/App`                                   | the entry point                                          |

A CLI process runs one command and exits, so it never runs in worker mode. The
subcomponent holds no child application, no worker base and no runtime entry. Its
one entry extends the shared `Entry/Abstract/App` directly.

## Writing the CLI config

`CliConfigContract` extends `ConfigContract`, and it adds the default command
name and the middleware at each CLI stage.

| Property                    | Holds                                            | Default                                      |
| --------------------------- | ------------------------------------------------ | -------------------------------------------- |
| `defaultCommandName`        | the command that runs where the input names none | `list`                                       |
| `inputReceivedMiddleware`   | the middleware scheduled at `InputReceived`      | the help, version and interaction middleware |
| `routeMatchedMiddleware`    | the middleware scheduled at `RouteMatched`       | none                                         |
| `routeNotMatchedMiddleware` | the middleware scheduled at `RouteNotMatched`    | the typo middleware                          |
| `routeDispatchedMiddleware` | the middleware scheduled at `RouteDispatched`    | none                                         |
| `throwableCaughtMiddleware` | the middleware scheduled at `ThrowableCaught`    | the log and output middleware                |
| `processExitingMiddleware`  | the middleware scheduled at `ProcessExiting`     | none                                         |

A list you pass replaces the default, so name the defaults you keep.

```text
class Config implements ConfigContract, CliConfigContract {
    defaultCommandName = "list"

    inputReceivedMiddleware = [
        CheckForHelpOptionsMiddleware,
        CheckForVersionOptionsMiddleware,
        CheckGlobalInteractionOptionsMiddleware,
        MaintenanceModeMiddleware,
    ]
}
```

Extend `CliConfig` to take those defaults, and name the CLI component provider
of your application:

```text
class Config extends CliConfig {

    construct() {
        super(
            dir: "/srv/orders",
            key: "a secret this environment holds",
            providers: [
                new AppCliComponentProvider(),
            ],
        )
    }
}
```

## The component provider

`CliApplicationComponentProvider` names `ApplicationComponentProvider` first,
and then the CLI and Log components. Name it first in your own application's
component provider.

A component provider that declares commands implements Cli's
`ComponentProviderContract`. That contract extends the shared one and adds
`getCliProviders`:

```text
// ComponentProviderContract is Cli's, in Cli/Application/Provider/Contract.
class AppCliComponentProvider implements ComponentProviderContract {

    getComponentProviders(app) {
        return [
            new CliApplicationComponentProvider(),
        ]
    }

    getContainerProviders(app) {
        return [
            new AppCliServiceProvider(),
        ]
    }

    getEventProviders(app) {
        return []
    }

    getCliProviders(app) {
        return [
            new AppCliRouteProvider(),
        ]
    }
}
```

A CLI application that reads another protocol names the component provider of the
bridge here as well ([Bifrost Cli Http](../../bifrost/cli/http/README.md)).

## The application

Cli's `ApplicationContract` extends the shared `ApplicationContract`, and adds
one reader:

| Operation         | Answers                                         |
| ----------------- | ----------------------------------------------- |
| `getCliProviders` | the CLI route providers collected from the tree |

The boot binds the application under the shared contract and under Cli's
contract, so both resolve to the same object. The CLI routing resolves Cli's
contract.

## Pointing a shell at the entry point

`Entry/App` runs one command. Point the shell at it from the project's CLI entry
file:

```text
// The project's CLI entry file, which the shell runs.
// App is Cli/Application/Entry/App.
App.run(new Config())
```
