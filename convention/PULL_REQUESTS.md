# PULL_REQUESTS.md — how a change becomes a pull request

Every change lands on its own branch as a pull request. This document says which branch the pull request targets,
how the branch is named, and how a large change splits. These documents hold the rest:

- [`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md) — the format of a commit and of the title
- [`PR_DESCRIPTION.md`](PR_DESCRIPTION.md) — what the description holds
- [`CONTRIBUTING.md`](https://github.com/valkyrjaio/.github/blob/26.x/CONTRIBUTING.md) — how to run the checks and
  submit the change

---

## One change for each pull request

Keep each branch and each pull request small and atomic, with one focused change. For each change:

1. Create a branch from the target branch, with the name that [Branch names](#branch-names) gives.
2. Commit in the `[Root] type:` format, on one line. A commit needs no body, because the squash merge takes the body of
   its commit from the description of the pull request.
3. Push the branch, after you review your own diff ([`REVIEWS.md`](REVIEWS.md)).
4. Open the pull request. Its base is the same target branch, and its description follows the
   [template](https://github.com/valkyrjaio/.github/blob/26.x/.github/PULL_REQUEST_TEMPLATE.md).

---

## The target branch

New work goes to `master`, and the next year's `??.x` branch is cut from it. A
`??.x` branch takes only bug fixes to existing code. A correction to an existing
document counts as a bug fix.

Fix a bug on the lowest affected `??.x` branch that the port supports, and open one
pull request for it. The cherry-pick workflow copies the merged fix to every higher
supported branch and to `master`. A pick that conflicts or fails its CI opens a pull
request of its own, and a person finishes it. See [`BRANCH_PROMOTION.md`](BRANCH_PROMOTION.md).

Fix a bug on `master` when the port supports no affected `??.x` branch.
[`VERSION_SUPPORT.md`](VERSION_SUPPORT.md) says which version lines each
port supports. A repository that is not a port, such as this one, uses the version
lines that at least one port supports.

The `.github` repository and the shared `ci-*` repositories are the exceptions,
because the other repositories pin their stable releases, and a stable release is
cut only from a `??.x` branch. The latest `??.x` branch of `.github` takes every
change. A bug fix in a `ci-*` repository targets the lowest affected `??.x` branch
that a repository still pins.

The change type sets the prefix of the branch name in every repository. It also sets the target branch, except in the
`.github` and `ci-*` repositories, which take their target branch from the exception above:

| Change type     | Target (base) branch                                              | Branch prefix  |
| --------------- | ----------------------------------------------------------------- | -------------- |
| Bug fix         | Lowest affected `??.x` that the port supports, otherwise `master` | `fix/`         |
| Improvement     | `master`                                                          | `improvement/` |
| New feature     | `master`                                                          | `feature/`     |
| Deprecation     | `master`                                                          | `deprecation/` |
| Breaking change | `master` (unless a bug fix — open issue first)                    | `breaking/`    |
| Documentation   | The bug fix target for a correction, otherwise `master`           | `docs/`        |

## Branch names

A branch name is `prefix/descriptive-name`, in kebab-case. When an issue tracks the work, include it:
`prefix/ISSUE-{number}-descriptive-name`, such as `fix/ISSUE-123-header-normalization`. The table above gives the prefix.

---

## Contracts land first

A component lands as two pull requests or more, and the contracts land first:

1. A **contracts pull request** adds the contracts for a component, or for one
   sub-component, and nothing else.
2. An **implementation pull request** stacks on that contracts pull request, and
   it adds the classes that satisfy the contracts.

A port that carries a whole component in one pull request is too large to
review. A reviewer cannot read the full diff with care, so the review reports
style and misses the design. A contracts pull request is small, and it decides
the shape. A reviewer reads the contracts with no implementation in the diff,
and reviews the design on its own. The same reviewer then reads each
implementation against a contract that the project agreed already.

**Split further, per sub-component, when a component is large.** Each
sub-component then gets a contracts pull request and an implementation pull
request. A contracts pull request bases on the target branch, unless it needs a
contract that another contracts pull request adds. The stack for the Queue
component reads:

| Pull request                     | Branch                                       | Base                                         |
| -------------------------------- | -------------------------------------------- | -------------------------------------------- |
| Message contracts                | `feature/queue-message-contracts`            | `master`                                     |
| Message implementation           | `feature/queue-message`                      | `feature/queue-message-contracts`            |
| Middleware and routing contracts | `feature/queue-middleware-routing-contracts` | `feature/queue-message-contracts`            |
| Middleware implementation        | `feature/queue-middleware`                   | `feature/queue-middleware-routing-contracts` |
| Routing implementation           | `feature/queue-routing`                      | `feature/queue-middleware-routing-contracts` |

Warning: an implementation pull request bases on the contracts branch, not on
the target branch. GitHub moves the base to the target branch when the contracts
pull request merges.

```bash
# Right — the implementation pull request bases on the contracts branch.
gh pr create --base feature/queue-message-contracts \
  --title "[Queue] feat: Add the queue message implementation"
```

**What belongs in a contracts pull request.** The test is whether the file
declares the shape that a caller programs against, or whether the file does the
work:

- **A contract** — the contracts pull request. The contract is what the pull
  request is for.
- **An enum** — the contracts pull request. The cases are shared vocabulary, and
  an implementation depends on them.
- **A constant holder** — the contracts pull request. A binding key names a
  contract, so the key lands with the contract
  ([`CONTAINER_BINDINGS.md`](CONTAINER_BINDINGS.md)).
- **A throwable contract** — the contracts pull request. A caller catches the
  throwable contract, so the throwable contract is part of the shape.
- **A concrete exception** — the implementation pull request that throws it. The
  exception names a failure of one implementation.

**One contracts pull request carries two sets of mutually dependent contracts.**
Two sub-components can reference each other's contracts. The Queue middleware
contracts take a routing `RouteContract`, and HTTP has the same shape. Neither
set of contracts stands on its own, so one contracts pull request adds both. The
two implementations still land as two pull requests.

**A contracts pull request does not move coverage.** A contract declares no
executable line, so a contracts pull request adds no test. The 100% rule in
[`TESTING_METHODOLOGY.md`](TESTING_METHODOLOGY.md) does not block a contracts pull request, and coverage does not drop.

Warning: an enum case that holds a method is executable code. The same pull
request adds the test for that method.

**The rule governs a pull request that adds a contract.** A pull request that
adds no contract is one pull request, as before. A new adapter behind an
existing contract is one pull request, and a bug fix is one pull request.

---

## Cross-language changes

If a change affects more than one language port, make it in **every affected
language in the same batch** — never a deferred follow-up. A bug fixed in one
port that also exists in the others is fixed in those at the same time, code and
tests together. Open one pull request for each language repository.

A change of behavior also changes the rule and the test vectors.
[`TEST_VECTORS.md`](TEST_VECTORS.md#the-order-of-a-change-of-behavior) gives the order in
which those pull requests open and merge.

**Warning: never cross-link the sibling pull requests.** The cost of a cross-link is a
wrong merge. GitHub expands a pull request reference inline, next to the commits and the
threads of the pull request that holds it. A reader then reads a sibling's commit as a
commit on this pull request. The same reader reads a linked issue as closed while it is
open. This project merged a pull request early for that reason. Keep each pull request standalone.
Report the sibling list to the person who asked for the batch, and keep the list
out of the description.
