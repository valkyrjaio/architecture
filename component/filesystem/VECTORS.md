# Filesystem test vectors

This file defines the test machinery that the Filesystem vectors use and that
[`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md) does not define.

---

## Adapters

A `manager.<adapter>.<method>` file tests one adapter. The test constructs a new
adapter for each case.

| Adapter                | Key in the file      | Required in every port |
| ---------------------- | -------------------- | ---------------------- |
| `in-memory-filesystem` | none                 | yes                    |
| `null-filesystem`      | none                 | yes                    |
| `local-filesystem`     | `"adapter": "local"` | no                     |
| `s3-filesystem`        | `"adapter": "s3"`    | no                     |
| the S3 config          | `"adapter": "s3"`    | no                     |

A file with the `adapter` key applies only to a port that lists that adapter in
`parity.json` under `adapters.filesystem`.

---

## The root of a case

Every path in a case is relative to the root of the adapter. A path uses `/` as
the separator, and it has no leading `/`.

- **The local adapter** gets a new, empty temporary directory as its root. The
  test deletes the directory after the case.
- **The in-memory adapter** starts with no files.
- **The S3 adapter** gets a new, empty bucket double as its bucket, and no prefix.
- **The null adapter** has no root.

---

## Seed

`input.seed` lists the files that exist before the first step. Each entry names
a path and a fixture:

```json
{ "seed": [{ "path": "dir/sub/b.txt", "fixture": "seed/other.txt" }] }
```

- **The local test** copies each fixture to its path under the root. The test
  creates the directories that the path needs.
- **The in-memory test** constructs the adapter with one in-memory file for each
  entry. The file holds the path and the fixture content, and no metadata.

- **The S3 test** puts one object in the bucket double for each entry. The key is
  the path.

An entry can also name `modified`, the time when the file last changed, in seconds
since the Unix epoch. The local test sets that time on the file, the in-memory test
passes it to the in-memory file, with the metadata that a file has when it gets none, and
the double stores it with the object:

```json
{ "seed": [{ "path": "a.txt", "fixture": "seed/hello.txt", "modified": 1000000000 }] }
```

A case with no `seed` starts with no files.

---

## The bucket double

The test gives the S3 adapter a client whose calls reach a map in memory, and no
service. The map holds the content, the visibility and the time of each key. A write and
a copy set the time of the request. An object
is private unless the request that writes it sets a visibility. A copy is a new object,
so it does not keep the visibility of its source.

The double answers each request as S3 does:

- A listing takes a prefix and a delimiter, and it gives its keys in byte order, in pages.
  `input.pageSize` is the number of keys in a page. An absent `pageSize` is 1000.
- A key that ends in `/` is an object like any other. The double holds no directory
  of its own, so `createDir` of `dir/sub` stores two empty objects, with the keys `dir/` and `dir/sub/`.
- A copy, a read or a visibility change of a missing key fails. A removal of a missing
  key succeeds.

`input.copyFails` names one key. The double then fails each request that copies that
key:

```json
{
  "seed": [{ "path": "dir/a.txt", "fixture": "seed/hello.txt" }],
  "copyFails": "dir/a.txt",
  "steps": [{ "call": "rename", "args": ["dir", "moved"] }]
}
```

---

## The in-memory constructor

`manager.in-memory-filesystem.construct` names the constructor argument
`files`. Each entry is one in-memory file:

```json
{
  "files": [
    {
      "path": "invoices/4821.txt",
      "contents": { "fixture": "seed/hello.txt" },
      "metadata": { "mimetype": "text/plain", "size": 18204, "visibility": "PRIVATE" }
    }
  ],
  "steps": [{ "call": "size", "args": ["invoices/4821.txt"] }]
}
```

- `path` is the path of the file.
- `contents` is the content of the fixture.
- `metadata` is the in-memory metadata of the file. Its `visibility` is the case
  name. With no `metadata`, the test passes no metadata argument.

The test passes no time. A `timestamp` result is the whole number of seconds that the file
reports.

The steps then run on the constructed adapter.

---

## Stream arguments

An argument `{"stream": ...}` is a stream that the test opens before the step:

| Argument                            | Stream                                     |
| ----------------------------------- | ------------------------------------------ |
| `{"stream": "text"}`                | readable, holds the text, at position 0    |
| `{"stream": {"fixture": "<path>"}}` | readable, holds the fixture, at position 0 |

---

## Projections

Each step gives one result in `expect`:

- **A bool, a string and an integer** stay as they are.
- **A visibility** is the case name, `PUBLIC` or `PRIVATE`. A visibility
  argument is the case name too.
- **A `listContents` result** is a sorted list of paths. The list holds only the
  entries that are files, and it leaves out each directory entry. The entry type
  of the port decides whether an entry is a file or a directory. Each path is
  relative to the root, and it has no trailing `/`.
- **A `mimetype` result** is the media type only. The test removes each
  parameter (the text from the first `;`), removes the spaces around the
  result, and writes the result in lowercase.

### A timestamp after a write

In a case whose seed names no `modified`, a `timestamp` result after a write is a bool:

1. The test reads the clock before the first step of the case.
2. The test reads the clock after the `timestamp` step.
3. The test converts the timestamp and both clock reads to whole seconds since
   the Unix epoch.
4. The result is `true` when the timestamp is not earlier than the first read
   minus 1 second, and not later than the second read.

The 1 second of tolerance allows for a store that rounds the time of a change
down.

### A timestamp of a seeded file

In a case whose seed names `modified`, the test converts the timestamp to whole seconds
since the Unix epoch. The result is then one of three names:

| Name    | The timestamp                              |
| ------- | ------------------------------------------ |
| `KEPT`  | equals the `modified` time of the seed     |
| `NEW`   | passes the clock test of the section above |
| `OTHER` | is any other time                          |

---

## Config inputs

A config constructor case names each argument by its property. An absent
argument takes the default of the config.

The README states some defaults as "nothing". A string property with the
default "nothing" is the empty string `""`. A map property with the default
"nothing" is the empty map `{}`.
