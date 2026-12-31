# Package and Namespace Naming

A repository name and a package name are two different names. This document
defines the package name, the registry namespace, and the source namespace for
every language.

`REPOSITORY_NAMING.md` in the `.github` repository defines the repository name.
Read that document first. This one starts where it stops.

---

## The core rule

**Drop the `-{lang}` suffix. Keep everything else.**

A repository name carries a language suffix, because the organization holds
every language in one list. `REPOSITORY_NAMING.md` explains why.

A registry does not. Maven Central holds one Java, Packagist holds one PHP, and
npm holds one TypeScript, so the language is already the registry. The suffix
therefore comes off, and nothing else does:

```
ci-spotless-java    →  io.valkyrja:ci-spotless
sindri-java         →  io.valkyrja:sindri
valkyrja-java       →  io.valkyrja:valkyrja
ci-phpcsfixer-php   →  valkyrja/ci-phpcsfixer
```

The `ci-` prefix stays. It names what the package is — a CI tool
configuration — rather than how the organization files the repository. A
developer reading a dependency list learns something from it.

The seven PHP CI packages read `valkyrja/phpcsfixer`, `valkyrja/phpstan`, and so
on until August of 2026. Those names predate this convention. Each one now
publishes with the prefix, and Packagist marks the old name as abandoned and
names the new one as its replacement.

---

## Registry namespace and package name

Each language publishes to one registry, and each registry has one namespace
for the organization.

| Language   | Registry      | Namespace       | Example package                        |
| ---------- | ------------- | --------------- | -------------------------------------- |
| PHP        | Packagist     | `valkyrja/`     | `valkyrja/valkyrja`                    |
| Java       | Maven Central | `io.valkyrja:`  | `io.valkyrja:valkyrja`                 |
| TypeScript | npm           | `@valkyrjaio/`  | `@valkyrjaio/valkyrja`                 |
| Python     | PyPI          | none — flat     | `valkyrja`                             |
| Go         | none          | the module path | `github.com/valkyrjaio/valkyrja-go/vN` |

Warning: the PHP namespace is `valkyrja` and the npm scope is `@valkyrjaio`.
The two differ because npm scopes take the organization handle. Do not
"correct" either one.

### PyPI has no namespace

PyPI holds one flat list of names, so a package cannot sit under the
organization. The organization name goes into the package name instead:

| Repository        | PyPI package       |
| ----------------- | ------------------ |
| `valkyrja-python` | `valkyrja`         |
| `sindri-python`   | `valkyrja-sindri`  |
| `ci-ruff-python`  | `valkyrja-ci-ruff` |

Warning: `sindri` on PyPI is taken. "Sindri Python SDK" by Sindri Labs owns it,
and PyPI does not release a held name. Sindri therefore publishes as
`valkyrja-sindri` on PyPI alone.

This cuts against `COPYRIGHT_HEADER.md`, which classes Sindri as a standalone
project and gives it no Valkyrja prefix. That intent holds for the copyright
identifier and for every other registry. PyPI's flat namespace does not respect
it, and the name was already gone.

### The names in use

| Repository                 | Package                                  |
| -------------------------- | ---------------------------------------- |
| `valkyrja-php`             | `valkyrja/valkyrja`                      |
| `valkyrja-java`            | `io.valkyrja:valkyrja`                   |
| `valkyrja-ts`              | `@valkyrjaio/valkyrja`                   |
| `valkyrja-go`              | `github.com/valkyrjaio/valkyrja-go/vN`   |
| `sindri-php`               | `valkyrja/sindri`                        |
| `sindri-java`              | `io.valkyrja:sindri`                     |
| `sindri-ts`                | `@valkyrjaio/sindri`                     |
| `sindri-go`                | `github.com/valkyrjaio/sindri-go/vN`     |
| `sindri-python`            | `valkyrja-sindri`                        |
| `valkyrja-starter-app-php` | `valkyrja/application`                   |
| `valkyrja-starter-app-ts`  | `@valkyrjaio/application`                |
| `ci-forseti-php`           | `valkyrja/ci-forseti`                    |
| `ci-forseti-java`          | `io.valkyrja:ci-forseti`                 |
| `ci-forseti-ts`            | `@valkyrjaio/ci-forseti`                 |
| `ci-forseti-go`            | `github.com/valkyrjaio/ci-forseti-go/vN` |
| `ci-forseti-python`        | `valkyrja-ci-forseti`                    |
| `ci-phparkitect-php`       | `valkyrja/ci-phparkitect`                |
| `ci-phpcodesniffer-php`    | `valkyrja/ci-phpcodesniffer`             |
| `ci-phpcsfixer-php`        | `valkyrja/ci-phpcsfixer`                 |
| `ci-phpstan-php`           | `valkyrja/ci-phpstan`                    |
| `ci-phpunit-php`           | `valkyrja/ci-phpunit`                    |
| `ci-psalm-php`             | `valkyrja/ci-psalm`                      |
| `ci-rector-php`            | `valkyrja/ci-rector`                     |
| `ci-spotless-java`         | `io.valkyrja:ci-spotless`                |
| `ci-ruff-python`           | `valkyrja-ci-ruff`                       |

