# Filesystem

The Filesystem component: what it does, how it is used, and the names and
behavior every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

Filesystem reads and writes files, wherever they live. It is a **service
component** on the shape in [`LOG.md`](../log/LOG.md): one contract, several adapters
behind it, and the application names the one it wants in config.

**The point of the component is that a local disk and a remote store are the same
contract.** Application code that writes a file never learns which it got, so
moving from one to the other is a config change.

---

## Hierarchy

| Subcomponent | Holds                                                      |
| ------------ | ---------------------------------------------------------- |
| `Manager`    | the component contract, and one class per adapter          |
| `Data`       | the component config, and one config per adapter           |
| `Enum`       | the visibility values                                      |
| `Provider`   | the service provider that binds the contract to an adapter |
| `Throwable`  | the component's throwable contract and its exceptions      |

---

## Canonical operations

### An operation gives the result of its shell command

**An operation gives the result that the matching shell command gives, in every
store and in every language.** A caller then knows the result before the caller
knows the store:

| Operation                 | Command    |
| ------------------------- | ---------- |
| `rename`                  | `mv`       |
| `copy`                    | `cp`       |
| `delete`                  | `rm`       |
| `deleteDir`               | `rm -r`    |
| `createDir`               | `mkdir -p` |
| `listContents`            | `ls`       |
| `listContents`, recursive | `ls -R`    |
| a visibility change       | `chmod`    |

The rule binds every adapter, and an adapter that only one port ships follows it
too. Where the filesystem library of a language or a vendor package gives another
result, the adapter corrects the result. The library never decides it.

Where this document states another rule, this document wins. Where the command
fails, an operation that reports whether it went reports that it did not go.

**A write, a `rename` and a `copy` create each missing directory of the new path.**
Here the commands fail. S3 has no directory that can be missing, so there the call
succeeds. Every other store gives the same result.

No rule under "Canonical operations" about the result of an operation covers the null
adapter, because it holds nothing.

### A path is relative to the root of the storage

**A path means the same with and without a `/` at its start.** `/dir/a.txt` and
`dir/a.txt` name one file, in every operation and on every adapter. A path in a result
has no `/` at its start.

**Every operation except `listContents` refuses an empty path.** An empty path names the
root itself, and so does `/`. For an empty path, an operation that reports whether it went
reports that it did not go, and nothing changes. An operation that gives a fact or a
content fails for an empty path, and `exists` answers no.

**A `listContents` of an empty path lists the root.** No other operation takes the root.

### Reading and writing

| Operation      | Does                                      |
| -------------- | ----------------------------------------- |
| `exists`       | reports whether a path holds a file       |
| `read`         | reads the whole file                      |
| `write`        | writes a file that must not already exist |
| `update`       | writes a file that must already exist     |
| `put`          | writes a file whether or not it exists    |
| `writeStream`  | the stream form of `write`                |
| `updateStream` | the stream form of `update`               |
| `putStream`    | the stream form of `put`                  |

**The three write operations differ in what they assert about the path.** `write`
requires that nothing is there, `update` requires that something is, and `put`
accepts either. A caller that means "create this" says `write`, so the overwrite
nobody intended reports that it did not go.

Warning: an adapter that implements all three as one unconditional write gives a
caller no way to express the difference, and the overwrite it is meant to catch
passes silently.

**Every write has a stream form.** A whole-file write holds the file in memory,
so anything that might be large uses the stream form. That is why they are
separate operations rather than one that guesses.

### Moving and removing

| Operation   | Does                                        |
| ----------- | ------------------------------------------- |
| `rename`    | moves a file or a directory to another path |
| `copy`      | duplicates a file to another path           |
| `delete`    | removes one file                            |
| `createDir` | creates a directory                         |
| `deleteDir` | removes a directory and its contents        |

