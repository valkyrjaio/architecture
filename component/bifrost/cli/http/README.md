# Bifrost Cli Http

Implements the `Cli/Http` bridge of
[`BIFROST.md`](https://github.com/valkyrjaio/architecture/blob/master/component/bifrost/BIFROST.md#clihttp).

## Introduction

This bridge holds the CLI commands that read an HTTP application.
An application adds it on purpose, when it has an HTTP application beside its
CLI one. Nothing registers it by default.

| Command     | Does                                                    |
| ----------- | ------------------------------------------------------- |
| `http:list` | lists the routes of the HTTP application, by its config |

`http:list` is a listing command, so it takes its name from the `CommandName`
constant, and an application does not rename it.

## Adding the commands

Do two things in your CLI config:

1. Add `CliHttpComponentProvider` to `providers`.
2. Implement `CliHttpConfigContract`, and set `httpConfig` to the config that
   your HTTP entry point runs with.

```text
class Config extends CliConfig implements CliHttpConfigContract {

    // The config the application's own HTTP entry point runs with.
    httpConfig = new HttpAppConfig()

    construct() {
        super(
            dir: "/srv/orders",
            key: "a secret this environment holds",
            providers: [
                new AppCliComponentProvider(),
                new CliHttpComponentProvider(),
            ],
        )
    }
}
```

Warning: `CliHttpConfigContract` has no default. `CliHttpServiceProvider` throws
`CliHttpMissingConfigException` when your config does not implement it. Add the component provider only with
the contract.

## How `http:list` reads the routes

`http:list` does not register the HTTP components in the CLI application. It
calls `app` on the HTTP entry point with `httpConfig`, and reads the route
collection from the container of the HTTP application that `app` returns. So
the HTTP application's bindings never reach the CLI application.

`app` changes nothing outside the container it builds. So the CLI process keeps
its own throwable handler, base path, start time and timezone
([Booting](../../../application/README.md#booting)).

```text
myapp http:list                // every HTTP route: its path, its name, and the regex of a dynamic route
```

## Configuration

`CliHttpConfigContract` declares one property.

| Property     | Holds                                  | Default |
| ------------ | -------------------------------------- | ------- |
| `httpConfig` | the HTTP config that `http:list` boots | none    |

## Service registration

| Provider                   | Registers                                                              |
| -------------------------- | ---------------------------------------------------------------------- |
| `CliHttpComponentProvider` | the two providers below                                                |
| `CliHttpServiceProvider`   | `CliHttpConfigContract`, from your config, and the `http:list` command |
| `CliHttpCliRouteProvider`  | the `http:list` route                                                  |

```text
class CliHttpServiceProvider implements ServiceProviderContract {

    publishers() {
        return {
            CliHttpConfigContract: [self, "publishConfig"],
            ListCommand: [self, "publishListCommand"],
        }
    }

    static publishConfig(container) {
        config = container.getSingleton(ConfigContract)

        if (config implements CliHttpConfigContract) {
            container.setSingleton(CliHttpConfigContract, config)

            return
        }

        // The contract has no default, so the provider throws.
        throw new CliHttpMissingConfigException("The application config does not implement CliHttpConfigContract")
    }
}
```
