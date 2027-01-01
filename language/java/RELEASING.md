# Releases of the Java port

[`VERSIONING.md`](../../convention/VERSIONING.md) states the version scheme and how a release starts.
[`PACKAGE_NAMING.md`](../../convention/PACKAGE_NAMING.md) states the name of each package. This document
says what a Java package adds to them.

---

## The sources jar

**The framework must publish a `-sources.jar`**, because `sindri` reads the source of each framework provider,
and the compiled jar holds no source.

## The Gradle plugin id

A Gradle plugin has a name of its own, its plugin id. A build script states the
plugin id, not the package name, so the two names are separate.

**The plugin id is the group id, then the package name.**

```
io.valkyrja:ci-spotless    →  io.valkyrja.ci-spotless
io.valkyrja:ci-archunit    →  io.valkyrja.ci-archunit
```

The rule keeps the `ci-` prefix, for the same reason that
[the package name keeps it](../../convention/PACKAGE_NAMING.md#the-core-rule). A build
script lists the plugins that it applies, and a reader of that list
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
is permanent. Read
["A published package name cannot be corrected"](../../convention/PACKAGE_NAMING.md#a-published-package-name-cannot-be-corrected)
before the first release.

### Where each registry holds what

The Gradle Plugin Portal holds the marker and the jar. The Portal is Gradle's
default plugin repository, so a consuming build resolves the plugin with no
`pluginManagement` block of its own.

Maven Central holds the jar alone. A `buildscript { classpath(...) }` consumer
and a dependency scanner resolve the jar, and neither one reads the marker.

### Where the build states the names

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