A starter application publishes as `application`, not `valkyrja-starter-app`.
The repository name records that the application is a starting point, and the
package is simply the application. This is a name, not a suffix the rule
removes.

---

## Go is the outlier

Go has no package registry. `go get` fetches the module from its source, so the
module path **is** the GitHub repository URL, and it therefore states the
repository name in full — language suffix included:

```go
module github.com/valkyrjaio/valkyrja-go/vN
```

This is not a deviation to correct. The path has to resolve, and the rule above
does not apply to a name the toolchain uses as an address.

`vN` is the major version of the release. Go puts a major of 2 or more in the
module path, and Valkyrja releases a new major each year, so `N` is the current
year major. The path ends `/v26` through 2026, and `/v27` through 2027. Every
document writes `vN`, because a document that writes the digits states a
condition that each January makes false.
[`VERSIONING.md`](VERSIONING.md) holds the scheme, and the version branch
workflow rewrites the digits in `go.mod` and in every Go import.

---

## Source namespace

The source namespace is a third name, and it does not always match the package
name.

| Language   | Framework root         | Build tool root      |
| ---------- | ---------------------- | -------------------- |
| PHP        | `Valkyrja\`            | `Sindri\`            |
| Java       | `io.valkyrja`          | `io.sindri`          |
| Kotlin     | `io.valkyrja`          | `io.sindri`          |
| Go         | `valkyrja`             | `sindri`             |
| Python     | `valkyrja`             | `sindri`             |
| TypeScript | `@valkyrjaio/valkyrja` | `@valkyrjaio/sindri` |

Warning: the Go root is a convention, and every other root is a directory. A Go
component package sits directly under the module path
(`github.com/valkyrjaio/valkyrja-go/vN/container/manager`), so no Go directory
carries the name `valkyrja`. The root names the framework in a binding key, and
[`CONTAINER_BINDINGS.md`](CONTAINER_BINDINGS.md) states how a Go key uses it.

A Java package that is not the framework takes a segment under the framework
root that names what it is:

```java
package io.valkyrja.spotless;
```

The source namespace drops the `ci-` prefix, because a Java package segment
names the tool rather than the repository category. `io.valkyrja.spotless`
therefore publishes as `io.valkyrja:ci-spotless`: the namespace and the package
name are related but not identical.

The test vector harness holds code that a test imports, so it has a root in every
language: `Valkyrja\Forseti\` in PHP, `io.valkyrja.forseti` in Java, `forseti` in Go,
`valkyrja_forseti` in Python, and `@valkyrjaio/ci-forseti` in TypeScript. Kotlin shares the
Java root.

Warning: `sindri-java` publishes as `io.valkyrja:sindri` and its source root is
`io.sindri`. The group id names the organization that publishes the package, and
the source root names the project. The two answer different questions, so they
do not have to match.

---

## Gradle plugin id

A Gradle plugin has a fourth name: its plugin id. A build script states the
plugin id, not the package name, so the two names are separate.

**The plugin id is the group id, then the package name.**

```
io.valkyrja:ci-spotless    →  io.valkyrja.ci-spotless
io.valkyrja:ci-archunit    →  io.valkyrja.ci-archunit
```

The rule keeps the `ci-` prefix, for the same reason that the package name keeps
it. A build script lists the plugins that it applies, and a reader of that list
learns that the plugin holds a CI tool configuration.

```kotlin
// Right — the plugin id states the group id and the package name.
plugins {
    id("io.valkyrja.ci-spotless") version "26.2.0"
}
```

The source namespace does not appear in the plugin id. `ci-spotless` publishes
the plugin id `io.valkyrja.ci-spotless`, and its source namespace stays
`io.valkyrja.spotless`. The source namespace drops the `ci-` prefix, because a
Java package segment names the tool. A plugin id is a coordinate, so it does
not.

```kotlin
// Wrong — this is the source namespace, not the plugin id.
plugins {
    id("io.valkyrja.spotless") version "26.2.0"
}
```

### A plugin id is also a group id

Gradle publishes a **plugin marker** beside the jar. The marker is a small POM
that a `plugins { id(...) }` block resolves, and its coordinate comes from the
plugin id:

```
io.valkyrja.ci-spotless:io.valkyrja.ci-spotless.gradle.plugin
```

Warning: a plugin id is therefore permanent in the same way that a package name
is permanent. Read the section below before the first release.

### Where each registry holds what

The Gradle Plugin Portal holds the marker and the jar. The Portal is Gradle's
default plugin repository, so a consuming build resolves the plugin with no
`pluginManagement` block of its own.

Maven Central holds the jar alone. A `buildscript { classpath(...) }` consumer
and a dependency scanner resolve the jar, and neither one reads the marker.

---

## What not to do

- **Do not put the language in the package name.** `io.valkyrja:ci-spotless-java`
  states the language twice, because Maven Central holds only Java. Go is the
  outlier, and only because its module path is an address.

- **Do not remove the `ci-` prefix.** Only the language suffix comes off. The
  prefix states what the package is, and a dependency list is where that reading
  matters most.

- **Do not name the package after the repository out of habit.** `ci-spotless-java`
  was published once as `io.valkyrja:ci-spotless-java`, which kept the language
  suffix, and it had to be republished as `io.valkyrja:ci-spotless`.

- **Do not name a plugin after its source namespace.** `io.valkyrja.spotless` is
  the Java package, not the plugin id. The plugin id keeps the `ci-` prefix.

- **Do not assume a rename is available.** Read the next section first.

---

## A published package name cannot be corrected

Maven Central, Packagist, npm, and the Gradle Plugin Portal do not let a package
change its name, and they do not let a published version be removed. A wrong
name is permanent. The only remedy is to publish under the right name and leave
the wrong one where it sits. A plugin id follows the same rule, because the
marker it publishes is itself a coordinate.

`io.valkyrja:ci-spotless-java:26.0.0` is such a package. It stays on Maven
Central, it receives no further release, and every consumer moved to
`io.valkyrja:ci-spotless`.

**Check the name before the first release**, and check it against the table
above rather than against the repository name.

---

## Where each name is stated

| Language   | File               | Field                                                                             |
| ---------- | ------------------ | --------------------------------------------------------------------------------- |
| PHP        | `composer.json`    | `name`                                                                            |
| Java       | `build.gradle.kts` | `mavenPublishing { coordinates }` and `rootProject.name` in `settings.gradle.kts` |
| TypeScript | `package.json`     | `name`                                                                            |
| Go         | `go.mod`           | `module` — the full repository URL                                                |
| Python     | `pyproject.toml`   | `project.name`                                                                    |

Warning: Java states the name twice. `coordinates(...)` sets what Maven Central
receives, and `rootProject.name` sets what the built jar is called. A change to
one without the other publishes `ci-spotless` as a jar named `spotless`.

```kotlin
// settings.gradle.kts
rootProject.name = "ci-spotless"
```

```kotlin
// build.gradle.kts
mavenPublishing {
    coordinates(group.toString(), "ci-spotless", version.toString())
}
```

A Gradle plugin states its plugin id a third time, in the `gradlePlugin` block:

```kotlin
// build.gradle.kts
gradlePlugin {
    plugins {
        create("ciSpotless") {
            id = "io.valkyrja.ci-spotless"
            implementationClass = "io.valkyrja.spotless.ValkyrjaSpotlessPlugin"
        }
    }
}
```

---

## Related

- `REPOSITORY_NAMING.md` in the `.github` repository — the repository name
- `COPYRIGHT_HEADER.md` in the `.github` repository — the package identifier
  that the license header states, which is a fourth name and is prose
  (`Valkyrja Spotless`) rather than a coordinate
- [`VERSIONING.md`](VERSIONING.md) — the version that follows the name
