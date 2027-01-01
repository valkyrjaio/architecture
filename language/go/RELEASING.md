# Releases of the Go port

[`VERSIONING.md`](../../convention/VERSIONING.md) states the version scheme and how a release starts.
[`PACKAGE_NAMING.md`](../../convention/PACKAGE_NAMING.md) states the name of each package. This document
says what the module system of Go changes.

---

## The module path holds the major version

Go requires `/vN` in the module path of each major version from 2. So a new major version rewrites the
suffix in `go.mod` and in each internal import, and no field of a manifest holds the version. The workflow that
creates the version branch rewrites both.

```go
// go.mod
module github.com/valkyrjaio/valkyrja-go/vN
```

Warning: a tag `vN.0.0` is not valid on a module path without the suffix `/vN`.

## No workflow publishes the module

The module proxy of Go serves a release from its git tag. So the port has no registry credential, and its
`release-new-version.yml` has no `publish` job.
