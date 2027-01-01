# DOCUMENTATION_STYLE.md — Simplified Technical English

The **cross-language** convention for documentation prose. It applies in every
Valkyrja repository, and to every contributor, human or agent.

Write documentation prose in **ASD-STE100 Simplified Technical English (STE)**,
the controlled English of aerospace maintenance manuals. Contributors whose first
language is not English read these documents, and so do coding agents. Each group
fails on the same input — long sentences, passive voice, ambiguous
pronouns, and one idea written two ways. STE removes that input.

STE has a set of writing rules, and a dictionary of approved words.
The dictionary is a licensed ASD document, so this project does not certify
against it. Apply the writing rules in this document, and apply the dictionary's
core discipline: **one word has one meaning, and one meaning has one word.**
Technical names (`ContainerContract`, `sindri`, `26.x`) and technical verbs
(`serialize`, `cache`) are always permitted — STE calls these Technical Names
and Technical Verbs.

## What the style governs

It governs prose that this project writes for a reader:

- Markdown documents — `AGENTS.md`, `README.md`, and every design document in
  the architecture repository.
- Doc comments in source — docblock, Javadoc, TSDoc, docstring.
- PR descriptions, issue text, and commit message text.
- Strings the framework prints to a person — CLI help and exception messages.

It does not govern:

- Code, identifiers, file paths, commands, and program output.
- Quoted material from another source. **Never edit a quote to make it
  compliant.**
- Fixed third-party text, such as the license header.

## The rules

1. **One instruction per sentence.** Keep an instruction to 20 words or fewer,
   and a description to 25 words or fewer.
2. **Use the active voice.** Name the actor. Write "`sindri` reads the config",
   not "the config is read".
3. **Use simple tenses.** Prefer the simple present. Do not use an `-ing` form as
   the verb of a sentence.
4. **Keep the articles.** Write "the provider", not "provider".
5. **Use three nouns or fewer in a noun cluster.** Break a longer cluster with a
   preposition or a relative clause.
6. **Use one term for one thing.** A contract is a "contract" in every document;
   do not call it an "interface" in the next paragraph.
7. **Repeat the noun instead of a pronoun** when more than one noun could be the
   referent.
8. **One topic per paragraph, six sentences or fewer.** Put three or more
   conditions or steps in a vertical list.
9. **Put the warning before the instruction.** State what breaks, then state what
   to do.
10. **No slang, no idiom, no humor.** They do not translate, and an agent reads
    them as fact.
11. **Write a full sentence. Do not splice clauses with an em dash.** Give a
    dash-joined afterthought its own sentence.

Rules 1, 2, and 7 carry the most weight. This paragraph breaks each of them:

> Because the generated cache must mirror what reflection produces exactly, and
> because a duplicate registration is considered to be the developer's error
> rather than something that ought to be silently repaired by the framework,
> middleware is appended by both the runtime collector and `sindri` without any
> deduplication step being applied to it.

The same content in STE:

> The runtime collector and `sindri` append each middleware in order. Neither one
> dedupes. A duplicate registration is the developer's error. The framework does
> not correct the duplicate, because the generated cache must match reflection
> exactly.

**A shorter document is not the goal.** STE often makes a dense paragraph longer,
because one run-on sentence becomes three plain ones. Count re-reads, not words.
A paragraph that a reader understands on the first pass beats a shorter paragraph
that the same reader must parse twice.

This holds for a decision log too, where compression is most tempting. A reader
opens a decision log to answer one question: what did we consider, and why did we
reject it? A run-on sentence hides exactly that answer. **No section of a
document is exempt** — a design record that a reader consults years later has the
most to gain.

## Full sentences instead of the em dash

An em dash joins two clauses into one sentence. The reader holds the first
clause while the second one arrives. Rule 1 removes that load. Write the second
clause as its own sentence. A sentence that wants a dash-joined afterthought
wants two sentences.

The em dash stays where it is the correct tool:

- A table cell, where the dash marks an empty value.
- A label and the gloss after it, in a heading, a list item, or an example
  marker.
- An interruption that grammar requires, and that a comma cannot carry.

> Wrong — one sentence carries three spliced clauses:
>
> The container resolves the binding on the first call — every later call reads
> the cached instance — and a provider registers the binding before the first
> call.

> Right — each clause is a sentence:
>
> The container resolves the binding on the first call. Every later call reads
> the cached instance. A provider registers the binding before the first call.

## Select before you write

STE governs how you write a sentence. This rule governs which sentences you
write. Include a sentence only when it changes what the reader does or decides.
A document is not more complete because it is longer — every sentence the reader
must skip hides the sentence the reader needs.

