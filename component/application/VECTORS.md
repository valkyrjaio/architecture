# Application test vectors

This document defines the inputs that the Application vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md). The `application.*` vectors of the Http, Cli, Grpc and Queue components use the same inputs.

---

## The class that a vector tests

The `<Framework>` classes of [`APPLICATION.md`](APPLICATION.md#structure) have a neutral name in an operation id. The id writes `valkyrja` for `<Framework>` and `config` for `<Framework>Config`.

**An `abstract` segment names an abstract class.** The test extends that class with a test double that adds nothing. A port that composes tests the shared value itself. A port that writes the forwarding out in each child runs the `kernel.abstract.child-application` cases on each child that it has.

**The double of `entry.abstract.app` constructs its application.** A boot needs an application, and one class in each protocol constructs the application of that protocol. The double therefore constructs the double of `kernel.abstract.valkyrja`, with the container and the config that the boot gives it. The double binds nothing for a protocol. It can also record that a step ran.

---

## A config

The input of a config vector or a `kernel` vector is a map from a config setting to its value. A setting that the input leaves out keeps the default of the config. A `kernel` vector builds its application with the shared `<Framework>Config`, in the component of a protocol too, because a kernel reads only the shared settings.

| Key                          | Holds                                                                                                                          |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `tree`                       | the fixture that defines the provider ids. It is not a setting                                                                 |
| `steps`                      | the calls on the built application, as [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md) defines them. It is not a setting |
| `providers`                  | a list of provider ids                                                                                                         |
| `callbacks`                  | the number of callbacks. Each one records its call and the value it receives                                                   |
| a key that ends `Middleware` | a list of middleware ids. `first-middleware` is a middleware test double                                                       |
| any other key                | the setting of that name, as it is                                                                                             |

```json
{
  "tree": { "fixture": "provider-tree/providers.json" },
  "providers": ["root"],
  "timezone": "America/Denver"
}
```

The id of a framework component provider is its neutral name, as [`PROVIDERS.md`](../../convention/PROVIDERS.md#the-neutral-name) defines it. The id of a framework middleware is its class name in kebab case, without the `Middleware` suffix.

The input of a `child-application` vector holds `parent`, which is the config input of the parent application. An empty input gives the parent the default config.

---

## The provider tree

The fixture `provider-tree/providers.json` holds one entry for each component provider id. The test builds one class for each id, because the walk compares providers by class. Each list in an entry is what one operation returns:

| Key          | The operation           | Its contract                             |
| ------------ | ----------------------- | ---------------------------------------- |
| `components` | `getComponentProviders` | the shared `ComponentProviderContract`   |
| `container`  | `getContainerProviders` | the shared `ComponentProviderContract`   |
| `event`      | `getEventProviders`     | the shared `ComponentProviderContract`   |
| `http`       | `getHttpProviders`      | the `ComponentProviderContract` of Http  |
| `cli`        | `getCliProviders`       | the `ComponentProviderContract` of Cli   |
| `grpc`       | `getGrpcProviders`      | the `ComponentProviderContract` of Grpc  |
| `queue`      | `getQueueProviders`     | the `ComponentProviderContract` of Queue |

An id in any list but `components` names a provider that does nothing. The test builds a provider for each id, and maps each collected provider back to its id.

**A provider implements the contract of a protocol only when its entry has the key of that protocol.** An empty list is a provider that implements the contract and returns nothing. `shared-contract-component` has no protocol key, so it implements the shared contract alone and declares no protocol getter.

Warning: this component, Http, Cli, Grpc and Queue each hold a copy of the fixture, because a case names a fixture in its own component. The five copies are the same file. Change all five together.

---

## A boot

The input of an `entry` vector describes one call of `start` or `app`:

| Key               | Holds                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------- |
| `config`          | the config class: `config`, `http-config`, `cli-config`, `grpc-config` or `queue-config` |
| `args`            | the settings of that config, as [A config](#a-config) defines them                       |
| `callbacks`       | a list of callback names                                                                 |
| `processTimezone` | the default timezone of the process before the call. The test sets it                    |

`start` sets the base path and the default timezone of the process. After a call of `start` or `app`, the test restores both.

The callback `record` counts its call. The callback `publish-container-data` registers container data of its own on the container of the application.

The input of `entry.abstract.app.bootstrap-throwable-handler` is [a config](#a-config).

A field such as `httpConfigContract` is `true` when that contract resolves to the given object. It is `false` when the contract has no binding, and in a port that does not have the contract.

```json
{
  "processTimezone": "America/Denver",
  "config": "config",
  "args": { "timezone": "Asia/Tokyo" }
}
```

---

## A directory

The input of a `directory` vector is one call of a path operation:

| Key        | Holds                                                                                    |
| ---------- | ---------------------------------------------------------------------------------------- |
| `basePath` | the base path. The test sets it before the call, and restores the old one after          |
| `segments` | a map from the name of a directory segment to its value. The test sets and restores each |
| `path`     | the argument of the operation. `null` calls the operation with no path                   |

```json
{ "basePath": "/base/path", "segments": { "srcPath": "lib" }, "path": null }
```

---

## The provider table

The operation `application.provider.component-provider.provider-lists` holds one row for each component provider of the framework. A row is a case:

- `input.component` is the neutral name of the component provider. [`PROVIDERS.md`](../../convention/PROVIDERS.md) defines the name.
- `expect` holds the neutral names in each list, in order.
- `null` states that the component provider does not implement the contract of that protocol. The test then checks that the class does not implement the contract. An empty list never stands for `null`.

| Key in `expect` | The operation of the component provider    |
| --------------- | ------------------------------------------ |
| `components`    | `getComponentProviders`                    |
| `container`     | `getContainerProviders`                    |
| `event`         | `getEventProviders`                        |
| `http`          | `getHttpProviders`, of the HTTP contract   |
| `cli`           | `getCliProviders`, of the CLI contract     |
| `grpc`          | `getGrpcProviders`, of the gRPC contract   |
| `queue`         | `getQueueProviders`, of the Queue contract |

```json
{
  "id": "http-client-lists-its-providers",
  "input": { "component": "http-client" },
  "expect": {
    "components": ["http-message"],
    "container": ["http-client"],
    "event": [],
    "http": null,
    "cli": null,
    "grpc": null,
    "queue": null
  }
}
```

The port's test maps each neutral name to a class of the port. The test fails in each of these states:

| State                                                                    | Reason                             |
| ------------------------------------------------------------------------ | ---------------------------------- |
| A list differs from its row, in a name or in the order                   | the port drifted                   |
| A component provider implements a protocol contract whose list is `null` | it serves no such protocol         |
| A component provider of the framework has no row                         | the table must state it first      |
| A row has no component provider, and `unbuiltProviders` does not name it | the port lost a component provider |
| `unbuiltProviders` names a component provider that exists                | the port must now pass the row     |

The test finds the component providers in the source of the port. A list of classes that a person keeps by hand does not find a new one.

**A list can name a component that the port has not built.** The test removes each name in `unbuiltProviders` from the expected lists before it compares them.

**A row with `"optional": true` in `input` can have no component provider.** Its component has no contract that every port shares. A port that has the component provider passes the row. The port can also list an optional component in another component provider. The test ignores the names of optional components in every `components` list, on both sides.

---

## A provider that no component lists

The operation `application.provider.component-provider.unlisted-providers` names each provider that an application registers itself. `input.provider` is its neutral name, and `input.type` is the key of the list that would hold it, from [the provider table](#the-provider-table). The result is the list of the components that list it. That list is always empty.

A row with `"optional": true` applies only to a port that ships the provider. The test also fails when the framework has a container, event or route provider that no component lists and that has no row here.
