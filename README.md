<p align="center"><a href="https://valkyrja.io" target="_blank">
    <img src="https://raw.githubusercontent.com/valkyrjaio/art/refs/heads/26.x/long-banner/orange/default.png" width="100%">
</a></p>

# Valkyrja Architecture

The contract every [Valkyrja][valkyrja url] port implements. It states the
hierarchy, the names and the behavior that must be the same in every language, so
a reader who knows one port can read another.

This repository is not end-user documentation, and it is not a design journal. A
document here earns its place by stating a rule that holds **across** languages.
How one language implements that rule, and why that way, lives in
`language/<name>/`.

## The promise

**An application behaves the same in every language.** A developer can write the
same application in PHP and in Go. Both versions give the same experience and the
same results. The component documents exist to keep that promise.

The promise binds the implementations that Valkyrja ships. For the same input,
configuration and platform, an implementation gives the same result in every port.
For example, two applications in two languages write the same log line for the
same record. The only exceptions are the permitted variations that a document
lists, each with its reason.

A contract in code, such as `LoggerContract`, fixes the operations and what each
one means. It can leave a detail open, such as the format of a log line. Another
author can then implement the contract with a different format. The component's
document fixes that detail for Valkyrja's own implementations.

**Ask one question of every change: can two ports give a different result?** When
the answer is yes, the component's document needs a rule, or a permitted variation
with its reason. A rule gets a test vector where
[`TEST_VECTORS.md`](convention/TEST_VECTORS.md) allows one. A port spells the
code its own way only where a document leaves the spelling to it.

## How it is organized

| Directory     | Holds                                                   |
| ------------- | ------------------------------------------------------- |
| `component/`  | one lowercase directory per component                   |
| `convention/` | a rule that holds across every component and every port |
| `language/`   | how each language implements the architecture, and why  |
| `upgrade/`    | one upgrade guide per major version                     |