Cut these before they reach the page:

- **Process narration.** "This was found after the code was written", "every
  example was checked before commit" — state the conclusion, not the journey.
- **Restatement of the artifact.** A PR description does not re-teach the
  section it adds. A comment does not repeat the code below it. A summary does
  not restate the diff.
- **Background the reader can derive.** The diff, the file, and the linked
  document already carry it.
- **The evidence for a rule.** A guide states the rule. The case that produced
  the rule is context, and a reader does not act on it.

Warning: evidence goes stale before the rule does. A rule that carries its own
evidence sends a reader to check the evidence, and the document then states
something that is no longer true. State the rule, and keep the case that
produced it in the pull request description.

**Add context only when all of these are true:**

- A reader needs the context.
- The context is relevant to the rule.
- Someone asks for the context.

> Wrong — the rule carries its evidence, and the evidence names a port status
> that changes:
>
> A port that carries a whole component in one pull request is too large to
> review. The Go port shows the cost. One Go pull request added every component
> at once, and it closed without a merge.

> Right — the rule states what breaks, and nothing else:
>
> A port that carries a whole component in one pull request is too large to
> review. A reviewer cannot read the full diff with care, so the review reports
> style and misses the design.

"A shorter document is not the goal" (above) and this rule do not conflict. That
rule forbids compressing a needed sentence into a dense one. This rule forbids
writing a sentence nobody needs. Write every needed sentence plainly, and no
others.

## State what must be, never what exists

This rule governs each document in the architecture repository.

**A document states what a port must do. It never states what a port has, lacks or
plans.** A port changes without an edit to this repository, so a status goes false, and
a reader plans against it. The source of each port shows what that port implements.

Do not write any of these:

- which port has a component, a protocol, an adapter or a tool
- a word for the progress of a port, such as "not yet", "currently" or "in progress"
- a count that changes with the work, such as the number of files or of ports
- the history of a port, such as a defect that is fixed

Keep the rule when a sentence mixes a rule with a status, and remove the status. Do
not put a softer sentence in place of the status.

```markdown
<!-- Wrong — the second sentence goes false when a port adds the adapter. -->

Every port must have an adapter for an in-memory store. Two ports do not have it yet.
```

```markdown
<!-- Right — the rule alone, and no later work makes it false. -->

Every port must have an adapter for an in-memory store.
```

These are not a status, so a document can hold them:

- the tool, the adapter or the spelling that a document in `language/` assigns to that
  language, or that another document names in an exception with its reason
