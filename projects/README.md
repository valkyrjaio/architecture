# Projects

One directory per project, lowercase, with a `README.md` that says what the project is. A component has one directory in its
project:

| Project                        | Is                                                                        |
| ------------------------------ | ------------------------------------------------------------------------- |
| [Gleipnir](gleipnir/README.md) | every contract, with the enums and the throwables that the contracts name |
| [Valkyrja](valkyrja/README.md) | the framework                                                             |
| [Sindri](sindri/README.md)     | the build tool                                                            |
| [Forseti](forseti/README.md)   | the test vectors and their harness                                        |
| [Heimdall](heimdall/README.md) | Auth                                                                      |
| [Mimir](mimir/README.md)       | Orm                                                                       |
| [Bragi](bragi/README.md)       | View, with the Orka template engine                                       |

**Gleipnir holds every contract, and every other project is an implementation.** So "contract" has two
meanings here. Gleipnir holds the contracts that code implements. The document of a component, `<NAME>.md`, is the contract that
a port builds from.

A component's directory holds its contract and the master copy of its README. A protocol component also holds one lowercase
directory per subcomponent. The test vectors live in [Forseti](https://github.com/valkyrjaio/forseti), as
[`TEST_VECTORS.md`](../convention/TEST_VECTORS.md) says.

| Entry            | Is                                                                                                              |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| `<NAME>.md`      | the contract: the hierarchy, the names and the behavior every port builds                                       |
| `contracts.json` | the proto: the shape of each contract, as [`CONTRACT_PROTO.md`](../convention/CONTRACT_PROTO.md) defines it     |
| `README.md`      | the master copy of that component's README, which every port carries                                            |
| `<sub>/`         | the proto of one subcomponent in `<sub>/contracts.json`, and the master copy of its README in `<sub>/README.md` |

## The contract

`<NAME>.md` states what a port must build. It carries no code example, because an
example has to pick one language and the spelling then travels further than the
rule.

A change to what a component **is** lands in the contract before it lands in any
port.

## The master README

`README.md` is the document a port ships as that component's README. A port
carries it so that every port's README for one component reads alike, and a
reader who knows one port recognizes another.

A port copies the file and makes these changes:

1. Tags each `text` fence with the language, and fills it with that port's
   example.
2. Adds a row for an adapter, an integration, or a config property this port
   ships and the others do not.
3. Names the port's own classes, methods and fields where the master names a role.
4. Repoints the contract link at the branch this port targets, and at the path of the
   document on that branch.
5. Repoints each link to the README of another component or subcomponent at the place
   where this port puts that README.
6. In a port that reads no markers, leaves out a section, an example or a sentence that
   is only about markers. Such a port writes each other example that declares with a
   marker as the same declaration in a provider's list. It also leaves
   `getControllerClasses` and `getListenerClasses` out of every example.
7. In a port with no `requestBodyLimit`, leaves out the section, the sentence and the
   table row that are about it. Such a port names the limit of its server in that place
   ([The limit of a request body](valkyrja/http/HTTP.md#the-limit-of-a-request-body)).

A port changes nothing else. The prose is the same in every port, so an edit to
it belongs in the master rather than in one port's copy. A port that needs the
prose changed changes it here, and every port takes the change.

**A `text` fence holds pseudo code, not a description of an example.** A fence
carries the statements, in their order, with the names, the messages and the
comments written out. A port translates the syntax, and makes only the changes that
the list above names. So every port's example is a translation of one example.

A fence that described the example instead — "resolving the contract and
recording a severity" — would let each port invent its own, which is the drift
the master exists to prevent. A fence that held one language's real code would
make that language the thing the other ports copy.

The pseudo code uses `//` for a comment, `=` for assignment, `name(argument)` for
a call, and `{ key: value }` for a map. A port spells each of those its own way.

**A fence uses the framework's own shapes, never an invented one.** A provider
declares `publishers`, returning a map of service id to a named method reference,
and a static publisher method per entry. A publisher registers with
`setSingleton`, and a caller resolves with the operation for the kind that was
registered. A fence that invented a shorter shape would teach every port the
wrong one.

## What goes in which file

| Statement                                | Belongs in                                                                 |
| ---------------------------------------- | -------------------------------------------------------------------------- |
| the subcomponents and what each holds    | `<NAME>.md`                                                                |
| the canonical operation names            | both                                                                       |
| why an operation exists                  | `<NAME>.md`                                                                |
| what a reader does to use the component  | `README.md`                                                                |
| the config properties and their defaults | `README.md`, or `<sub>/README.md` for a subcomponent's own config contract |
| what the provider binds                  | `README.md`                                                                |
| the detail of one protocol subcomponent  | `<sub>/README.md`                                                          |
| what a port may legitimately vary        | `<NAME>.md`                                                                |

A port's reader reads the README. A port's author reads the contract.

## The subcomponent READMEs

A protocol component (HTTP, CLI, gRPC and Queue) gets one master README for each
row of its contract's Hierarchy table, in `projects/<project>/<name>/<sub>/README.md`.
`<sub>` is the row's name in lowercase. A division inside a subcomponent, such
as the request inside `Message`, gets no README of its own.

A port puts each copy in that subcomponent's directory, spelled the way the port
spells the segment. PHP puts the Http `Message` README in
`src/Valkyrja/Http/Message/README.md`, and Java puts it in
`src/main/java/io/valkyrja/http/message/README.md`. The port copies it under the
same rules as the component's README.

A bridge ([`BIFROST.md`](valkyrja/bifrost/BIFROST.md)) gets one master README too, in
`projects/valkyrja/bifrost/<host>/<added>/README.md`. It covers the whole bridge.

The two levels hold different things:

| README           | Holds                                                                                                       |
| ---------------- | ----------------------------------------------------------------------------------------------------------- |
| the component's  | how the subcomponents work together: the flow from an entry point to its result, and one end-to-end example |
| a subcomponent's | the detail of that subcomponent: its operations, its options, and its examples                              |

The component's README ends each part of the flow with a link to the
subcomponent README that covers it. A statement lives in one README only. The
component's README does not repeat the detail, and a subcomponent's README does
not repeat the flow.

The component's README lists the component config and every binding that its
service provider publishes. A subcomponent with a config contract of its own
documents that contract in its own README, and the component's README links to
it.
