# Cli Middleware

Part of [Cli](../README.md). Implements
[`CLI.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/cli/CLI.md).

Middleware runs at a **stage** of the pipeline. Each stage has one contract and
one handler, and a middleware class implements the contract of every stage it
runs at. A middleware forwards the call through the handler chain, or it
answers with an output and stops the chain.

| Stage             | Contract                            | Runs                                     | Per command |
| ----------------- | ----------------------------------- | ---------------------------------------- | ----------- |
| `InputReceived`   | `InputReceivedMiddlewareContract`   | before the command is matched            | no          |
| `RouteMatched`    | `RouteMatchedMiddlewareContract`    | after the match, before the handler      | yes         |
| `RouteNotMatched` | `RouteNotMatchedMiddlewareContract` | where no command matched                 | no          |
| `RouteDispatched` | `RouteDispatchedMiddlewareContract` | after the handler produced an output     | yes         |
| `ThrowableCaught` | `ThrowableCaughtMiddlewareContract` | where a throwable was caught             | yes         |
| `ProcessExiting`  | `ProcessExitingMiddlewareContract`  | after the write, before the process ends | yes         |

Cli has no stage between the final output and the write. A command writes
output at any point, so there is no single moment for such a stage to occupy.
The stage numbering and what each stage guarantees are in
[`LIFECYCLE.md`](../../../convention/LIFECYCLE.md).

## What each stage takes and returns

| Stage             | Takes                             | Returns                |
| ----------------- | --------------------------------- | ---------------------- |
| `InputReceived`   | the input                         | an input, or an output |
| `RouteMatched`    | the input, and the matched route  | a route, or an output  |
| `RouteNotMatched` | the input, and an error output    | an output              |
| `RouteDispatched` | the input, the output, the route  | an output              |
| `ThrowableCaught` | the input, an output, a throwable | an output              |
| `ProcessExiting`  | the input, and the written output | nothing                |

Stage 1 returns an input, so a middleware there rewrites the invocation. The
built-in help and version middleware do that. Stage 2 returns the route, so a
middleware there rewrites the matched command. Each of the two also answers
with an output, which skips every stage up to the write.

```text
class MaintenanceModeMiddleware implements InputReceivedMiddlewareContract {

    construct(outputFactory: OutputFactoryContract, isDown: bool) { }

    inputReceived(input, handler) {
        if (this.isDown) {
            return this.outputFactory
                .createOutput(exitCode: ExitCode.UNAVAILABLE)
                .withMessages(new ErrorMessage("The application is down."))
        }

        return handler.inputReceived(input)
    }
}
```

The throwable stage receives a default error output built from the throwable,
and returning an output there is what turns a failure into a report. The stage
also receives a throwable that no command raised, because the write of the
output runs after the command returned.

The exiting stage returns nothing. The output is written already, so nothing
there changes what the person read. Deferred work belongs here, and it costs
the person nothing.

```text
class FlushLogsMiddleware implements ProcessExitingMiddlewareContract {

    construct(logger: LoggerContract) { }

    processExiting(input, output, handler) {
        this.logger.info("Process exiting.")

        handler.processExiting(input, output)
    }
}
```

Warning: a throwable in the exiting stage reaches no throwable middleware, so
the framework writes no log entry for it. Report a failure from inside the
middleware where a run must record one.

## Scheduling middleware

Middleware is scheduled **globally** in the config, one property per stage, or
**per command** on the route. Four of the six stages take a per-command list.

```text
@Route(
    name: "db:migrate",
    description: "Run database migrations",
    routeMatchedMiddleware: [ProductionGuardMiddleware],
)
@Middleware(CommandAuditMiddleware)
run() { }
```

The route's lists name a stage each. The middleware marker names no stage, and
the collector sorts the class into every stage whose contract it implements.

Both lists run at the stage they are scheduled for, global first. **Neither one
is deduplicated**, so a class scheduled twice at one stage runs twice. A
duplicate is the application's own defect, and the framework does not hide it.

The stage handlers resolve each middleware class from the container, so
register your middleware the same way you register a command class.
