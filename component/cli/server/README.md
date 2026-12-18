# Cli Server

Part of [Cli](../README.md). Implements
[`CLI.md`](https://github.com/valkyrjaio/architecture/blob/26.x/component/cli/CLI.md).

Server holds the input handler, the commands the component ships, and the
middleware the component attaches to them.

## The commands the component ships

Every port ships the same four.

| Command     | Does                                           |
| ----------- | ---------------------------------------------- |
| `list`      | lists every command, with its description      |
| `help`      | prints the help page for one command           |
| `version`   | reports the application version                |
| `list:bash` | prints the command names, for shell completion |

```text
myapp list                     // every command
myapp list -n=user             // the commands whose name starts with `user`
myapp help --command=list      // the help page for one command
myapp list --help              // the same page
myapp version                  // the version
myapp list:bash myapp          // the command names, for shell completion
```

The help page prints the command's name, its description and its usage line,
then each declared parameter with its description, its mode, its value
placeholder, its valid values and its default value. The command's own help
text comes last. A command supplies that help text as a named reference that
returns a message, and a command that supplies none keeps the rest of the page.

**A command whose whole purpose is machine-readable output prints no header.**
`list:bash` is the one, because a shell reads its output. Every other command
prints one.

A global option works on every command.

| Option             | Short | Does                                |
| ------------------ | ----- | ----------------------------------- |
| `--help`           | `-h`  | prints the command's help page      |
| `--version`        | `-v`  | reports the application version     |
| `--quiet`          | `-q`  | writes nothing for a successful run |
| `--silent`         | `-s`  | writes nothing, and reads no answer |
| `--no-interaction` | `-N`  | reads no answer                     |

The first two rewrite the invocation. An input that carries `--help` becomes a
`help` invocation for the command that was named, so the help page and the
`help` command print the same thing. The other three set the run's flags.

Another component ships commands of its own through the same route-provider
contract. Http routing ships one that lists the application's routes.
