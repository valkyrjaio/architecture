# Gleipnir

Gleipnir holds every contract of every project, with the enums and the throwables that they name. It holds no implementation, so
another author can implement the contracts alone.

Each component has one directory here, with its proto, `contracts.json`, which defines the shape of each contract.
[`CONTRACT_PROTO.md`](../../convention/CONTRACT_PROTO.md) says how to read and write a proto. The repository's
[`README.md`](../../README.md#components) lists the components in reading order.

A component without a directory here has its contracts defined by its document in the implementing project.
