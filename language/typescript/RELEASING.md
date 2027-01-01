# Releases of the TypeScript port

[`VERSIONING.md`](../../convention/VERSIONING.md) states the version scheme and how a release starts.
[`PACKAGE_NAMING.md`](../../convention/PACKAGE_NAMING.md) states the name of each package. This document
says how a package reaches npm.

---

## A package publishes by hand until its trusted publisher is configured

Warning: the `publish` job fails on **every** release of a package whose trusted publisher npmjs does not
hold. The failure is no defect in the repository or in the workflow, and it does not stop after the first
release.

`_ts-release-npm-publish.yml` publishes with npm trusted publishing, which authenticates through OIDC. npm
attaches a trusted publisher **to a package**, and it rejects a publish from any other identity. npm answers
with `404` and not with `403`, because a `403` would tell a stranger that the name exists:

```
npm error code E404
npm error 404 Not Found - PUT https://registry.npmjs.org/@valkyrjaio%2f<package>
npm error 404  … could not be found or you do not have permission to access it
```

**Run the release workflow anyway.** The `release` job does the work that the repository keeps: it computes
the version, rewrites `package.json` and the `*Info.ts` constants, writes `CHANGELOG.md`, and cuts the tag and
the GitHub release. Only the `publish` job fails, and it runs after all of that.

**Configure the trusted publisher on npmjs to stop the failure**, and name the repository there. Each release
then publishes from CI, with provenance, and no person authenticates. Until then, publish each release by
hand.

## Publish a tag by hand

1. Check the tag out on its own, so that the publish carries the released commit and not a branch that moved.
2. Install the dependencies **first**, in the root and in `.github/ci/typescript`. The step that needs them
   differs by package:
   - **A `ci-*` package** compiles with `tsc` in `prepublishOnly`. `tsconfig.json` resolves `@types/node`
     through `typeRoots`, which points into `.github/ci/typescript/node_modules`. Without that install, `tsc`
     stops with error `TS2688`, because the type definition file for `node` is missing.
   - **`sindri`** bundles with esbuild in `prepublishOnly`, and esbuild is a root dependency.
   - **The framework** ships its source, so it has no `prepublishOnly`.
3. Publish. npm asks for a one-time password and opens a browser.

```bash
git worktree add .worktrees/publish --detach v26.1.0
cd .worktrees/publish
npm ci
(cd .github/ci/typescript && npm ci)
npm publish --access public --provenance=false
```

A version that a person publishes carries **no provenance**, because `--provenance` needs the OIDC token that
only CI holds. The command turns provenance off, because `publishConfig` in `package.json` can turn it on.

## What a failed job does not tell you

- **A second run of the failed job does not show whether npm authorizes the identity.** npm rejects a duplicate
  version before it checks the authorization. So a run for a version that exists returns
  `You cannot publish over the previously published versions: <version>`, whatever the state of the
  authorization is. Read that error as "this version exists", and never as "npm authorizes the identity now".
- **The provenance does not show it either.** npm signs the provenance statement and writes it to the
  transparency log **before** the registry rejects the publish. So a failed run still reports a signed
  statement.