**A `rename` also takes a directory, in every store.** A `rename` of a directory
moves everything under it. A store that keeps a directory only as the start of its
files' paths, such as S3, moves each of those files. It copies every file before it
removes the first original, so a failure loses no file. Each file keeps its
visibility. Each directory keeps its visibility too, except in a store that holds no
visibility for a directory.

**In a store such as S3, a directory exists when at least one path starts with the name of
the directory and a separator.** So an operation on `dir` never takes a file in `dirt`.

**`createDir` makes a directory that exists while it holds no file, in every store.**
It does the same for each directory of the path, also for one that exists already. The
in-memory adapter keeps each such directory beside its files. A store like S3 writes one
empty object for each, whose path is the directory and a separator. That object only
marks the directory. It is no file, and its visibility is not a visibility of the
directory.

**A directory that no `createDir` made stays after its last file goes, except in a store
such as S3.** The command keeps it, and so do the local and the in-memory adapters. In a
store such as S3 the directory is only the start of its files' paths, so it goes with
the last file. To keep it there, each `delete` and each `rename` would need extra
requests.

**What a new path holds decides whether a `rename` or a `copy` goes:**

| The new path holds | A file             | A directory                              |
| ------------------ | ------------------ | ---------------------------------------- |
| nothing            | goes               | a `rename` goes, and a `copy` never does |
| a file             | replaces that file | does not go                              |
| a directory        | does not go        | does not go                              |
| the item itself    | does not go        | does not go                              |

The command puts an item inside a directory that is at the new path. An operation here
does not, because the final path would then depend on what the store holds.

A directory never moves to a path under itself, and nothing moves to a path under a file.

**An operation that removes says so when nothing went.** A `delete` of a missing path or
of a directory reports that it did not go, and so does a `deleteDir` of a missing path or
of the root. A `deleteDir` of a file reports that it did not go, and the file stays. The
command removes the file, but the name of the operation says directory. A store whose own
removal succeeds for a missing path, such as S3, needs a check before the removal.

**A file and a directory never share a path, and no path runs through a file.** A write,
a `rename`, a `copy` or a `createDir` that breaks this rule reports that it did not go,
and it changes nothing. So where `a.txt` is a file, `a.txt/b.txt` is no path. S3 allows
both, so its adapter checks the path first.

**A `createDir` of a directory that exists, other than the root, goes.** The `createDir`
changes no file and no visibility. The directory then stays while the directory holds no
file, as a new directory does. A `createDir` of the root does not go.

**A `copy` gives the new file the time of the copy, and a `rename` keeps the time.** A
store that moves a file as a copy, such as S3, cannot keep the time, so a `rename` there
gives the time of the move.

### Asking about a file

| Operation      | Reports                                     |
| -------------- | ------------------------------------------- |
| `metadata`     | everything the adapter knows about the path |
| `mimetype`     | the content type                            |
| `size`         | the size in bytes                           |
| `timestamp`    | when it last changed                        |
| `visibility`   | whether it is readable by anyone            |
| `listContents` | what a directory holds                      |

The single-fact operations exist beside `metadata` because an adapter over a
network answers one question with one cheap request and the whole set with an
expensive one.

**A `read`, a `metadata` call or a single-fact operation fails for a path that
holds no file.** An empty string and a zero are real answers for a file that
exists, so neither one can also mean that the file is missing. An `update`, an
`updateStream` or a `copy` of such a path reports that it did not go. A `rename` or
a visibility change reports that it did not go for a path that holds no file and no
directory.

Neither rule covers the null adapter, because it holds no file at all. Neither
rule covers `listContents`, because it takes a directory.

**A `visibility` also takes a directory other than the root, and gives the visibility of
the directory itself.** Such a directory is the one exception to the rule that a
single-fact operation fails for a path that holds no file. A `visibility` of a directory
fails in a store that holds no visibility for a directory, such as S3.

**A `listContents` of a missing directory gives an empty list.** The command fails, but a
list cannot say that the operation failed.

**A `listContents` of a file gives an empty list.** The command lists the file, but the
operation takes a directory.

