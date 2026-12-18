# Cli Interaction

Part of [Cli](../README.md). Implements
[`CLI.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/cli/CLI.md).

Interaction holds the values a person types and reads: the input, the output,
and the messages an output carries.

## Reading the input

An input is the parsed invocation.

| Method           | Returns                                     |
| ---------------- | ------------------------------------------- |
| `getCaller`      | the binary the person ran                   |
| `getCommandName` | the command name, or the configured default |
| `getArguments`   | every positional value, in order            |
| `getOptions`     | every option the invocation gave            |
| `getOption`      | every value given for one name              |
| `hasOption`      | whether the invocation gave the name        |

```text
input = container.getSingleton(InputContract)

caller = input.getCaller()           // "myapp"
command = input.getCommandName()     // "user:greet"
formats = input.getOption("format")
```

`getOption` returns a list, because an option repeats. An argument carries its
value, and an option carries its name, its value, and whether it was spelled
long or short.

**Prefer the route's parameters inside a command.** The route's values are
validated, and the caster casts them. Read the input for an option no command
declares, or for a positional value outside the declared parameters.

An input is immutable. Each writing method returns a copy.

### What the parser does with each token

The parsed result is identical in every port. How the runtime shapes the vector
is the one legitimate per-port difference. The rules, and the index each port
reads the command name from, are in
[`PORTS.md`](../../../convention/PORTS.md).

- The first token is the **caller**.
- The second token is the **command name**, where it is neither an option nor
  the end-of-options marker. Where it is one of those, the configured default
  command name applies.
- Every later token that does not start with a dash is an **argument** value.
- Every token that starts with a dash is an **option**, wherever it sits on the
  line.

An option token takes these forms:

- `--name=value` sets a long option's value. The parser splits on the first
  `=`, so `--filter=a=b` keeps the value `a=b`.
- `--name` sets a long option with no value, which is a flag.
- `-n=value` sets a short option's value, and `-n` sets a short flag.
- `-abc` is the three short flags `-a`, `-b` and `-c`. A combined group carries
  no value.
- `--` ends option parsing. Every later token is an argument, including one
  that starts with a dash.
- A lone `-` is an argument. It names standard input by convention. At the
  second position it sets the command name, the same as any other token there.

```text
myapp user:greet Melech --shout -n=3 -- --literal-argument
```

The caller is `myapp` and the command is `user:greet`. The arguments are
`Melech` and `--literal-argument`. The options are `shout`, with no value, and
`n`, with the value `3`.

## Writing output

An output carries messages and an exit code. Build one through the **output
factory**, add messages, and return it.

```text
return this.outputFactory
    .createOutput(exitCode: ExitCode.SUCCESS)
    .withMessages(
        new SuccessMessage("Done."),
        new NewLine(),
    )
```

An output is immutable, like every message type in the framework.

| Method                                   | Does                                  |
| ---------------------------------------- | ------------------------------------- |
| `withMessages`                           | replaces the messages not yet written |
| `withAddedMessage` / `withAddedMessages` | appends                               |
| `withExitCode`                           | sets the exit code                    |
| `writeMessages`                          | writes, and records what it wrote     |

Every one of them returns a copy. Return the copy.

The input handler writes the messages after the command returns, so a command
queues messages rather than writing them. A command that must write early calls
the write itself and keeps the copy the call returns.

### Where the output goes

The factory builds one output per destination.

| Factory method       | Writes to                                   |
| -------------------- | ------------------------------------------- |
| `createOutput`       | the standard output stream, with formatting |
| `createPlainOutput`  | the standard output stream, with none       |
| `createFileOutput`   | a file, which it appends to                 |
| `createStreamOutput` | a stream the caller holds                   |
| `createEmptyOutput`  | nowhere                                     |

Each one takes the exit code and any number of messages, and each copies the
run's three interaction flags from the interaction config.

Warning: a flag suppresses a file write and a stream write as well as a
terminal write. Construct the output directly where the destination must take
the messages whatever the flags say.

A file output never truncates, so it keeps what each earlier run wrote. The
caller owns the truncation.

### A message, a formatter, a format and a writer

Four pieces produce one line, and each one holds a separate decision.

| Piece       | Holds                                                  |
| ----------- | ------------------------------------------------------ |
| a message   | the text, and the formatter it wants                   |
| a formatter | the formats one style is made of                       |
| a format    | one attribute of a style, and the codes that switch it |
| a writer    | the handling that one kind of message needs            |

A message names the formatter it wants. It never writes an escape sequence
itself, so the output decides whether the style reaches the destination at all.

| Message          | Is                                                      |
| ---------------- | ------------------------------------------------------- |
| `Message`        | a line of text, with an optional formatter              |
| `SuccessMessage` | a line that reports work that completed                 |
| `WarningMessage` | a line that reports something a person should notice    |
| `ErrorMessage`   | a line that reports a failure                           |
| `Banner`         | a padded block around a message, in the message's style |
| `NewLine`        | vertical space                                          |
| `Messages`       | several messages, concatenated                          |
| `Header`         | the application's identity block                        |
| `Question`       | a prompt that waits for an answer                       |
| `Answer`         | what a person typed, and the validation of it           |
| `Progress`       | the state of work that takes long enough to report      |

A message carries no line break of its own. Compose one with a new line.

```text
output = output.withAddedMessages(
    new Banner(new ErrorMessage("Deployment failed.")),
    new NewLine(),
    new Message("Check the log for details."),
    new NewLine(),
)
```

A formatter holds the formats a style is made of. There is one format per
attribute: the text color, the background color, and the style itself.

```text
message = new Message(
    "Heads up!",
    new Formatter(
        new TextColorFormat(TextColor.CYAN),
        new StyleFormat(Style.BOLD),
    ),
)
```

The component ships a formatter for four of the message kinds: the error, the
question, the success and the warning. It ships one more for a highlighted run
of text. Every other kind that holds its own text writes that text unstyled
unless it is given a formatter. A kind that wraps another message keeps the
wrapped message's style. Extend the base formatter for a style of your own.

A writer handles one kind of message. It answers whether a message is its own,
and it does the handling for the one it claims. Every output carries the
question writer, because a question needs a read rather than a write.

```text
class ProgressWriter implements WriterContract {

    shouldWriteMessage(message) {
        return message implements ProgressContract
    }

    write(output, message) {
        // ...
    }
}

output = output.withWriters(new QuestionWriter(), new ProgressWriter())
```

Warning: a writer list replaces the list the output holds. Include the question
writer, or the output writes a question's text and reads no answer.

### The identity header

A command prints a header that identifies the application and names the work it
is about to do. The header holds the application's name and version, an icon,
the framework version the application was built against, the language runtime
version, the project root, a description of the action, and the command name.

The framework version and the runtime version are separate lines. They describe
different relationships, and they change for different reasons.

```text
output = this.outputFactory
    .createOutput()
    .withMessages(new Header(appName, appVersion, this.route))
```

The header reads the action's description and the command name off the matched
route. It reads the application's name and version from the application's
config, and it reads the icon, the framework version and the runtime version
from the framework's own info constants. Each value has a writing method, so a
command overrides any one of them.

### Structure the output before you fill it

A command produces the header, then its work, then a summary. Four rules hold
in every port:

- **A step reports one line.** A detail line appears under a step only where
  that step has something to say, so a run with nothing to report stays short.
- **A status label is one word**, and the set of labels is closed.
- **Color is decorative.** The text carries every fact that color carries, so a
  pipe and a reader with no color lose nothing.
- **One structure handles every outcome.** The layout that reports success
  reports partial failure, total failure and a run that did nothing. A port
  does not design a second layout for a failure.

### Asking a question

A question is a message that waits. It pairs with an **answer**, which holds
the default response, the allowed responses, and an optional validation
callable. The question's own callable receives the output and the final answer,
and it returns the output to continue with.

```text
question = new Question(
    "Drop all tables?",
    function (output, answer) {
        if (answer.getUserResponse() != "yes") {
            return output
        }

        return output.withAddedMessages(
            new SuccessMessage("Tables dropped."),
            new NewLine(),
        )
    },
    new Answer(defaultResponse: "no", allowedResponses: ["yes", "no"]),
)

return this.outputFactory
    .createOutput()
    .withMessages(question)
```

The rendered prompt lists the allowed responses and the default. An empty
response leaves the answer as it was, so the default stands. A response outside
the allowed list asks the question again, unless the validation callable
accepts it.

**Write a question as though the run is unattended.** The framework supplies
the default answer at every level that reads no answer, and a closed or empty
standard input behaves the same way. So a command written this way also runs in
a pipeline.

### The run's level

A run carries three independent flags, and the combination of them decides what
reaches the person.

| Flag        | Set                                | Clear                                | Default |
| ----------- | ---------------------------------- | ------------------------------------ | ------- |
| silent      | no message is written              | the flags below decide               | clear   |
| quiet       | a successful run writes no message | a successful run writes its messages | clear   |
| interactive | a question reads an answer         | a question takes its default answer  | set     |

Each row holds where no row above it applies, so silent beats the other two and
quiet beats interactive.

**Quiet keys on the outcome, not on the message kind.** A run that succeeds
writes nothing at all, and a run that fails writes everything it would normally
write. So quiet suppresses the output of a run nobody needs to read, rather
than filtering the messages of every run.

A question reads an answer only on an interactive run that is neither quiet nor
silent. Every other run keeps the answer the question already holds.

The three flags live on one interaction config, and the option that selects
each level carries its own config contract.
[Renaming a built-in command or option](../README.md#renaming-a-built-in-command-or-option)
covers those contracts.

A command overrides any flag on an output of its own.

### Report the outcome with an exit code

Return the code that names what happened, from the enum rather than as a bare
integer. The process exits with the code the output reports.

| Case             | Value | Reports                            |
| ---------------- | ----- | ---------------------------------- |
| `SUCCESS`        | 0     | a normal exit                      |
| `ERROR`          | 1     | a general error                    |
| `USAGE_ERROR`    | 64    | a command used incorrectly         |
| `DATA_ERROR`     | 65    | bad input data                     |
| `NO_INPUT`       | 67    | an input that was not found        |
| `NO_USER`        | 68    | a user that does not exist         |
| `UNAVAILABLE`    | 69    | a service that is unavailable      |
| `SOFTWARE_ERROR` | 70    | an internal software error         |
| `OS_ERROR`       | 71    | an operating system error          |
| `OS_FILE_ERROR`  | 72    | an operating system file error     |
| `CANT_CREATE`    | 73    | an output file it cannot create    |
| `IO_ERROR`       | 74    | a read or a write that failed      |
| `TEMP_FAIL`      | 75    | a temporary failure, worth a retry |
| `PROTOCOL_ERROR` | 76    | a remote error in a protocol       |
| `NO_PERMISSION`  | 77    | permission denied                  |
| `CONFIG_ERROR`   | 78    | a configuration error              |
| `AUTO_EXIT`      | 255   | a reserved outcome                 |

**A warning is a message, not an outcome.** There is no warning exit code, so a
run that warns and succeeds exits successfully and fails no build. An
application that wants a warning to fail returns a failing code itself.

The exit code also takes a plain integer, for a code the enum does not name.
