# Cli test vectors

This document defines the inputs that the Cli vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

---

## The application

The `cli.application.*` vectors use the inputs, the fixture and the test doubles that the Application component defines ([`VECTORS.md`](../application/VECTORS.md)).

---

## The config of the Http subcomponent

The input of `cli.http.provider.cli-http-service-provider.publish-config` names the config that the container holds under `ConfigContract`. The test registers the provider and resolves `CliHttpConfigContract`:

| `config`          | The config class                                                        |
| ----------------- | ----------------------------------------------------------------------- |
| `cli-config`      | the `CliConfig` of the framework, which does not implement the contract |
| `cli-http-config` | a test double that extends `CliConfig` and implements the contract      |

```json
{ "config": "cli-http-config" }
```