**A `listContents` gives the names that start with a dot.** The command hides them, but a
caller cannot delete or count a file that it never sees.

### Visibility

| Operation              | Does                                         |
| ---------------------- | -------------------------------------------- |
| `setVisibility`        | sets visibility to a value the caller passes |
| `setVisibilityPublic`  | makes it readable by anyone                  |
| `setVisibilityPrivate` | makes it readable only by the application    |

**Visibility is an enum, not a string or a number.** A permission expressed as a
number is a local-disk idea that no remote store shares, so the component states
the intent and each adapter maps it.

The two named forms exist because those are the only two intents, and naming them
removes the chance of passing the wrong value.

**A directory that the component creates is private.** The rule covers a directory that
`createDir` makes, and each missing directory that an operation makes on the way to a new
path. The rule does not cover a store that holds no visibility for a directory, such as S3.

**A public file in a private directory is not open to another program on a local disk.** A
visibility change of a file never changes a directory of the path of the file. Where
another program must read the file, the caller makes each directory of that path public. No
operation changes the visibility of the root, so the root gets its permissions outside the
component.

**A visibility change of a directory changes the directory itself, and never the
files under it.** So a directory that becomes public never makes a private file
public. A visibility change of the root does not go, and neither does a visibility change
of a directory in a store that holds no visibility for a directory, such as S3.

---

## Structure

| Subcomponent | Holds                                                                |
| ------------ | -------------------------------------------------------------------- |
| `Manager/`   | the component contract, and one class per adapter                    |
| `Data/`      | the component config, one config per adapter, and the in-memory file |
| `Enum/`      | the visibility a file may carry                                      |
| `Provider/`  | the component aggregator, and the component's bindings               |
| `Throwable/` | the component's throwable contract and its exceptions                |

### An adapter is named for what it wraps, then for the role

| Adapter               | Wraps                                     |
| --------------------- | ----------------------------------------- |
| `<Integration><Role>` | one library or service the port speaks to |
| `Null<Role>`          | nothing; every call is discarded          |

The role comes last, so a reader scanning a directory sees what the classes are
before seeing what each one wraps. A name stacks where an integration has
variants of its own, with the narrower part first.

Every port ships the null adapter. Which integrations ship is the port's own
choice.

**An in-memory adapter is required here**, with the file and its metadata as
data objects beside the configs. A test writes and reads without touching a
disk, and nothing else gives a test that.

### `Enum/` carries visibility

A file is public or private, and the two are a closed set rather than a string.
A store that has no notion of visibility reports the one it always has.

### Order

| In                   | The order is                                        |
| -------------------- | --------------------------------------------------- |
| the adapters         | each integration, then the shared kinds, then null  |
| the config contracts | the component's own, then one per adapter           |
| the provider's map   | the configs, the component contract, the adapters   |
| the throwables       | the contract, the two bases, then the concrete ones |

---

## Using it

### Configure it

The component config names the **default filesystem**: the adapter the component
contract resolves to. Each adapter gets its own config contract, and an adapter
over a remote store usually has a further config per bucket or location
([`COMPONENT_CONFIG.md`](../../../convention/COMPONENT_CONFIG.md)).

### Say what you mean about existence

Pick `write`, `update` or `put` by what the caller knows. Reaching for `put`
everywhere turns an overwrite bug into silent data loss.

### Stream anything a visitor supplied

A file whose size the application did not choose is streamed. A whole-file read
of an uploaded file is how one request exhausts the memory of a process serving
many.

### Set visibility explicitly

An adapter's default for a file differs by service. State the intent on write, so the
same code gives the same answer on every adapter.

---

## Permitted variation

| Variation                       | Reason                                               |
| ------------------------------- | ---------------------------------------------------- |
| which integrations ship         | each ecosystem has its own storage clients           |
| how a stream is represented     | each language names its own stream type              |
| which metadata an adapter knows | a remote store answers some questions and not others |

The contract, the operations and their names do not vary.
