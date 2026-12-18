# Cli

Implements
[`CLI.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/cli/CLI.md).

## Introduction

The Cli component takes a command-line invocation and writes a result back to
the person who ran it. It parses the runtime's argument vector, matches a
**command**, runs that command's code, and writes what the command produced.

A command is a route. The component holds every command the application
declares, looks one up by the name in the invocation, binds the invocation's
values to that command's declared parameters, and calls the command's handler.
Http routes a request to a controller the same way, with the same route data,
the same collection and the same dispatch.

Cli is a **protocol component**, so it runs the framework's pipeline over one
unit of work. The unit of work is an **input**, and the outcome is an
**output**.

| Http             | Cli            |
| ---------------- | -------------- |
| `Request`        | `Input`        |
| `Response`       | `Output`       |
| `RequestHandler` | `InputHandler` |

Everything a person reads or types is a value. An input holds the caller, the
command name, the arguments and the options. An output holds messages, and each
message names the formatter it wants rather than carrying rendered text. So the
same command renders in color on a terminal and plainly in a pipe.

This document assumes the framework, where the container resolves the handler
and a provider registers the commands.
[Container](../container/README.md) covers contracts, bindings and the resolve
operations.

## How the subcomponents work together

A runtime starts one run. The run passes through the subcomponents in this
order.

### The runtime builds the input

An entry point reads the runtime's argument vector and builds an input from it.
The input holds the caller, the command name, the arguments and the options.
[Cli Interaction](interaction/README.md#reading-the-input) covers the input, and
what the parser does with each token.

### The server runs the invocation

The entry point resolves the input handler from the container and passes it the
input. The input handler runs the pipeline from the first stage to the last.
The server also ships four commands, and five global options that work on every
command.
[Cli Server](server/README.md) covers those commands and options.

### Routing matches a command

The router looks up the command that the input names. Where no command matches,
the router builds an error output. Where one matches, the router binds the
input's values to the command's parameters, validates them, and calls the
command's handler. [Cli Routing](routing/README.md) covers how to declare a
command, write its handler, and read its values.

### Middleware runs at each stage

The input handler and the router run a stage of the pipeline at each step:
before the match, after the match, where no command matched, after the handler,
where a throwable was caught, and before the process ends. A middleware at a
stage forwards the call, or it answers with an output.
[Cli Middleware](middleware/README.md) covers each stage, and how to schedule a
middleware.

### The handler returns an output, and the run writes it

The handler returns an output that holds messages and an exit code. The input
handler writes the messages, runs the exiting stage, and ends the process with
the output's exit code.
[Cli Interaction](interaction/README.md#writing-output) covers how to build the
output, style its messages, and ask a question.

### A failure becomes an error output

Where the dispatch or the write raises a throwable, the input handler builds an
error output with the `ERROR` exit code. The throwable stage then decides what
the run writes. [Cli Throwable](throwable/README.md) covers the exceptions, and
how to handle one.

## An end-to-end example

A route provider declares one command, and its handler greets the name it gets.

```text
class AppCliRouteProvider implements CliRouteProviderContract {

    getControllerClasses() {
        return []
    }

    getRoutes() {
        return [
            new Route(
                name: "user:greet",
                description: "Greet a user",
                handler: [self, "greetHandler"],
                arguments: [
                    new ArgumentParameter(
                        name: "name",
                        description: "The name to greet",
                        mode: ArgumentMode.REQUIRED,
                    ),
                ],
            ),
        ]
    }
}
```

The handler is a static method on the same provider.

```text
static greetHandler(container, route) {
    greeting = "Hello, " + route.getArgumentValue("name") + "!"

    return container.getSingleton(OutputFactoryContract)
        .createOutput(exitCode: ExitCode.SUCCESS)
        .withMessages(new Message(greeting), new NewLine())
}
```

A person runs the command.

```text
myapp user:greet Melech
```

The entry point builds an input with the caller `myapp`, the command name
`user:greet`, and the argument `Melech`. The router matches `user:greet`,
validates that `name` holds a value, and calls `greetHandler`. The input handler
writes `Hello, Melech!`, and the process exits with code 0.

## Configuration

The component reads the application's CLI config, the interaction config, and
one config contract per renameable built-in.

Your application has one config class. Where it implements one of these
contracts, the component's provider binds your class. Where it does not, the
provider binds the component's own default. So implementing a contract is how
you override, and implementing nothing leaves every default in place.

### The CLI config

| Property                    | Holds                                            | Default                                      |
| --------------------------- | ------------------------------------------------ | -------------------------------------------- |
| `defaultCommandName`        | the command that runs where the input names none | `list`                                       |
| `inputReceivedMiddleware`   | the middleware scheduled at stage 1              | the help, version and interaction middleware |
| `routeMatchedMiddleware`    | the middleware scheduled at stage 2              | none                                         |
| `routeNotMatchedMiddleware` | the middleware scheduled at stage 3              | the typo middleware                          |
| `routeDispatchedMiddleware` | the middleware scheduled at stage 4              | none                                         |
| `throwableCaughtMiddleware` | the middleware scheduled at stage 5              | the log and output middleware                |
| `processExitingMiddleware`  | the middleware scheduled at stage 7              | none                                         |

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

### The interaction config

| Property        | Holds                              | Default |
| --------------- | ---------------------------------- | ------- |
| `isInteractive` | whether a question reads an answer | `true`  |
| `isQuiet`       | whether a successful run writes    | `false` |
| `isSilent`      | whether any run writes             | `false` |

The output factory copies the three flags onto every output it builds. The
interaction middleware sets them from the global options, so every command
honors those options with no code of its own.

### Renaming a built-in command or option

Each renameable built-in carries its own config contract, so an application
renames one without constructing the others. Each property holds a name with no
leading dash.

| Contract                             | Properties                                                          | Renames                                |
| ------------------------------------ | ------------------------------------------------------------------- | -------------------------------------- |
| `CliHelpCommandConfigContract`       | `helpCommandName`, `helpOptionName`, `helpOptionShortName`          | the `help` command, and `--help`       |
| `CliVersionCommandConfigContract`    | `versionCommandName`, `versionOptionName`, `versionOptionShortName` | the `version` command, and `--version` |
| `CliNoInteractionConfigContract`     | `noInteractionOptionName`, `noInteractionOptionShortName`           | `--no-interaction`                     |
| `CliQuietInteractionConfigContract`  | `quietOptionName`, `quietOptionShortName`                           | `--quiet`                              |
| `CliSilentInteractionConfigContract` | `silentOptionName`, `silentOptionShortName`                         | `--silent`                             |

```text
class Config implements ConfigContract, CliQuietInteractionConfigContract {
    quietOptionName = "hush"
    quietOptionShortName = "H"
}
```

With that config, `--hush` and `-H` set the quiet flag, and `--quiet` no longer
does.

Warning: a command name in one of these contracts moves where the option
routes, and it does not rename the command itself. The shipped command keeps
the name it declares. Declare a command under the new name as well, or the
option routes to a command that does not exist.

The two listing commands take their names from a constant and are not
renameable.

## Service registration

Each of the component's four areas carries a provider of its own.

### Interaction

| Binding                        | Is                                  |
| ------------------------------ | ----------------------------------- |
| `CliInteractionConfigContract` | your application's own config class |
| `OutputFactoryContract`        | the output factory                  |

### Routing

| Binding                   | Is                                                     |
| ------------------------- | ------------------------------------------------------ |
| `RouteCollectionContract` | the commands, and the lookup the dispatcher uses       |
| `RouteCollectorContract`  | the collector for the way this port declares a command |
| `CasterContract`          | the caster                                             |
| `RouterContract`          | the dispatcher                                         |
| the routing data          | the collected commands, as data                        |

The collection and the collector are separate. A cached run loads the
collection from data and runs no collector.

### Middleware

| Binding               | Is                             |
| --------------------- | ------------------------------ |
| one handler per stage | the chain the config scheduled |

Each handler is built, then the config's list for that stage is added to it.

### Server

| Binding                   | Is                                                  |
| ------------------------- | --------------------------------------------------- |
| `InputHandlerContract`    | the handler that runs an invocation end to end      |
| each built-in command     | bound under its own name                            |
| each server middleware    | bound under its own name                            |
| the five config contracts | your application's own config class, or the default |

```text
class CliServerServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            CliHelpCommandConfigContract: [self, "publishHelpCommandConfig"],
            InputHandlerContract: [self, "publishInputHandler"],
            ListCommand: [self, "publishListCommand"],
            CheckForHelpOptionsMiddleware: [self, "publishCheckForHelpOptionsMiddleware"],
        }
    }

    static publishHelpCommandConfig(container) {
        config = container.getSingleton(ConfigContract)

        if (config implements CliHelpCommandConfigContract) {
            container.setSingleton(CliHelpCommandConfigContract, config)

            return
        }

        container.setSingleton(
            CliHelpCommandConfigContract,
            new CliHelpCommandConfig(),
        )
    }

    static publishInputHandler(container) {
        container.setSingleton(InputHandlerContract, new InputHandler(
            container: container,
            router: container.getSingleton(RouterContract),
            inputReceivedHandler: container.getSingleton(InputReceivedHandlerContract),
            throwableCaughtHandler: container.getSingleton(ThrowableCaughtHandlerContract),
            processExitingHandler: container.getSingleton(ProcessExitingHandlerContract),
            interactionConfig: container.getSingleton(CliInteractionConfigContract),
        ))
    }
}
```

**The input handler binding is the extension point.** An application that wants
a different handler binds its own class under the same contract in a provider
of its own. The entry point resolves the contract, so it takes whatever the
application bound.
