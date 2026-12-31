# Upgrade Guides

An upgrade guide tells the owner of an application what to change when the
application moves to the next major version. Every language port gets a guide for
every major version after its first.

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

`UPGRADE.md` lives in the framework repository of the port. It also covers
`sindri` and the entry adapters, because one application upgrades all of them
together. Each major version is a section of the file, with the newest first.

## When an entry lands

**The pull request that makes the break adds the entry.** An entry written later
is written from memory, and it misses the breaks that nobody remembers.

1. The architecture change that breaks a contract adds an entry to
   `upgrade/<version>.md`.
2. The port change that implements the break adds an entry to the `UPGRADE.md` of
   that port.

A pull request that makes a break on `master` is not complete without its entry.

A guide starts from the latest release of the previous version. A break that
ships in a version branch is in the notes of that release, and the guide does not
repeat it. The first step of every guide is therefore the upgrade to that latest
release.

## What an entry holds

Group the entries by component. Each entry holds these parts, in this order:

1. **What breaks.** Name the class, the method, or the setting.
2. **Why**, in the shared guide only.
3. **Who it affects.** An owner who does not use the feature skips the entry.
4. **What to do.** Give the steps in order.
5. **An example**, in a port guide only. Show the code before and after.

This example is an entry in the guide of the PHP port:

````markdown
## Auth

### `AuthenticationAttemptContract` declares `getCode()`

This change affects an application that has its own implementation of
`AuthenticationAttemptContract`.

Add `getCode()`, and return an empty string when the attempt has no one-time code.

```php
// Before
class LoginAttempt implements AuthenticationAttemptContract
{
    public function getRetrieval(): RetrievalContract { /* ... */ }

    public function getPassword(): string { /* ... */ }
}

// After
class LoginAttempt implements AuthenticationAttemptContract
{
    public function getRetrieval(): RetrievalContract { /* ... */ }

    public function getPassword(): string { /* ... */ }

    public function getCode(): string
    {
        return '';
    }
}
```
````

An entry does not describe a new feature. The release notes do that. An entry for
a renamed class or a moved namespace gives the old name and the new name in a
table, because an owner applies a rename with a search.

## Before the release

Upgrade the starter app of the port with only its guide. A step that the guide
does not name is a missing entry.
