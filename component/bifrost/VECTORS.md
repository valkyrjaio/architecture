# Bifrost test vectors

This document defines the inputs that the Bifrost vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

---

## The config of Cli/Http

The input of `bifrost.cli.http.provider.cli-http-service-provider.publish-config` names the config that the container holds under `ConfigContract`. The test registers the provider and resolves `CliHttpConfigContract`:

| `config`          | The config class                                                        |
| ----------------- | ----------------------------------------------------------------------- |
| `cli-config`      | the `CliConfig` of the framework, which does not implement the contract |
| `cli-http-config` | a test double that extends `CliConfig` and implements the contract      |

```json
{ "config": "cli-http-config" }
```