- a limitation of a language, its runtime or its ecosystem, and a permitted variation
- a number that is the rule itself ([Leave out the count](#leave-out-the-count))
- a decision about support, with its versions and its dates
- an upgrade guide and the changelog

## Leave out the count

**Do not count the things that a document lists, when the sentence says the same without
the number.** Write "the other stages", and not "the other four stages". With the number, a
later change to the list makes the sentence false in every document that repeats it.

A number stays when it is the rule itself:

- a length or a limit, such as an instruction of 20 words or fewer
- a quantity that a reader must obey, such as exactly one method on each handler contract
- a value that code compares, such as a status code or an exit code

```markdown
<!-- Wrong — a new stage makes the sentence false. -->

The entry stage and the exit stages have names of their own protocol. The other four
stages have the same name in every protocol.
```

```markdown
<!-- Right — the sentence stays true when the list changes. -->

The entry stage and the exit stages have names of their own protocol. The other stages
have the same name in every protocol.
```

## Put each statement where it belongs

This rule governs the architecture repository.

**The root documents, `convention/` and `component/` apply to every language.** They
state what each port must do. They name a language only for an exception, and they give
the reason for the exception with it. The lists of the ports, of their package names,
and of their version support also name each language. A table can also compare the
languages, where it shows how a rule or an exception applies in each one. An upgrade
guide names a language too.

**`language/<name>/` says how that language implements what the architecture requires,
and why that way.** It applies to every repository of that language. It holds the tools,
the spellings, the idioms, and each rejected alternative with its reason. It never
contradicts a document that applies to every language.

A reader who ports a feature reads the requirement once, and then the way that one
language meets it. A detail of one language in a shared document hides the requirement
from the readers of the other languages. An exception without its reason reads as an
omission, and the next reader corrects it.

A code example in a shared document still shows one language, because the example shows
the rule and not the language ([Code examples](#code-examples)).

```markdown
<!-- Wrong — a list of languages and their spellings, in a document for every language. -->

PHP declares a route with an attribute, Java with an annotation, and TypeScript with a
decorator. Go does not have it.
```

```markdown
<!-- Right — the requirement, then the exception with its reason. -->

A port lets an application declare a route with a marker on the method that handles it.
Go has no marker, because a Go program cannot read metadata on a method at run time. A
Go application declares each route in a provider.
```

## Never attach a pointer to the clause that says why

Warning: a pointer on a reason clause reads as the authority for the claim. State
the claim, and attach no pointer to it.

Where a reader needs another document to act, point at it from the sentence that
says what the thing is, or what the other document holds. That document holds a
shape, a list, or a procedure this document does not.

The test is where the pointer sits, not whether one exists. A pointer stays only
where the answer to each question is yes:

1. Does the clause the pointer sits on say what the thing is, rather than why the
   claim holds? A clause that says why defends the claim, whatever words it uses:
   `because`, `since`, `which is why`, `rather than`, `for the reason in`.
2. Does the other document hold a shape, a list, or a procedure this one does
   not? Where it holds none of those, the reader acts on nothing there.

No claim here needs defending more than another, because each claim follows from
some convention. A pointer on one claim marks that claim as the one a reviewer
questioned, which tells a reader nothing about the framework.

> Wrong — the pointer sits on the reason:
>
> A component's config is split per concern rather than held in one object
> ([`COMPONENT_CONFIG.md`](COMPONENT_CONFIG.md)).

> Right — the reason stands alone, and the pointer moves to what the reader acts
> on:
>
> A component's config is split per concern rather than held in one object. Each
> adapter gets its own config contract
> ([`COMPONENT_CONFIG.md`](COMPONENT_CONFIG.md)).

## Code examples

Every rule that has a code shape gets a code example. Prose states the rule; the
example shows it. A reader who does not yet know the rule must be able to copy
the example and be correct.

**A document that states a cross-port contract is the exception, and it carries no
code example at all.** Every component contract, `component/<NAME>/<NAME>.md`, is
one, and so is a `convention/` document whose subject is a contract the ports
implement rather than a rule about how code is written — the lifecycle, the
handlers, the providers, the binding keys, the generated data, the build tool, and
the parity baseline.

The reason is that an example has to pick one language. A reader then copies the
syntax instead of satisfying the contract, and the port that reads it last
inherits the first port's spelling as though it were the rule. The examples live
in each port's own `README.md`, next to the code they describe. The examples for the
providers live in the documents of each port under `language/`.

A `convention/` document whose subject **is** a code shape still carries examples,
because the shape is the rule: the structure taxonomy, the comment rules, the
shell rules, and this document.

A contract document still **names** things. A stage name, a contract name and
a method name are shared vocabulary, so the document states them and a port takes
each one as it is. What the document must not do is narrate one implementation:
naming the method a caller invokes is the contract, and tracing which private
method that one delegates to is the mechanism that goes stale.

- **State the rule in prose first.** An example never replaces the rule. The
  prose carries the reason, and the reason is what a reader needs to apply the
  rule to a case the example does not cover.
- **One idea per example, 20 lines or fewer.** Split a longer example.
- **Show the wrong form, then the right form**, when a rule is easy to break.
  Mark each form, and say in a comment why it is wrong or right.
- **Use real names from the framework.** Do not invent `Foo` or `Bar`. Verify
  every name in the source tree before you write it. See
  [Verify every name](#verify-every-name).
- **Tag every fence with its language** — `php`, `java`, `ts`, `go`, `python`,
  `bash`. Highlighting and tooling read the tag.
- **Show the code of a port in PHP in a shared document.** A document in
  `language/<name>/` shows only its own language.
- **The shape is what has to be right, not the surroundings.** An example is an
  illustration, not a compilable unit. See
  [An example illustrates, it does not compile](#an-example-illustrates-it-does-not-compile).
- **Write an example, never a copy of the source.** See
  [An example, never a copy](#an-example-never-a-copy).

The taxonomy rule in [`STRUCTURE.md`](STRUCTURE.md) — "for `Abstract`, `Enum`, and
`Trait` the segment carries the meaning, so the name must not repeat it" — takes
this example:

```php
// Wrong — the class name repeats the segment.
namespace Valkyrja\Log\Logger\Abstract;

abstract class AbstractLogger implements LoggerContract {}
```

```php
// Right — the segment says "abstract", so the name does not.
namespace Valkyrja\Log\Logger\Abstract;

abstract class Logger implements LoggerContract {}
```

## An example illustrates, it does not compile

An example shows a reader the shape to write. It is not a unit anyone runs, so it
does not carry what a compiler needs and a reader does not.

**Leave out the surroundings.** An example omits imports, a package or namespace
line, the enclosing class, a constructor, unrelated members, and the setup a real
file needs. Showing them buries the one thing the example is for.

**Get the shape right.** These are what a reader copies, so each one is checked
against the source before it is written:

- the **names** — a class, a method, a property, an attribute, an enum case
- the **signature** — the parameters, their order, their types, the return type
- the **declaration** — where a thing is declared, and on what

Warning: a wrong shape teaches a reader to write the wrong code, and it survives
every check this project runs. A missing import teaches nothing at all, because a
reader supplies it without noticing. Spend the effort on the first.

So an example that names a method no port declares is a defect. An example whose
annotation names a type it did not import is not, and neither is one that stops
mid-body with an ellipsis.

## An example, never a copy

**A document does not hold a copy of the source. A document shows usage, and it
states what the code does.**

A copy of the source does neither. The copy drifts when the source moves, and
the next reader trusts the copy.

This rule holds in every document. A convention document, a design document, and
a component's `README.md` each obey it.

### The test

Read the block, then look for the same lines in the source tree.

- A real file holds the same body. The block is a **copy**. Remove it.
- No source file holds the block, and the block shows a caller how to use the
  API. The block is an **example**. Keep it.

The source tree decides, and the writer's intent does not. A block that a writer
meant as an example is still a copy when a real file holds the same body.

### The API surface is not a body

A document names the real API. A document never reproduces the implementation.

| A document shows this                    | A document never copies this            |
| ---------------------------------------- | --------------------------------------- |
| A class name, a method name, a namespace | A method body                           |
| A contract declaration                   | A constructor body                      |
| A method signature                       | A default value copied from a config    |
| An enum's cases                          | A real class that implements a contract |

A contract declares what a caller programs against, so a document quotes the
contract. A body is how the framework satisfies the contract, so a document
states what the body guarantees.

### Name the class, do not reproduce it

A reader who needs the real code opens the file. Name the class, state what the
class does, and stop there.

A code example shows a reader how to implement something. This rule says what a
document must not hold, so this rule takes no code example. A block that
demonstrates the copy is one more copy in the document.

### Keep what the block conveys

Warning: a removal that drops information is worse than the copy. State what the
block conveys before you remove the block. The replacement carries the same
information.

A copied body usually shows a shape that a caller reuses, and it shows which real class holds that shape. A caller-facing example
carries the first. Prose that names the class carries the second.

### Verify every name

Warning: an invented name fails the way a copy fails. A name that no source file
holds, and a name that contradicts another document, each assert something that
is false.

- Confirm a real name in the source tree before you write the name.
- Invent a name only for the caller's own code, such as an application class or
  an application contract.
- Reuse the invented names that this project established: `NotifierContract`,
  `SlackNotifier`, and `TeamsNotifier`, in
  [`language/php/README.md`](../language/php/README.md). A second document uses
  those names, and it does not redefine them. A `component/` document
  establishes no such name, because it carries no example.
- Use `ChannelContract` and `MailChannel` for an example of a contract, as the
  section "Contracts" of each language document does.
- Never write `Foo` or `Bar`.

## Keep a document true

**Update the document in the same pull request as the change.** A change to behavior, to configuration, or to a public API
also updates every document that describes it. The component's `README.md` is the usual one, because each component
documents its configuration and its container bindings there. Never leave the documents for a later sweep.

A document that describes the old behavior is worse than no document, because the reader trusts it. The file then asserts
something that is false. [`COMMENTS.md`](COMMENTS.md#a-comment-never-states-a-transient-condition) describes the same
failure for a comment. A later sweep also loses the reason for each edit, because the sweep is one large commit that no
longer sits next to the change it explains.

**The documentation is part of the definition of done.** A pull request that changes an env constant, a config property, a
container binding, or a contract is not complete while a `README.md` still lists the old one. A breaking change on `master`
also adds its entry to the upgrade guide, as [`UPGRADE_GUIDES.md`](UPGRADE_GUIDES.md) says.

**Verify a claim before you write it.** A sentence about another file is a claim, and you check a claim rather than assert
it. Open the file, and read the code the sentence describes. This governs a comment, a `README.md`, a pull request
description, and a review reply.

Warning: a wrong claim outlives wrong code, because the next reader trusts prose and does not check it.

---

## When you edit an existing document

Rewrite the paragraph you touch, not the whole file. A large style-only rewrite
hides the change that the PR is about, and it makes the diff impossible to
review. A `docs:` PR may rewrite a full document for style alone, but then it
changes nothing else.
