# Bifrost

Implements the contract in
[`BIFROST.md`](https://github.com/valkyrjaio/architecture/blob/master/projects/valkyrja/bifrost/BIFROST.md).

## Introduction

Bifrost holds the bridges between components. A bridge gives one component a feature
that needs a second component, such as a CLI command that lists the HTTP routes.

An application adds a bridge on purpose. Nothing registers one by default, so an
application that does not use a bridge needs only the components it runs.

## The bridges

The first name is the component that gains the feature, and the second is the
component that the feature needs.

| Bridge                           | Gives                                          |
| -------------------------------- | ---------------------------------------------- |
| [`Cli/Http`](cli/http/README.md) | Cli the commands that read an HTTP application |

## Adding a bridge

Add the bridge's component provider to the config of the protocol that your
application runs:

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

A bridge that needs a setting has a config contract, which your config implements.
The bridge's own README names it.

## Errors

Each bridge has its own throwable contract. A catch of the throwable contract of one
of its two components does not catch a throwable of the bridge.
