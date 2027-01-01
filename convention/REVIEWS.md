# REVIEWS.md — how a change is reviewed

This document says how to review your own change before you push it, and how to answer the findings of a review.
[`PULL_REQUESTS.md`](PULL_REQUESTS.md) says how the change becomes a pull request.

---

## Review your own diff before you push

**A push says the change is ready to review.** Warning: a pull request with the
`claude-review` label gets an automated review after each push, so a change that
still moves spends several review rounds. Each round reports the same kind of
finding again. Review the diff yourself first, against these documents, the way
the reviewer reads it.

Read the diff for these, because a self-review finds them and a compiler does
not. Read the branch's commits for the reversal below:

- **A claim you did not check.** A sentence about another file is a claim. Open
  the file, and read the code that the sentence describes.
- **A test that passes for a wrong implementation.** See
  [`TESTING_METHODOLOGY.md`](TESTING_METHODOLOGY.md#a-test-cannot-take-its-expected-value-from-the-code-under-test).
- **A document that this change made false.** A `README.md`, a design document,
  or a doc comment describes behavior that the diff changed. A later commit on
  the branch also moves the code under prose that an earlier commit wrote.
- **A line that breaks a documentation rule.** The writing rules, the selection
  rule, and the rules for code examples, in
  [`DOCUMENTATION_STYLE.md`](DOCUMENTATION_STYLE.md).
- **A fix that answers part of the finding it came from.** A finding that lists
  criteria is a checklist. Read the fix back against the list before you resolve
  the thread.
- **A commit that reverses an earlier commit on the branch.** The diff shows
  the net text and not the reversal.
- **A failure of the call you wrapped that no guard handles.** Name
  each way the call fails before you write the guard. A call reports a failure
  through a return value, through a warning, and through a throwable. A call can
  also do part of the work and report the count instead of a failure. One call
  reports several failures, and each one takes a guard. This example writes the
  guards for the two the return value reports:

  ```php
  // fwrite returns false for a failed write, and a count below the length for
  // a partial write.
  $written = fwrite($stream, $data);

  if ($written === false) {
      throw new ComponentStreamWriteException('The stream write failed');
  }

  if ($written < strlen($data)) {
      throw new ComponentStreamWriteException('The stream wrote part of the data');
  }
  ```

**Write the prose last.** A `README.md` paragraph, a doc comment, and the pull
request description each describe code. Each one goes stale when the code
moves, so write each one when the code stops moving. Read each one again before
the push that carries it.

---

## Answer every finding

**A pull request that carries the `claude-review` label is done when the review
has reported and every finding has an answer**, and not when it opens. Wait for
that review. The review runs after the other checks, and a busy organization can
hold it for many minutes. A pull request left the moment it opens is a pull
request whose findings nobody reads.

Warning: a finding can be wrong. **Verify each one against the code and the
documentation before you act on it.** A reviewer that states a fact you can check
has given you something to check, not something to obey. A wrong finding that you
"fix" makes the change worse, and it teaches the next reader that the wrong
statement was right.

Each finding gets one of three answers:

- **The finding is right.** Read the fix back against the finding, in the
  context of the whole change. Review the fix and run the checks, then push it
  and resolve the thread in the same turn. Do not wait for the reviewer to
  confirm. A fix is a change, so it gets the same review of your own diff
  and the same checks as any other change. A fix pushed straight from the editor
  is how a round ends up reporting the fix's own defect.

- **The finding is wrong, or you disagree.** Leave the thread open and reply with
  the evidence. When a person made the change, a maintainer decides.
  When a coding agent made the change, its user decides, not the agent.
- **The finding is right and out of scope.** Leave the thread open, open an
  issue, and reply with the number.

Warning: never resolve a thread to clear the list. An open thread means open
work, and resolving one that the code does not answer hides it. Resolve a thread
only when the change answers it.

**Apply a fix in the context of the whole change.** A finding quotes a few
lines. An author who reads only those lines lands a fix in a file that earlier
fixes already changed. The fix then reverses an earlier decision, or it
falsifies prose an earlier commit wrote. Read the whole file, and read the
earlier commits on the branch. Say in the commit message when a commit
reverses an earlier one.
