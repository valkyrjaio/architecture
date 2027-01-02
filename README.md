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

## Start here

[`AGENTS.md`](AGENTS.md) is the operating guide. It holds the golden rules for every
change, and it gives most other rules in a short form. The documents below have the full
rules, the reasons and the examples.

### Read before you start

Find your work in the table, and read the documents of that row first. When the work matches
more than one row, read the documents of each:

| Before you                            | Read                                                                                               |
| ------------------------------------- | -------------------------------------------------------------------------------------------------- |
| work here for the first time          | [Principles], [Ports], [Port parity], [Lifecycle]                                                  |
| start or extend a port                | [the reading order](#the-reading-order-for-a-port)                                                 |
| add a language                        | [Adding a language], [Package naming], [CI tools]                                                  |
| add a repository                      | [Repository shape], [Repository naming], [Package naming], [Copyright header]                      |
| add a component or a protocol         | [Adding a component], [Component config], [Providers], [Contracts first], the component's document |
| change a component                    | the component's document, and [Upgrade guides] for a breaking change                               |
| add a class, a contract or a method   | [Structure], [Contracts], [Method naming], [Extensibility], [Static methods]                       |
| add an exception                      | [Throwables]                                                                                       |
| add a provider, a binding or a config | [Providers], [Container bindings], [Component config]                                              |
| add a handler or an attribute         | [Handlers], [Attributes]                                                                           |
| add a middleware, a stage or an entry | [Lifecycle], [Entry points]                                                                        |
| change the build tool or the cache    | [Sindri], [Data cache]                                                                             |
| write a test, or close a coverage gap | [Testing], [Test vectors], [Vector harness]                                                        |
| write a document or a comment         | [Documentation style], [Comments]                                                                  |
| write a shell script                  | [Shell scripts]                                                                                    |
| add or change a CI tool               | [CI tools]                                                                                         |
| add or change a workflow              | [Workflow rules]                                                                                   |
| commit, or open a pull request        | [Pull requests], [Commits], [Descriptions]                                                         |
| push a change, or answer a review     | [Reviews]                                                                                          |
| choose a version, or cut a release    | [Versioning], [Version support], [Branch promotion]                                                |

[Components](#components) lists the document of each component. Then open the guide of the
language, `language/<name>/AGENTS.md`, which has the same kind of table.

### The reading order for a port

When you start or extend a port, read these in order. [Conventions](#conventions) says what
each one covers:

1. [Principles]
2. [Ports]
3. [Port parity]
4. [Lifecycle]
5. [Structure]
6. [Throwables]
7. [Container bindings]
8. [Providers]
9. [Handlers]
10. [Data cache]
11. [Component config]
12. [Sindri]
13. [Method naming]
14. [Attributes]
15. [Extensibility]
16. [Testing]
17. [Test vectors]
18. [Vector harness]

Then read the document of the component, and the guide of the language.

## How it is organized

| Directory     | Holds                                                   |
| ------------- | ------------------------------------------------------- |
| `projects/`   | one directory per project, with one per component in it |
| `convention/` | a rule that holds across every component and every port |
| `language/`   | how each language implements the architecture, and why  |
| `upgrade/`    | one upgrade guide per major version                     |

The test vectors live in [Forseti](https://github.com/valkyrjaio/forseti). Each
component's directory here holds its contract and the master copy of its README.
A protocol component also holds one directory for each subcomponent:

| Entry            | Is                                                                                                       |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| `<NAME>.md`      | the contract: the hierarchy, the names and the behavior every port implements                            |
| `contracts.json` | the proto: the shape of each contract, as [`CONTRACT_PROTO.md`](convention/CONTRACT_PROTO.md) defines it |
| `README.md`      | the master copy of that component's README, which every port carries                                     |
| `<sub>/`         | the proto of one subcomponent, and the master copy of its README                                         |

A contract **carries no code example**. An example in one language becomes the
spelling a port copies, instead of the contract it has to satisfy. The examples
live in each port's own `README.md`, written from the template.

**The master carries the prose, and every port carries the master.** A port
copies it and makes only the edits that
[`projects/README.md`](projects/README.md) lists. So every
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

## The ports

[`PORTS.md`](convention/PORTS.md) lists the ports, in the order of their
priority. [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md) gives the package
names, the build tool included.

**No port is the reference — the documents here are.** Every port is built from
`projects/` and `convention/`, which is what keeps the ports from drifting
apart: one description of the framework, and one implementation of it per port.

## Components

Grouped as a reading order. The order a port **builds** them in is the tier
table in [`PORT_PARITY.md`](convention/PORT_PARITY.md), and that is the one to
follow when porting.

A marker facility and a reflection facility have no document, because each one is
shaped by what one language offers. Neither is part of
[the baseline](convention/PORT_PARITY.md#attributes-are-not-part-of-the-baseline), so there
is no cross-port contract for either to state. Neither has a template. A port that
has one of them writes its README in its own shape.

**Foundation** — everything depends on these.

| Document                                                   | Covers                                      |
| ---------------------------------------------------------- | ------------------------------------------- |
| [`THROWABLE.md`](projects/valkyrja/throwable/THROWABLE.md) | the failure root, and the handler           |
| [`TYPE.md`](projects/valkyrja/type/TYPE.md)                | typed values, and identifiers               |
| [`SUPPORT.md`](projects/valkyrja/support/SUPPORT.md)       | the clock, behind something a test controls |

**Core** — nothing runs without these.

| Document                                                         | Covers                                        |
| ---------------------------------------------------------------- | --------------------------------------------- |
| [`CONTAINER.md`](projects/valkyrja/container/CONTAINER.md)       | registration, resolution, child scopes        |
| [`EVENT.md`](projects/valkyrja/event/EVENT.md)                   | dispatch, listeners, the event id             |
| [`APPLICATION.md`](projects/valkyrja/application/APPLICATION.md) | boot, the provider tree, config, entry points |

**Protocols** — each runs the pipeline in
[`LIFECYCLE.md`](convention/LIFECYCLE.md).

| Document                                       | Covers                                 |
| ---------------------------------------------- | -------------------------------------- |
| [`HTTP.md`](projects/valkyrja/http/HTTP.md)    | requests, responses, routing           |
| [`CLI.md`](projects/valkyrja/cli/CLI.md)       | input, output, commands                |
| [`GRPC.md`](projects/valkyrja/grpc/GRPC.md)    | calls, status, streaming, cancellation |
| [`QUEUE.md`](projects/valkyrja/queue/QUEUE.md) | jobs, the wire envelope, outcomes      |

**Services** — one contract, adapters behind it, the application names one.

| Document                                                      | Covers                                   |
| ------------------------------------------------------------- | ---------------------------------------- |
| [`LOG.md`](projects/valkyrja/log/LOG.md)                      | records, by severity                     |
| [`CACHE.md`](projects/valkyrja/cache/CACHE.md)                | keyed values, lifetimes, tags            |
| [`SESSION.md`](projects/valkyrja/session/SESSION.md)          | per-visitor state, and the forgery token |
| [`FILESYSTEM.md`](projects/valkyrja/filesystem/FILESYSTEM.md) | files, local or remote                   |
| [`CRYPT.md`](projects/valkyrja/crypt/CRYPT.md)                | two-way encryption                       |
| [`JWT.md`](projects/valkyrja/jwt/JWT.md)                      | signed tokens                            |
| [`MAIL.md`](projects/valkyrja/mail/MAIL.md)                   | sending to people                        |
| [`SMS.md`](projects/valkyrja/sms/SMS.md)                      | sending to phones                        |
| [`BROADCAST.md`](projects/valkyrja/broadcast/BROADCAST.md)    | pushing to live listeners                |
| [`VIEW.md`](projects/bragi/view/VIEW.md)                      | rendering templates                      |

**Application** — the components an application builds on.

| Document                                                      | Covers                          |
| ------------------------------------------------------------- | ------------------------------- |
| [`AUTH.md`](projects/heimdall/auth/AUTH.md)                   | who the caller is               |
| [`ORM.md`](projects/mimir/orm/ORM.md)                         | records in a relational store   |
| [`VALIDATION.md`](projects/valkyrja/validation/VALIDATION.md) | rules, and what failed          |
| [`API.md`](projects/valkyrja/api/API.md)                      | one envelope for every response |

**Bridges** — each connects two components, and an application adds it on purpose.

| Document                                             | Covers                                    |
| ---------------------------------------------------- | ----------------------------------------- |
| [`BIFROST.md`](projects/valkyrja/bifrost/BIFROST.md) | what a bridge is, its names, and each one |

## Conventions

| Document                                                      | Covers                                                       |
| ------------------------------------------------------------- | ------------------------------------------------------------ |
| [`LIFECYCLE.md`](convention/LIFECYCLE.md)                     | the pipeline stages, their order and their guarantees        |
| [`STRUCTURE.md`](convention/STRUCTURE.md)                     | the structure taxonomy                                       |
| [`CONTRACTS.md`](convention/CONTRACTS.md)                     | what a contract is, and how languages vary                   |
| [`CONTRACT_PROTO.md`](convention/CONTRACT_PROTO.md)           | where each contract lives, and the proto that defines it     |
| [`PROVIDERS.md`](convention/PROVIDERS.md)                     | the provider hierarchy and its contracts                     |
| [`THROWABLES.md`](convention/THROWABLES.md)                   | the exception hierarchy and its naming                       |
| [`HANDLERS.md`](convention/HANDLERS.md)                       | handler signatures and registration                          |
| [`CONTAINER_BINDINGS.md`](convention/CONTAINER_BINDINGS.md)   | binding keys and factories, per language                     |
| [`COMPONENT_CONFIG.md`](convention/COMPONENT_CONFIG.md)       | how a component's config is split                            |
| [`DATA_CACHE.md`](convention/DATA_CACHE.md)                   | the generated data classes                                   |
| [`projects/sindri`](projects/sindri/README.md)                | `sindri`, the build tool, and its output                     |
| [`METHOD_NAMING.md`](convention/METHOD_NAMING.md)             | what a method prefix promises                                |
| [`EXTENSIBILITY.md`](convention/EXTENSIBILITY.md)             | open classes, overridable steps, limits                      |
| [`ATTRIBUTES.md`](convention/ATTRIBUTES.md)                   | what an attribute declares, and its name                     |
| [`PACKAGE_NAMING.md`](convention/PACKAGE_NAMING.md)           | package, registry and namespace names                        |
| [`STATIC_METHODS.md`](convention/STATIC_METHODS.md)           | where a static method may live                               |
| [`COMMENTS.md`](convention/COMMENTS.md)                       | what a comment may state                                     |
| [`DOCUMENTATION_STYLE.md`](convention/DOCUMENTATION_STYLE.md) | the writing rules for prose                                  |
| [`TESTING_METHODOLOGY.md`](convention/TESTING_METHODOLOGY.md) | testing, and 100% coverage                                   |
| [`TEST_VECTORS.md`](convention/TEST_VECTORS.md)               | the test data every port consumes                            |
| [`projects/forseti`](projects/forseti/README.md)              | the package that runs the vectors                            |
| [`PORT_PARITY.md`](convention/PORT_PARITY.md)                 | the baseline every port reaches, and what parity means       |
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
[Adding a component]: convention/ADDING_A_MODULE.md
[Adding a language]: convention/ADDING_NEW_LANGUAGE.md
[Attributes]: convention/ATTRIBUTES.md
[Branch promotion]: convention/BRANCH_PROMOTION.md
[CI tools]: convention/CI_TOOLS.md
[Comments]: convention/COMMENTS.md
[Commits]: convention/COMMIT_CONVENTION.md
[Component config]: convention/COMPONENT_CONFIG.md
[Container bindings]: convention/CONTAINER_BINDINGS.md
[Contracts]: convention/CONTRACTS.md
[Contracts first]: convention/PULL_REQUESTS.md#contracts-land-first
[Copyright header]: https://github.com/valkyrjaio/.github/blob/26.x/COPYRIGHT_HEADER.md
[Data cache]: convention/DATA_CACHE.md
[Descriptions]: convention/PR_DESCRIPTION.md
[Documentation style]: convention/DOCUMENTATION_STYLE.md
[Entry points]: projects/valkyrja/application/APPLICATION.md#entry-points
[Extensibility]: convention/EXTENSIBILITY.md
[Handlers]: convention/HANDLERS.md
[Lifecycle]: convention/LIFECYCLE.md
[Method naming]: convention/METHOD_NAMING.md
[Package naming]: convention/PACKAGE_NAMING.md
[Port parity]: convention/PORT_PARITY.md
[Ports]: convention/PORTS.md
[Principles]: convention/PRINCIPLES.md
[Providers]: convention/PROVIDERS.md
[Pull requests]: convention/PULL_REQUESTS.md
[Repository naming]: https://github.com/valkyrjaio/.github/blob/26.x/REPOSITORY_NAMING.md
[Repository shape]: convention/ADDING_NEW_LANGUAGE.md#3-phase-2--the-template-repo-project-template-lang
[Reviews]: convention/REVIEWS.md
[Shell scripts]: convention/SHELL_SCRIPTS.md
[Sindri]: projects/sindri/README.md
[Static methods]: convention/STATIC_METHODS.md
[Structure]: convention/STRUCTURE.md
[Test vectors]: convention/TEST_VECTORS.md
[Testing]: convention/TESTING_METHODOLOGY.md
[Throwables]: convention/THROWABLES.md
[Upgrade guides]: convention/UPGRADE_GUIDES.md
[Vector harness]: projects/forseti/README.md
[Version support]: convention/VERSION_SUPPORT.md
[Versioning]: convention/VERSIONING.md
[Workflow rules]: https://github.com/valkyrjaio/.github/blob/26.x/AGENTS.md
