# Cli Throwable

Part of [Cli](../README.md). Implements
[`CLI.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/cli/CLI.md).

Throwable holds the contract that every Cli throwable implements, and the two
abstract bases that every Cli exception extends.

| Type                          | Is                                                             |
| ----------------------------- | -------------------------------------------------------------- |
| `CliThrowable`                | the contract of every Cli throwable, under `ValkyrjaThrowable` |
| `CliRuntimeException`         | the abstract base of every Cli runtime exception               |
| `CliInvalidArgumentException` | the abstract base of every Cli invalid-argument exception      |

Each other subcomponent adds a contract and two abstract bases of its own, named
for that subcomponent. `CliRoutingThrowable` extends `CliThrowable`, and
`CliRoutingRuntimeException` extends `CliRuntimeException`. Every base is
abstract. The framework throws only a concrete exception.

## The exceptions

| Exception                                       | Thrown when                                                                      |
| ----------------------------------------------- | -------------------------------------------------------------------------------- |
| `CliInteractionInvalidOptionNameException`      | the input parser makes an option from a token that does not start with a dash    |
| `CliInteractionInvalidNonEmptyValueException`   | the input parser makes an option with an empty name                              |
| `CliInteractionInvalidEmptyValueException`      | a combined group of short flags carries a value, as `-abc=1`                     |
| `CliInteractionNoFormatterException`            | a caller reads the formatter of a message that has none                          |
| `CliInteractionNoValidationCallableException`   | a caller reads the validation callable of an answer that has none                |
| `CliInteractionExpectedQuestionOutputException` | the question writer gets a message that is not a question                        |
| `CliInteractionFileWriteException`              | a file output writes part of the data, or none of it                             |
| `CliInteractionStreamWriteException`            | a stream output writes part of the data, or none of it                           |
| `CliInteractionUnwritableStreamException`       | a stream output holds a closed stream, or a stream opened only to read           |
| `CliRoutingInvalidRouteNameException`           | a caller gets a command by a name that the collection does not hold              |
| `CliRoutingInvalidArgumentNameException`        | a caller gets an argument that the route does not declare                        |
| `CliRoutingInvalidOptionNameException`          | a caller gets an option that the route does not declare                          |
| `CliRoutingArgumentValuesValidationException`   | the router validates an argument that is missing, or that got too many values    |
| `CliRoutingOptionValuesValidationException`     | the router validates an option that is missing, repeated, or outside its values  |
| `CliRoutingInvalidOptionWithValueException`     | a `NONE` option gets a value                                                     |
| `CliRoutingNoCastException`                     | a caller reads the cast of a parameter that declares none                        |
| `CliRoutingNoHelpTextException`                 | a caller reads the help text of a command that has none                          |
| `CliRoutingInvalidHelpTextCallableException`    | a command gets help text that is not a named reference                           |
| `CliRoutingNoRouteHandlerException`             | the collector reads a marked method with no handler, or a command with none runs |

## Handling a failure

The input handler catches every throwable that the dispatch or the write raises,
and it passes the throwable to the throwable stage. So a throwable middleware is
where an application turns a failure into a report.

Test the throwable against a contract, not against a base. `CliThrowable`
matches every Cli throwable, and a subcomponent's contract matches only the
throwables of that subcomponent.

```text
class UsageErrorMiddleware implements ThrowableCaughtMiddlewareContract {

    throwableCaught(input, output, throwable, handler) {
        if (throwable implements CliRoutingThrowable) {
            output = output
                .withExitCode(ExitCode.USAGE_ERROR)
                .withMessages(new ErrorMessage(throwable.getMessage()), new NewLine())
        }

        return handler.throwableCaught(input, output, throwable)
    }
}
```

[Cli Middleware](../middleware/README.md) covers the throwable stage, and how to
schedule a middleware there.
