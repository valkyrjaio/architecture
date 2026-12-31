# PR_DESCRIPTION.md — what a pull request description holds

The **cross-language** convention for the pull request description. It applies
in every Valkyrja repository, and to every contributor.

The description is permanent. Merges are squash-only, and the squash merge
writes the pull request title as the commit subject and the entire description
as the commit body ([`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md)). The
description is what `git log` shows for the change, forever. Write it for the
reviewer today, and for the reader years later.

Warning: a long description buries the sentence the reader needs. Say what
changed and why. When the pull request has a Changes list, the list can name the
files, and the prose does not have to. The rules below keep the what and the
why, and drop what the diff shows.

## The description holds the what and the why

A pull request answers five questions. GitHub records the when and the where,
and the diff records the how. The description holds the two the reader cannot
derive: what changed, and why the change is right.

Warning: a description that restates a specific edit binds the description to
the code. A later push then makes the description false until someone corrects
both together. Write "Update the Python binding keys, because the old keys were
wrong", not "Change the key from `valkyrja.container.ContainerContract` to
`valkyrja.container.manager.ContainerContract`". The first form stays true
through every revision of the pull request.

## Correct the description before the push

A push to an open pull request can make its description false. Read the
description against the full diff that the push creates. Correct the
description before the push, never after the push.

The automated review of a labeled pull request reads the description together
with the code. It blocks on a false statement. An edit to the description does
not start a new review, so a correction after the push costs a second round.

```bash
# Wrong — the push starts the review while the old description still stands.
git push
gh pr edit 123 --body-file description.md
```

```bash
# Right — the review reads the new code and the new description together.
gh pr edit 123 --body-file description.md
git push
```

## Test every sentence

Keep a sentence only when it states what changed or why the change is right,
and the diff cannot show it. Discard every other sentence. Add a table or a
verification note only when it carries something a reviewer would otherwise
miss.

Four kinds of sentence always fail the test:

- **The origin of the change.** Where a rule lived before, who could see it,
  how many times a review flagged the problem. The reader acts on the change,
  not on its history.
- **The case for an uncontested decision.** A decision is one sentence: the
  choice, then the reason. Discard the argument for it — the cost of the
  alternative, the harm avoided. Make that case in the review thread, when a
  reviewer contests the decision.
- **A description of the added text.** The diff shows what the pull request
  adds. Do not describe the added text, and do not explain a reason the added
  text already states.
- **A defense of the edit's shape.** Why the change is a paragraph and not a
  table row, why a section keeps its place. The shape is the how, and the diff
  records the how.

> Wrong — six sentences, and every one fails the test:
>
> The requirement lived only in a code comment, which no reader of the document
> can see. A review flagged the missing key twice. This pull request records
> the requirement. The alternative was a silent default, but a default doubles
> the code paths to test and hides a wrong configuration from the developer.
> The new section states the error the framework throws, so a reader knows what
> a missing key does. The section sits below the configuration table, so a
> revert removes one paragraph instead of rebuilding the table.

> Right — the same change, the what and the why:
>
> Record in the component's `README.md` that the `app.env` key is required. The
> framework throws on a missing key instead of guessing a default, and the
> document did not say so.

## The description's prose is sentences, and one clause carries the failure

The prose in a description carries no title line of its own, no code block, and
no walkthrough of a failure. The diff holds the code, and one clause carries the
failure that the change answers. A table and a verification note stay permitted
under the test above, and the `Closes #123` line stays required when an issue
tracks the work. The template's Types of changes, Carry forward, and Changes
sections stand outside this shape.

The automation writes the description of a cherry-pick conflict pull request,
and that pull request is the exception to the rules in this document.
[`BRANCH_PROMOTION.md`](BRANCH_PROMOTION.md) states what its description
carries. A reviewer still reports a false statement, a missing required line, a
sibling link, or British spelling in it.

There is no sentence count, because a count sets a target and an author writes
to a target. Cut a sentence that fails the test above. Cut a word that adds
nothing to the sentence around it.

> Wrong — a title line and a walkthrough of the mechanism stand in for the
> sentence that says what changed:
>
> **Why the exiter sets the exit code**
>
> `Exiter::exit()` ends the process before the buffer drains, so a write the
> buffer still holds never reaches the operating system. The command then
> reports success for output that never arrived, and the listing below shows
> the body that replaces it.

> Right — one sentence says what changed, and one clause says why:
>
> Set the exit code in `Exiter::exit()` instead of ending the process, because
> a process that ends at once drops a write a stream has buffered.

## A description can name a class or a contract method, never a signature

Warning: a restated signature buries the answer in detail. Keep the signature in
the diff. A description can name a class or a contract method, because those
names survive every revision. Write "Rename `checkRoute` to `isValidRoute` to
follow the method-naming conventions". This rule governs the Description prose.
The section
[A bullet says what changed, and stops](#a-bullet-says-what-changed-and-stops)
governs a Changes bullet.

## Never name the place inside a file

When the description names a file, say what changed in it. Do not name where
inside the file the change went — after which section, below which table, next
to which method. The diff shows the position. This rule governs the Description
prose and the Changes list alike.

> Wrong — the bullet names a position the diff already shows:
>
> - **`README.md`** — adds the queue section below the configuration table.

> Right — the bullet names the file and the change:
>
> - **`README.md`** — documents the queue component.

A position rarely matters. When the position is the change, name it, and state
why it matters:

> - **`ci.yml`** — runs the lint job before the build jobs, because every
>   build job reuses the lint cache.

## A bullet says what changed, and stops

Warning: the diff already carries a file's detail, and a reviewer checks every
concrete claim. A wrong claim costs a review round, and that round does not
reach the code.

A Changes bullet says what changed in a few words. The bullet never lists the
members that a file declares, such as the methods, the properties, or the enum
cases. One exception holds. A member name belongs in the bullet when a change
to that member is the whole change, such as a rename. A member name stays out
when the member is one detail of a larger change.

The bullet does not label the addition as new. The bullet does not say the file
lacked the addition. A verb such as "adds" says both already.

> Wrong — the bullet calls the surface new, and it lists the contract's
> methods:
>
> - **`src/Valkyrja/Container/Manager/Contract/ContainerContract.php`** — adds
>   the new binding and lookup surface, with `bind`, `bindAlias`,
>   `bindSingleton`, and `get`.

> Right — the bullet names the file and what changed:
>
> - **`src/Valkyrja/Container/Manager/Contract/ContainerContract.php`** — adds
>   the binding and lookup surface.

## A temporary explanation lands in the description, not in a comment

A comment in code or config must stay true indefinitely, so a temporary
explanation never goes in a comment ([`COMMENTS.md`](COMMENTS.md)). Put the
explanation in the description instead.

State the explanation in a sentence or two. The description takes the
explanation, not the essay around it.

## When a reviewer reports a finding on the description

A reviewer reports a finding on the description in these cases:

- The description states something false, about the change or about anything
  else.
- The description does not say what changed.
- The description does not say why the change is right.
- The description lacks a line that a guide requires, such as `Closes #123`.
- The description links a sibling pull request, which
  [`AGENTS.md`](../AGENTS.md) forbids.
- The description uses British spelling instead of American English.

A reviewer reports only the cases above. A reviewer does not report a
description because the description is short or long. A reviewer does not
report a preference for other words.

The author follows every rule in this document, in [`AGENTS.md`](../AGENTS.md), and
in [`DOCUMENTATION_STYLE.md`](DOCUMENTATION_STYLE.md). The rules that the cases
above do not name, such as a named position or a sentence that fails the test,
bind the author only.

## The template

The description follows the
[PR template](https://github.com/valkyrjaio/.github/blob/26.x/.github/PULL_REQUEST_TEMPLATE.md),
which has four sections:

- **Description** — the prose that the rules above govern.
- **Types of changes** — check every box that applies.
- **Carry forward** — check the box only when the change must stay on its base
  branch. See [`BRANCH_PROMOTION.md`](BRANCH_PROMOTION.md).
- **Changes** — one bullet per file or per logical change: the bold file or
  component name, an em dash, and what changed. Two rules govern the bullet:
  - [Never name the place inside a file](#never-name-the-place-inside-a-file)
  - [A bullet says what changed, and stops](#a-bullet-says-what-changed-and-stops)

  The list is optional for a small pull request whose Description already
  covers everything.

When an issue tracks the work, put `Closes #123` in the Description. The
description becomes the squash commit body, so that line is what closes the
issue on merge, and it is where the link durably lives.
