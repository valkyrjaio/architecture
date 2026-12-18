# Cli Routing

Part of [Cli](../README.md). Implements
[`CLI.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/cli/CLI.md).

Routing holds the commands. It turns an input into a matched command, binds the
input's values to the command's parameters, and calls the command's handler.

## Declaring a command

A command states its name, its description, its handler, and the arguments and
options it accepts.

A **route provider** is where an application declares its commands. The
provider declares them two ways, and one provider uses both:

| Method                 | Returns                                   |
| ---------------------- | ----------------------------------------- |
| `getRoutes`            | commands built as data                    |
| `getControllerClasses` | the classes to scan for a declared marker |

```text
class AppCliRouteProvider implements CliRouteProviderContract {

    getControllerClasses() {
        return [GreetCommand, UserPurgeCommand]
    }

    getRoutes() {
        return [
            new Route(
                name: "cache:clear",
                description: "Clear the application cache",
                handler: [self, "cacheClearHandler"],
                arguments: [
                    new ArgumentParameter(
                        name: "store",
                        description: "The cache store to clear",
                        mode: ArgumentMode.OPTIONAL,
                    ),
                ],
                options: [
                    new OptionParameter(
                        name: "force",
                        description: "Clear without confirmation",
                        shortNames: ["f"],
                    ),
                ],
            ),
        ]
    }
}
```

The list is a literal with no conditional logic. The build tool reads it as
written rather than running it.

A component provider returns the route providers from `getCliProviders`, and
the application's CLI config lists the component providers
([`PROVIDERS.md`](../../../convention/PROVIDERS.md)).

```text
class AppComponentProvider implements ComponentProviderContract {

    getCliProviders(app) {
        return [new AppCliRouteProvider()]
    }
}
```

### Declaring on the method that runs the command

A port whose language carries a marker declares the command beside the code
that runs it. The collector reads each class `getControllerClasses` returns and
turns every marker on it into a command. A port spells the marker its own way.

```text
class UserPurgeCommand {

    // Reached as `user:purge` and as `user:prune`.
    @Route(name: "user:purge", description: "Purge deleted users")
    @Route(name: "user:prune", description: "Purge deleted users")
    @Handler([AppCliRouteProvider, "userPurgeHandler"])
    run() { }
}
```

The marker is repeatable, so one method serves several command names.

**A marker holds a constant in most languages, so it cannot hold a closure.**
Name the handler with the handler marker, which takes a named reference. A
command built as data takes a closure where the language has one.

### Group related commands by prefixing the name

`list` prints the commands in name order, so a shared prefix shows a group
together. Name each one with its group, as `user:greet` and `user:purge`.

A port that carries a name marker prefixes every command a class declares,
joined with a dot. On the class the segment is a prefix, and on a method it is a
suffix.

```text
@Name("user")
class UserCommands {

    // Reached as `user.greet`.
    @Route(name: "greet", description: "Greet a user")
    greet() { }
}
```

## Writing a handler

A handler takes the container and the matched route, and it returns an output
([`HANDLERS.md`](../../../convention/HANDLERS.md)). It is the one thing the
component calls, so it resolves the command class and calls it.

```text
static greetHandler(container, route) {
    return container.getSingleton(GreetCommand).run()
}
```

The matched route is registered in the container before the handler runs. So a
command class takes the route through its constructor, and it reads its values
from there.

```text
class GreetCommand {

    construct(route: RouteContract, outputFactory: OutputFactoryContract) { }

    run() {
        name = this.route.getArgumentValue("name")
        shout = this.route.hasProvidedOption("shout")

        greeting = "Hello, " + name + "!"

        return this.outputFactory
            .createOutput()
            .withMessages(
                new Message(shout ? upperCase(greeting) : greeting),
                new NewLine(),
            )
    }
}
```

Register the command class in a service provider, the same as any other
service. A port ships a `Controller` base whose constructor takes the input and
the output factory. Extend it, or take what the command needs directly.

The input is registered in the container as well, and so is the final output
after dispatch.

## Arguments and options

An **argument** is positional. An **option** is named, and it carries one long
name and any number of short names, so one option answers to several spellings.

| Value              | On an argument              | On an option                                |
| ------------------ | --------------------------- | ------------------------------------------- |
| `name`             | required                    | required, and it is the long name           |
| `description`      | required                    | required                                    |
| `cast`             | the type the values cast to | the type the values cast to                 |
| `mode`             | `REQUIRED` or `OPTIONAL`    | `REQUIRED` or `OPTIONAL`                    |
| `valueMode`        | `DEFAULT` or `ARRAY`        | `NONE`, `DEFAULT` or `ARRAY`                |
| `shortNames`       | —                           | the one-letter spellings of the same option |
| `defaultValue`     | —                           | what a read falls back to                   |
| `validValues`      | —                           | the values the invocation may give          |
| `valueDisplayName` | —                           | the placeholder the help page prints        |

Give each one a description. The help page prints that description, and it is
the only place a person reads what the parameter is for.

The component ships a ready-made option parameter for each global option, so a
command that wants one adds it rather than declaring it again.

### An argument takes one value, or every value left

A `DEFAULT` argument takes at most one value, and the router binds the
invocation's positional values to the declared arguments in declaration order.
An `ARRAY` argument takes every positional value left, so declare it last.

```text
@Route(name: "files:process", description: "Process files")
@ArgumentParameter(
    name: "paths",
    description: "The file paths to process",
    mode: ArgumentMode.REQUIRED,
    valueMode: ArgumentValueMode.ARRAY,
)
run() {
    // myapp files:process a.txt b.txt c.txt
    for (argument in this.route.getArgument("paths").getArguments()) {
        path = argument.getValue()
    }
}
```

### An option takes a value, takes none, or repeats

| Value mode | The option                                     |
| ---------- | ---------------------------------------------- |
| `DEFAULT`  | takes one value                                |
| `NONE`     | takes no value, and is a flag                  |
| `ARRAY`    | repeats, and collects every value it was given |

```text
@Route(name: "user:export", description: "Export users")
@OptionParameter(
    name: "format",
    description: "The export format",
    valueDisplayName: "format",
    defaultValue: "json",
    shortNames: ["f"],
    validValues: ["json", "csv"],
)
run() {
    // myapp user:export --format=csv
    // myapp user:export -f=csv
    format = this.route.getOptionValue("format")
}
```

**Read a flag with the provided question, not with a value.** A `NONE` option
carries no value at all, so a read of its value answers nothing.

```text
// Wrong. A `NONE` option never holds a value.
isDryRun = this.route.getOptionValue("dry-run") != ""

// Right. The question is whether the invocation gave the option.
isDryRun = this.route.hasProvidedOption("dry-run")
```

### Reading the values off the route

| Method                                      | Answers                                    |
| ------------------------------------------- | ------------------------------------------ |
| `hasArgument` / `hasOption`                 | whether the command declares the parameter |
| `hasProvidedArgument` / `hasProvidedOption` | whether the invocation gave it             |
| `getArgumentValue` / `getOptionValue`       | the first value, or a default              |
| `getArgument` / `getOption`                 | the parameter itself, with every value     |

The router keeps every declared parameter on the route, whatever the invocation
gave. So the first pair answers what the command declares, and the second pair
answers what the person typed.

A value read takes the parameter name first and a default second. An option
reads three sources in order: the first value the invocation gave, the default
the call site passes, then the `defaultValue` the option declares. An argument
declares no default, so it reads the first two.

```text
// The `format` option declares a default value of "json".
format = route.getOptionValue("format")

namespace = route.getArgumentValue("namespace", "all")
```

Match an option by its long name. A short name is a spelling of the invocation,
not a name the route is keyed by.

### A declared type is validated before the handler runs, and cast on read

The router checks every value against its declaration before it calls the
handler. A missing required parameter, a repeated single-value option, a value
outside the valid values, and a value on an option that takes none each fail
there. So no handler code runs on an invalid invocation, and the failure
reaches the throwable stage as an error output.

The cast itself happens on read. A parameter holds the cast and converts
nothing. The **caster** takes the parameter and returns its values cast, and
the caster holds the container
([`STATIC_METHODS.md`](../../../convention/STATIC_METHODS.md)).

```text
class WorkCommand {

    construct(route: RouteContract, caster: CasterContract) { }

    @Route(name: "queue:work", description: "Work the queue")
    @ArgumentParameter(
        name: "workers",
        description: "The worker count",
        cast: new Cast(CastType.int),
        mode: ArgumentMode.REQUIRED,
    )
    run() {
        // myapp queue:work 4
        [workers] = this.caster.getCastValues(this.route.getArgument("workers"))
    }
}
```

The route's own readers hand back the raw string, so a handler that wants the
typed value asks the caster. A parameter that declares no cast gives the caster
nothing to apply, and its values come back as they arrived.

**Register a cast type as a service.** The caster resolves the cast's type with
the operation for a service, and that operation is the one that takes the value
as an argument ([Container](../../container/README.md)). The framework registers
every type its own cast types name, so a framework cast needs nothing further.

An application that casts to a type of its own registers that type under the id
the cast names, and reads the raw value from the argument the caster passes.
