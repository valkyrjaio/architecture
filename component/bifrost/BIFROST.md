# Bifrost

The bridges between components: what a bridge is, where it lives, and the names and
behavior every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of the Bifrost README, which every port carries. Each bridge has a
master README of its own.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What a bridge is

**A bridge is a component that connects two other components.** It holds code that
needs both, and that neither one can hold without a dependency on the other. A CLI
command that lists the HTTP routes needs Cli and Http, so a bridge holds the command.

**A bridge depends on both of its components, and neither one depends on the
bridge.** Neither one imports a class of the bridge, and neither one registers the
bridge by default. So an application that uses Cli alone needs nothing from Http.

Code that uses a second component is not always a bridge. The table in
[The bridges](#the-bridges) names every bridge, and all other code stays in its
component. Three kinds of code are not a bridge:

- **Code that the component's own purpose needs.** The component depends on the second
  component, such as Auth on Session.
- **An entry that a protocol needs to work.** `Queue/Application/Entry/PushApp`
  receives its jobs over Http, and it stays in Queue. It is a default entry of the
  protocol, and it works with several processors.
- **An adapter behind a component's own contract**, such as a session store that keeps
  its data in Cache. The adapter stays in the component that owns the contract.

---

## Where a bridge lives

The path is `Bifrost/<Host>/<Added>`:

- `<Host>` is the component that gains something.
- `<Added>` is the component that it gains it from.

`Bifrost/Cli/Http` gives Cli the commands that read Http. The order states the
direction, so `Bifrost/Http/Cli` is a different bridge.

`Bifrost` and `Bifrost/<Host>` are segments of the path, and they hold no class. No
component provider registers every bridge, and no throwable covers every bridge.

---

## Names

**A class of a bridge takes the prefix `<Host><Added>`**, such as `CliHttp`, where
the class needs a prefix. [`PROVIDERS.md`](../../convention/PROVIDERS.md) and
[`THROWABLES.md`](../../convention/THROWABLES.md) say which classes need one. `Bifrost`
is never part of a class name.

**A bridge has its own throwable contract and its own base exceptions.** They extend
the framework's, as every component's do. So a catch of the throwable contract of
Cli does not catch a throwable of `Bifrost/Cli/Http`.

A port whose container keys are strings gives each bridge a constants class of its
own, `<Host><Added>ServiceId`
([`CONTAINER_BINDINGS.md`](../../convention/CONTAINER_BINDINGS.md)).

---

## Adding a bridge to an application

**Nothing registers a bridge by default.** An application adds the bridge's
component provider to the config of the protocol it runs.

A bridge that needs a setting has a config contract of its own
([`COMPONENT_CONFIG.md`](../../convention/COMPONENT_CONFIG.md)). The application's
config implements that contract.

---

## The bridges

| Bridge     | Gives                                          |
| ---------- | ---------------------------------------------- |
| `Cli/Http` | Cli the commands that read an HTTP application |

When a command that reads a gRPC or a queue application is added, its bridge takes the
same shape, in `Bifrost/Cli/Grpc` or `Bifrost/Cli/Queue`.

### Cli/Http

| Class                                                          | Is                                                                |
| -------------------------------------------------------------- | ----------------------------------------------------------------- |
| `Data/Contract/CliHttpConfigContract`                          | holds `httpConfig`, the HTTP config that a command boots          |
| `Command/ListCommand`                                          | `http:list`, which lists the HTTP routes                          |
| `Command/Constant/CommandName`                                 | the name of `http:list`, which an application does not rename     |
| `Provider/CliHttpComponentProvider`                            | the component provider an application adds to read HTTP           |
| `Provider/CliHttpServiceProvider`                              | binds the config contract and the command                         |
| `Provider/CliHttpCliRouteProvider`                             | declares the command                                              |
| `Throwable/Contract/CliHttpThrowable`                          | the bridge's throwable contract                                   |
| `Throwable/Exception/Abstract/CliHttpInvalidArgumentException` | the caller's-failure base                                         |
| `Throwable/Exception/Abstract/CliHttpRuntimeException`         | the run-time-failure base                                         |
| `Throwable/Exception/CliHttpMissingConfigException`            | the application config does not implement `CliHttpConfigContract` |

An application adds `CliHttpComponentProvider` to its Cli config's providers, and its
Cli config implements `CliHttpConfigContract`.

**`CliHttpConfigContract` has no usable default**, so it has no default
implementation. `CliHttpServiceProvider` binds the application's config when the
config implements the contract. It throws `CliHttpMissingConfigException` when the
config does not implement the contract.

**A command boots a fresh application for the protocol it reads.** `http:list` calls
`app` on `Http/Application/Entry/App` with `httpConfig`. It then reads the route
collection from that application's container. The bridge never registers the Http
components in the Cli application, and `app` leaves the Cli process's own
process-wide state as it is
([`APPLICATION.md`](../application/APPLICATION.md#booting)).

---

## Permitted variation

| Variation                | Reason                                                      |
| ------------------------ | ----------------------------------------------------------- |
| how a path is spelled    | each port spells a segment as its language does             |
| which bridges a port has | a port has a bridge only when it has both of its components |

Nothing else varies.