The test vectors live in [Forseti](https://github.com/valkyrjaio/forseti). Each
component's directory here holds its contract and the master copy of its README.
A protocol component also holds one directory for each subcomponent:

| Entry       | Is                                                                            |
| ----------- | ----------------------------------------------------------------------------- |
| `<NAME>.md` | the contract: the hierarchy, the names and the behavior every port implements |
| `README.md` | the master copy of that component's README, which every port carries          |
| `<sub>/`    | the master copy of one subcomponent's README                                  |

A contract **carries no code example**. An example in one language becomes the
spelling a port copies, instead of the contract it has to satisfy. The examples
live in each port's own `README.md`, written from the template.

**The master carries the prose, and every port carries the master.** A port
copies it and makes only the edits that
[`component/README.md`](component/README.md) lists. So every
port's document for one component reads alike, and an edit to the prose lands
here rather than in one port's copy.

A port that needs the prose changed changes it here, and every port takes the
change.

### A feature reaches the architecture first

A change to what a component **is** lands here before it lands in any port.
[`AGENTS.md`](AGENTS.md) §1 states the rest.
[`PULL_REQUESTS.md`](convention/PULL_REQUESTS.md#cross-language-changes) holds the rule that every port changes together
in one batch.

Warning: a port that changes a component first becomes, in practice, the
definition every later port inherits. Take these steps in order:

1. Change the contract.
2. Change the template, when the sections move.
3. Open one pull request per port, in one batch.

## Start here

- [`AGENTS.md`](AGENTS.md) — the operating guide, and the golden rules
- [`LIFECYCLE.md`](convention/LIFECYCLE.md) — the pipeline stages, their order
  and what each one guarantees
- [`PORT_PARITY.md`](convention/PORT_PARITY.md) — the baseline every port
  reaches, and what parity means

## The ports

[`PORTS.md`](convention/PORTS.md) lists the ports, in the order of their
priority. [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md) gives the package
names, the build tool included.

**No port is the reference — the documents here are.** Every port is built from
`component/` and `convention/`, which is what keeps the ports from drifting
apart: one description of the framework, and one implementation of it per port.

## Components

Grouped as a reading order. The order a port **builds** them in is the tier
table in [`PORT_PARITY.md`](convention/PORT_PARITY.md), and that is the one to
follow when porting.

A marker facility and a reflection facility have no document, because each one is
shaped by what one language offers. There is no cross-port contract for either to
state. Neither has a template. A port writes those two READMEs in its own shape.

**Foundation** — everything depends on these.

| Document                                           | Covers                                      |
| -------------------------------------------------- | ------------------------------------------- |
| [`THROWABLE.md`](component/throwable/THROWABLE.md) | the failure root, and the handler           |
| [`TYPE.md`](component/type/TYPE.md)                | typed values, and identifiers               |
| [`SUPPORT.md`](component/support/SUPPORT.md)       | the clock, behind something a test controls |

**Core** — nothing runs without these.

| Document                                                 | Covers                                        |
| -------------------------------------------------------- | --------------------------------------------- |
| [`CONTAINER.md`](component/container/CONTAINER.md)       | registration, resolution, child scopes        |
| [`EVENT.md`](component/event/EVENT.md)                   | dispatch, listeners, the event id             |
| [`APPLICATION.md`](component/application/APPLICATION.md) | boot, the provider tree, config, entry points |

**Protocols** — each runs the pipeline in
[`LIFECYCLE.md`](convention/LIFECYCLE.md).

| Document                               | Covers                                 |
| -------------------------------------- | -------------------------------------- |
| [`HTTP.md`](component/http/HTTP.md)    | requests, responses, routing           |
| [`CLI.md`](component/cli/CLI.md)       | input, output, commands                |
| [`GRPC.md`](component/grpc/GRPC.md)    | calls, status, streaming, cancellation |
| [`QUEUE.md`](component/queue/QUEUE.md) | jobs, the wire envelope, outcomes      |

**Services** — one contract, adapters behind it, the application names one.

| Document                                              | Covers                                   |
| ----------------------------------------------------- | ---------------------------------------- |
| [`LOG.md`](component/log/LOG.md)                      | records, by severity                     |
| [`CACHE.md`](component/cache/CACHE.md)                | keyed values, lifetimes, tags            |
| [`SESSION.md`](component/session/SESSION.md)          | per-visitor state, and the forgery token |
| [`FILESYSTEM.md`](component/filesystem/FILESYSTEM.md) | files, local or remote                   |
| [`CRYPT.md`](component/crypt/CRYPT.md)                | two-way encryption                       |
| [`JWT.md`](component/jwt/JWT.md)                      | signed tokens                            |
| [`MAIL.md`](component/mail/MAIL.md)                   | sending to people                        |
| [`SMS.md`](component/sms/SMS.md)                      | sending to phones                        |
| [`BROADCAST.md`](component/broadcast/BROADCAST.md)    | pushing to live listeners                |
| [`VIEW.md`](component/view/VIEW.md)                   | rendering templates                      |

**Application** — the components an application builds on.

| Document                                              | Covers                          |
| ----------------------------------------------------- | ------------------------------- |
| [`AUTH.md`](component/auth/AUTH.md)                   | who the caller is               |
| [`ORM.md`](component/orm/ORM.md)                      | records in a relational store   |
| [`VALIDATION.md`](component/validation/VALIDATION.md) | rules, and what failed          |
| [`API.md`](component/api/API.md)                      | one envelope for every response |

**Bridges** — each connects two components, and an application adds it on purpose.

| Document                                     | Covers                                    |
| -------------------------------------------- | ----------------------------------------- |
| [`BIFROST.md`](component/bifrost/BIFROST.md) | what a bridge is, its names, and each one |

## Conventions

| Document                                                      | Covers                                                       |
| ------------------------------------------------------------- | ------------------------------------------------------------ |
| [`LIFECYCLE.md`](convention/LIFECYCLE.md)                     | the pipeline stages and their guarantees                     |
| [`STRUCTURE.md`](convention/STRUCTURE.md)                     | the structure taxonomy                                       |
| [`CONTRACTS.md`](convention/CONTRACTS.md)                     | what a contract is, and how languages vary                   |
| [`PROVIDERS.md`](convention/PROVIDERS.md)                     | the provider hierarchy and its contracts                     |
| [`THROWABLES.md`](convention/THROWABLES.md)                   | the exception hierarchy and its naming                       |
| [`HANDLERS.md`](convention/HANDLERS.md)                       | handler signatures and registration                          |
| [`CONTAINER_BINDINGS.md`](convention/CONTAINER_BINDINGS.md)   | binding keys, per language                                   |
| [`COMPONENT_CONFIG.md`](convention/COMPONENT_CONFIG.md)       | how a component's config is split                            |
| [`DATA_CACHE.md`](convention/DATA_CACHE.md)                   | the generated data classes                                   |
| [`SINDRI.md`](convention/SINDRI.md)                           | `sindri`, and its output                                     |
| [`METHOD_NAMING.md`](convention/METHOD_NAMING.md)             | what a method prefix promises                                |
| [`EXTENSIBILITY.md`](convention/EXTENSIBILITY.md)             | open classes, overridable steps, limits                      |
| [`ATTRIBUTES.md`](convention/ATTRIBUTES.md)                   | what an attribute declares, and its name                     |
| [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md)           | package, registry and namespace names                        |
| [`STATIC_METHODS.md`](convention/STATIC_METHODS.md)           | where a static method may live                               |
| [`COMMENTS.md`](convention/COMMENTS.md)                       | what a comment may state                                     |
| [`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md) | the writing rules for prose                                  |
| [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md) | testing, and 100% coverage                                   |
| [`TEST_VECTORS.md`](convention/TEST_VECTORS.md)               | the test data every port consumes                            |
| [`TEST_VECTOR_HARNESS.md`](convention/TEST_VECTOR_HARNESS.md) | the package that runs the vectors                            |
| [`PORT_PARITY.md`](convention/PORT_PARITY.md)                 | the baseline every port reaches                              |
| [`PRINCIPLES.md`](convention/PRINCIPLES.md)                   | what holds in every language, and why                        |
| [`PORTS.md`](convention/PORTS.md)                             | the list of the ports, and how they differ                   |
| [`ADDING_A_MODULE.md`](convention/ADDING_A_MODULE.md)         | adding a component                                           |
| [`ADDING_NEW_LANGUAGE.md`](convention/ADDING_NEW_LANGUAGE.md) | adding a port                                                |
| [`CI_TOOLS.md`](convention/CI_TOOLS.md)                       | the roles of the gate, and how to install                    |
| [`SHELL_SCRIPTS.md`](convention/SHELL_SCRIPTS.md)             | the rules for shell                                          |
| [`PULL_REQUESTS.md`](convention/PULL_REQUESTS.md)             | the target branch, the branch names, and how a change splits |
| [`REVIEWS.md`](convention/REVIEWS.md)                         | how to review your own diff, and how to answer a finding     |
| [`COMMIT_CONVENTION.md`](convention/COMMIT_CONVENTION.md)     | commit and pull request title format                         |
| [`PR_DESCRIPTION.md`](convention/PR_DESCRIPTION.md)           | what a pull request description holds                        |
| [`VERSIONING.md`](convention/VERSIONING.md)                   | the version scheme and release automation                    |
| [`VERSION_SUPPORT.md`](convention/VERSION_SUPPORT.md)         | which versions are supported                                 |
| [`UPGRADE_GUIDES.md`](convention/UPGRADE_GUIDES.md)           | how an upgrade guide is written                              |
| [`BRANCH_PROMOTION.md`](convention/BRANCH_PROMOTION.md)       | how a merged change reaches later branches                   |

## Languages

Each directory holds that port's agent guide, its provider contracts, and its
port notes.

[`php`](language/php/AGENTS.md) · [`java`](language/java/AGENTS.md) ·
[`typescript`](language/typescript/AGENTS.md) ·
[`go`](language/go/AGENTS.md) · [`python`](language/python/AGENTS.md) ·
[`kotlin`](language/kotlin/AGENTS.md)

## Keeping it true

A document that describes the old behavior is worse than no document, because the
reader trusts it. These rules follow, and
[`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md#keep-a-document-true)
holds them in full:

- **Update the document in the same pull request as the change.** Never leave it
  for a later sweep.
- **Verify a claim before you write it.** A sentence about another file is a
  claim. Open the file and read the code the sentence describes.

[valkyrja url]: https://valkyrja.io
