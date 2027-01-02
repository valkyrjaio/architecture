# PRINCIPLES.md — what holds in every language

These principles hold in every language. Do not violate them in a port. Each section gives the rule, and the reason where
the rule needs one. Each section also links to the document with the detail.

---

## Every language works without the cache

A provider list holds **constructed providers**. So the framework can walk the provider tree and register everything at
run time. `sindri`, the build tool, can read the same construction expression statically, and resolve the type from it.
The cache makes a cold start faster, and the framework is correct without it. See [`DATA_CACHE.md`](DATA_CACHE.md).

## The framework does not parse source

The framework has no dependency on a parser of source code (an abstract syntax tree, AST). Everything that extracts data
from source or generates code lives in `sindri`, and never in the framework. See [`projects/sindri`](../projects/sindri/README.md).

## One data class for each major component

`sindri` aggregates every provider into one generated class for each major component: container, event, HTTP, CLI, Queue
and gRPC. The framework loads one object for each component at boot. See [`DATA_CACHE.md`](DATA_CACHE.md).

## A handler signature is typed

A handler is an explicit typed closure, and its return type belongs to its protocol. A route handler takes the container
and the route. A listener handler takes the container and a map, because a listener has no route. The route is also set on
the container before the handler runs, so a handler reaches it both ways. A handler reaches the request from the
container only.

A handler attribute is a **metadata marker only**, and it never registers anything itself. See
[`HANDLERS.md`](HANDLERS.md#the-signature).

## The application config is the entry point of the build tool

`AppConfig` is what `sindri` reads, and no `valkyrja.yaml` exists. The config class of the application lists the component
providers already, and `sindri` reads the class from its source. See [`projects/sindri`](../projects/sindri/README.md#the-config-is-the-entry-point).

## A component config holds only the settings of the whole component

Each adapter gets its own config contract, and a default implementation when its settings have a usable default. The
service provider of the component publishes each contract as a separate container binding. A component config that holds
every adapter config forces an application to construct configuration for adapters that the application never uses.

An adapter contract prefixes every property with the adapter name, so one application config class can implement several
adapter contracts. See [`COMPONENT_CONFIG.md`](COMPONENT_CONFIG.md).

## No class of constants holds provider references

A provider list constructs its providers inline, so that `sindri` can read the construction expression and resolve the
type from it. A class of constants that holds provider references hides that expression. A file of constants for binding
**keys** is a different thing, and it is fine where the language needs it. See
[`CONTAINER_BINDINGS.md`](CONTAINER_BINDINGS.md).

## A design must be expressible in every language

A solution that depends on a feature only one language has is not a design. Before a shape is settled, state how each port
expresses it. See [`PORTS.md`](PORTS.md#a-design-must-be-expressible-in-every-language), which names a worked example.

## Route middleware is appended, never deduplicated

In every protocol, the framework at run time and the code that `sindri` generates append each registered middleware in
order. Neither of them removes a repeat. The same middleware scheduled twice at a stage runs twice, also when one
registration spells the qualified name of the class and the other one the simple name.

A duplicate is the bug of the developer, and the framework does not fix it silently. The generated cache must mirror
exactly what the run-time walk produces. See
[`LIFECYCLE.md`](LIFECYCLE.md#middleware-is-appended-never-deduplicated).
