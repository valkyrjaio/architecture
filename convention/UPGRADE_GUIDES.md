# Upgrade Guides

An upgrade guide tells the owner of an application what to change when the
application moves to the next major version. Every language port gets a guide for
every major version.

[`VERSIONING.md`](VERSIONING.md) says when a breaking change ships.
[`VERSION_SUPPORT.md`](VERSION_SUPPORT.md) says how long the previous version
receives patches.

## Two documents for each major version

| Document                                | Holds                                                    |
| --------------------------------------- | -------------------------------------------------------- |
| `upgrade/<version>.md`, this repository | each break that every port shares, and the reason for it |
| `UPGRADE.md`, in each language port     | the same breaks with the names and the code of that port |

The guide in this repository is the source. A port guide spells each entry in its
own language, and it adds the breaks that only that port has.

## When an entry lands

**The pull request that makes the break adds the entry.** An entry written later
is written from memory, and it misses the breaks that nobody remembers.

1. The architecture change that breaks a contract adds an entry to
   `upgrade/<version>.md`.
2. The port change that implements the break adds an entry to the `UPGRADE.md` of
   that port.

A pull request that carries `!` in its title and targets `master` is not complete
without its entry.

## What an entry holds

Group the entries by component. Each entry holds four parts, in this order:

1. **What breaks.** Name the class, the method, or the setting.
2. **Who it affects.** An owner who does not use the feature skips the entry.
3. **What to do.** Give the steps in order.
4. **An example**, in a port guide only. Show the code before and after.

This example is an entry in the guide of the PHP port:

````markdown
### `Example::send()` takes the request as its first argument

This change affects an application that calls `send()` or overrides it.

Add the request as the first argument.

```php
// Before
$example->send($response);

// After
$example->send($request, $response);
```
````

An entry does not describe a new feature. The release notes do that. An entry for
a renamed class or a moved namespace gives the old name and the new name in a
table, because an owner applies a rename with a search.

## Before the release

Upgrade the starter app of the port with only its guide. A step that the guide
does not name is a missing entry.
