# Branch Promotion

This document records the design for branch promotion. Promotion moves each
merged change from a lower version branch to every higher branch and to
`master`. The `cherry-pick-commits` workflow in the `.github` repository does
the work.

---

## 1. The problem

A fix merges to the lowest affected `??.x` branch that the port supports (see
[`PULL_REQUESTS.md`](PULL_REQUESTS.md#the-target-branch)). Every higher branch and `master` need the same
fix. A fix that merges to `master` needs no pick. A person who must remember each pick forgets one sooner or later, and a
higher branch then falls behind. The risk grows with each open version branch.

`rebase-to-master` cannot carry the fix either. The workflow force-pushes
`master` onto the latest `??.x`, and it refuses when `master` holds commits of
its own. Its `allow_diverged` input overrides the refusal and rewrites the
commits that `master` holds. A cherry-pick writes a new commit on the
destination, so `master` holds commits of its own after the first promotion.

Warning: never set `allow_diverged` while `master` holds new work. New work lands
on `master` directly, and the input rewrites those commits.

Promotion is therefore automatic. A person acts only when a change must stay on
its branch, or when a pick does not land (§5).

---

## 2. The design

Each repository's `cherry-pick-commits.yml` runs when a pull request into a
`??.x` branch merges. The run does the following:

1. Reads the merged pull request, and stops when the promotion signal (§3)
   says that the change stays.
2. Lists the destinations: every supported `??.x` branch above the base, in
   version order, then `master`. `SUPPORTED_VERSIONS` selects the supported
   branches.
3. Cherry-picks the squash merge commit onto each destination with
   `git cherry-pick -x`.
4. Tests each clean pick, and pushes the tested commit to its destination. A
   destination that holds the change already takes no pick.
5. Opens a pull request for each pick that conflicts or does not pass its CI (§5).
6. Comments on the merged pull request with the result for each destination.

Each destination receives the same merge commit, so a conflict on one branch
does not stop the picks to the others.

**The test.** A change that passes on a lower branch can break a higher one
without a conflict. The run therefore pushes each clean pick to
`cherry-pick-test/<number>-to-<destination>`, and it waits for the CI of that
commit in the same job. The push to the destination never uses force, so the
destination takes only the commit that CI tested. When another merge moved the
destination first, the run picks again onto the new tip and tests the new pick.
All the picks of one run share 45 minutes. When the destination keeps moving
until the time ends, the run opens a pull request (§5). The run deletes the test
branch when it is done.

The `ci.yml` of a repository starts the test, so its push branches name the test
branches:

```yaml
on:
  push:
    branches: ["master", "*.x", "cherry-pick-test/**"]
```

Keep `push` and `branches` on lines of their own. The run does not find the name in a
one-line `push: { … }`.

A job that runs only on a pull request does not run on the pick, because the test is a
push. That job ran on the origin pull request. A repository whose `ci.yml` runs each job
only on a pull request tests nothing on a push, so the line changes nothing there. The
run reads the line from the pick itself, so the destination branch must hold it:

- When the line is missing, the run does not wait. The pick lands without a test.
- When the line is there, the run waits up to 5 minutes for CI to start. GitHub
  starts a run within seconds, also when its jobs wait for a runner. When no CI
  starts, the run opens a pull request (§5), and the next destination keeps the
  rest of the time.
- When CI starts and skips every job, the pick lands without a test.

The result says when a pick landed without a test.

The run pushes with the app token, not `GITHUB_TOKEN`. A push made with
`GITHUB_TOKEN` starts no other workflow, so CI would run neither on the test
branch nor on the destination.

---

## 3. The promotion signal

A change promotes unless one of these says that it stays:

| Signal                                                                | Why the change stays                                                 |
| --------------------------------------------------------------------- | -------------------------------------------------------------------- |
| A bot opened the pull request, or its head branch starts with `deps/` | Automation opens its own pull request on each branch and on `master` |
| The head branch starts with `cherry-pick/`                            | The pull request is a promotion already                              |
| The pull request carries the `no-cherry-pick` label                   | The author keeps the change on its base branch                       |
| The body checks "Keep this change on its base branch"                 | The author keeps the change on its base branch                       |

An automated change never promotes. The dependency refresh and the
workflow-reference sweeps run on every supported version branch and on
`master`, so each branch receives its own update. A promoted copy would
duplicate the destination's own pull request, and a promoted lockfile can apply
cleanly to a branch whose manifest has moved on.

A release commits to its version branch without a pull request, so its commits
never promote. This is deliberate. The changelog on `master` records the
releases cut from `master`, and a version branch's entries do not belong there.
In `.github`, the template pins on `master` fall behind. The next version
branch is cut from `master` with those pins, and its first release re-pins
them.

A dependency fix that a lower branch needs is a person's pull request, and it
promotes like any other fix. A fix that only that branch needs takes the label
or the checkbox.

The pull request template carries the checkbox under "Carry forward". Set the
label or the checkbox before the merge, because the run reads the pull request
once, when it merges.

```markdown
## Carry forward

- [x] Keep this change on its base branch _(skip the automatic cherry-pick to later branches and master)_
```

---

## 4. What a promoted commit preserves

The squash merge on the source branch produces a commit that identifies itself:

- The **subject** is the pull request title plus the pull request number.
  GitHub links the number to the origin pull request from any branch.
- The **body** is the pull request description, which holds the durable
  explanation (see [`AGENTS.md`](../AGENTS.md) §3, rule 10).
- The **author** is the person who wrote the change.

A clean pick preserves all three, and adds one line: the
`(cherry picked from commit …)` trailer that `git cherry-pick -x` writes.
GitHub links that hash to the origin commit. From `git blame` on any branch, the
origin pull request is one click through the subject, and the origin commit is
one click through the trailer.

The SHA differs on each branch, because a pick writes a new commit. Every
project that keeps version branches beside `master` has the same property, and
the trailer is what ties the copies together.

---

## 5. Picks that need a person

A pick that conflicts opens a pull request against the destination:

- The branch is `cherry-pick/<number>-to-<destination>`.
- The one commit holds the conflict markers. A path that the pick deletes
  holds the destination's copy and no marker, so a comment on the pull request
  lists every conflicted path. When an earlier run made the branch, the comment
  lists no paths, and the resolver compares the branch with the origin pull
  request.
- The title is the origin pull request's title.
- The pull request carries the `cherry-pick-conflict` label, and the run
  assigns it to the origin author.

A clean pick opens the same pull request when its CI fails, does not start, or
does not finish in time. The commit then holds the clean pick, unless an earlier
run made the branch. The comment names the jobs that failed, or says that no CI
started or that the time ran out.

Resolve the markers or fix the checks on that branch, then merge the pull
request. To drop the change from that destination, close the pull request and
delete the branch. When a rerun lands the pick, close the pull request that the earlier
run left open. The result names it. A manual pick does not name a pull request that a
merge run opened.

A pick that fails for another reason, such as a git error, opens no pull request. The
run fails, and a later merge does not pick that commit again, so rerun the workflow or
start a manual pick (§8).

Every repository enforces squash-only merges, so the squash writes a new commit
whose author is the app. The squash copies the description into the commit
body, so the description holds only what stays true after the merge: one
summary line, the `-x` trailer for the ledger (§6), and a `Co-authored-by`
trailer that credits the origin author:

```text
Cherry-pick of #123 to `master`.

(cherry picked from commit 5f00ed1a31aceae8f52a5293ceeb95be6cf744f6)

Co-authored-by: octocat <583231+octocat@users.noreply.github.com>
```

---

## 6. The ledger

The `-x` trailer is the ledger. A clean pick carries the trailer, and a pull
request for a pick carries it in the description (§5), so the destination branch's
history records every promotion:

```bash
git log origin/master --grep "cherry picked from commit $ORIGIN_SHA"
```

A change is promoted when the grep finds it. A destination that held the change
already takes no pick and no trailer, so the comment on the origin pull request
is the record for that result. The comment lists the result for each
destination.

---

## 7. Decisions considered and rejected

**A promotion pull request for every pick.** Rejected. Every repository enforces
squash-only merges, so the merge button replaces the author, the subject, and
the body that §4 preserves with the pull request's own. Landing the pull request
outside the merge button, by moving the ref, needs the same app bypass that the
direct push uses, and adds a pull request and a sweep on top of it. A push to a
test branch runs the push jobs of the CI without a pull request. A pull request opens only
when a pick needs a person (§5).

**A scheduled sweep.** Rejected. A merge trigger promotes each change when it
lands, so the higher branches never wait for a schedule, and the run has the
origin pull request in hand for the signal and the comment.

**Pick one rung at a time.** Rejected. Each destination receives the origin
merge commit, so a conflict on a middle branch does not hold back the branches
above it.

**Promote by opt-in.** Rejected. A lower-branch fix almost always belongs on
every higher branch, so the default carries it, and a change that stays takes
the label or the checkbox (§3).

**A central state file for the ledger.** Rejected. A file drifts from the
branches it describes, and every write needs its own commit. The `-x` trailer
travels with the commit it records and cannot drift (§6).

---

## 8. Manual picks

A manual dispatch of `cherry-pick-commits.yml` picks one hash to one
destination. The run tests the pick in the same way (§2), and it copies the
destination to `<destination>-backup` just before the pick lands. A conflict
fails the run, and the run opens no pull request. The destination does not
change, and the person who started the run resolves the conflict by hand.

A pick that fails its CI opens the pull request of §5. A manual run does not read
the origin pull request, so it posts no result comment, and the run log holds the
result. These parts of the pull request differ:

| Part             | Value in a manual run                                      |
| ---------------- | ---------------------------------------------------------- |
| Branch names     | The first 12 characters of the hash in place of the number |
| Title            | The subject of the commit, without its pull request number |
| Summary line     | The hash in place of the number                            |
| `Co-authored-by` | The author of the commit                                   |
| Assignee         | The person who started the run                             |

Use a manual pick for a change that a middle branch must not receive, or for a
pick that the merge trigger skipped or that failed.
