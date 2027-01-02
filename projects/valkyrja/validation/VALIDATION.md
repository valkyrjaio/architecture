# Validation

The Validation component: what it does, how it is used, and the names and
behavior every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

Validation checks a value against a rule and reports what failed. It owns the
rules and the reporting, and nothing about where the value came from.

A protocol's struct is what usually drives it ([`HTTP.md`](../http/HTTP.md)), so this
component is the thing a boundary uses rather than something application code
calls directly on every value.

---

## Hierarchy

| Subcomponent | Holds                                                 |
| ------------ | ----------------------------------------------------- |
| `Validator`  | the component contract: run rules, report failures    |
| `Rule`       | the rule contract, and one class per rule             |
| `Constant`   | the shared vocabulary                                 |
| `Throwable`  | the component's throwable contract and its exceptions |

There is no adapter and no config, because a rule is not a service an
application swaps.

---

## A rule is an object, not a string

Every rule implements one contract:

| Operation    | Does                                         |
| ------------ | -------------------------------------------- |
| `getSubject` | returns the value the rule is about          |
| `isValid`    | answers whether the value satisfies the rule |
| `validate`   | fails loudly when it does not                |

**Two forms of the same question, deliberately.** `isValid` answers; `validate`
fails. A validator running many rules wants the answer so it can collect every
failure, and a caller checking one condition wants the failure. The naming rule
makes which is which readable without the documentation
([`METHOD_NAMING.md`](../../../convention/METHOD_NAMING.md)).

**A rule carries its own subject.** A rule is constructed with the value it
judges rather than taking it as an argument, which is what lets a set of rules
over different values be run as one list.

A rule expressed as a string — a name, with arguments packed into it — is what
this component deliberately does not do. A string is not checkable by a compiler,
not discoverable by a reader, and its arguments have to be parsed.

---

## The validator

| Operation              | Does                                      |
| ---------------------- | ----------------------------------------- |
| `setRules`             | gives the validator the rules to run      |
| `isValid`              | runs them, and reports whether all passed |
| `getErrorMessages`     | returns the failures, keyed by subject    |
| `hasFirstErrorMessage` | reports whether there is at least one     |
| `getFirstErrorMessage` | returns the first                         |

**The validator declares `isValid`, the same name a rule declares.** A caller
asks the validator whether the data is valid, and the validator consults its
rules to answer. The rules are not what the caller asks about, so a name such as
"validate the rules" would name the wrong subject. It would also promise a
failure rather than an answer.

**The validator runs every rule rather than stopping at the first failure.** A
person filling a form wants every problem at once, not one per submission. That is
the whole reason a validator exists rather than callers running rules themselves.

**Every `isValid` call starts with no failures.** The answer and the messages
describe that call only, so a failure of an earlier call never stays. A caller can
give a validator new rules and run it again.

The failures are keyed by subject, so one subject reports one message: a later
failing rule for the same subject replaces the earlier one. A caller that needs
every rule's complaint for one subject reads them as the rules run.

The first-message operations exist for the caller that shows one thing — a
single-field check, or an API that reports one reason.

---

## The messages

**Every port ships the same message for the same rule.** `Constant/` holds one
message for each rule that ships, and a port copies the text exactly
([`THROWABLES.md`](../../../convention/THROWABLES.md#messages)).

| Constant             | Rule              | Message                                       |
| -------------------- | ----------------- | --------------------------------------------- |
| `REQUIRED`           | `Required`        | This field is required.                       |
| `INT_GREATER_THAN`   | `GreaterThan`     | This field value is too low.                  |
| `INT_LESS_THAN`      | `LessThan`        | This field value is too high.                 |
| `IS_EMAIL`           | `Email`           | This field must be a valid email.             |
| `IS_EQUAL`           | `Equal`           | This field must be the same.                  |
| `IS_BOOL`            | `IsBool`          | This field must be a boolean.                 |
| `IS_EMPTY`           | `IsEmpty`         | This field must be empty.                     |
| `IS_NUMERIC`         | `IsNumeric`       | This field must be numeric.                   |
| `IS_STRING`          | `IsString`        | This field must be a string.                  |
| `IS_NOT_EMPTY`       | `NotEmpty`        | This field must not be empty.                 |
| `IS_NOT_EQUAL`       | `NotEqual`        | This field must not be the same.              |
| `ENTITY_EXISTS`      | `EntityExists`    | This field must match an existing entity.     |
| `ENTITY_NOT_EXISTS`  | `EntityNotExists` | This field must not match an existing entity. |
| `STRING_ALPHA`       | `Alpha`           | This field must contain only letters.         |
| `STRING_CONTAINS`    | `Contains`        | This field must contain another string.       |
| `STRING_ENDS_WITH`   | `EndsWith`        | This field must end with another string.      |
| `STRING_LOWERCASE`   | `Lowercase`       | This field must be lowercase.                 |
| `STRING_MAX`         | `Max`             | This field is too long.                       |
| `STRING_MIN`         | `Min`             | This field is too short.                      |
| `STRING_REGEX`       | `Regex`           | This field must match the regex.              |
| `STRING_STARTS_WITH` | `StartsWith`      | This field must start with another string.    |
| `STRING_UPPERCASE`   | `Uppercase`       | This field must be uppercase.                 |

A rule that fails throws `ValidationRuleFailureException`, and the message of the
throwable is the text of the rule.

The validator writes the subject, a colon and a space before the message, such as
`fullName: This field is required.`

**An application overrides a message by passing its own text to the rule.** The
validator then reports that text in the same form.

---

## Structure

| Subcomponent | Holds                                                 |
| ------------ | ----------------------------------------------------- |
| `Validator/` | the component contract, and the validator             |
| `Rule/`      | the rule contract, the base, and one class per rule   |
| `Constant/`  | the shared vocabulary                                 |
| `Throwable/` | the component's throwable contract and its exceptions |

There is no `Data/`, no `Provider/` and no adapter. A rule is not a service an
application swaps, so nothing configures this component and nothing binds a
default.

### `Rule/` groups by what a rule judges

| Directory        | Holds                                          |
| ---------------- | ---------------------------------------------- |
| `Rule/Abstract/` | the behavior every rule shares                 |
| `Rule/Contract/` | the contract every rule implements             |
| `Rule/Is/`       | the rules that answer a question about a value |
| `Rule/String/`   | the rules for text                             |
| `Rule/Int/`      | the rules for a number                         |

A group for a kind of value holds the rules that only apply to it, so a reader
looking for a rule about text looks in one place.

**A rule that reaches another component gets its own group**, named for that
component. A rule that checks a record exists reads through the component that
stores records, so the dependency runs from this component to that one.

### Order

| In                  | The order is                                          |
| ------------------- | ----------------------------------------------------- |
| a rule's operations | `getSubject`, `isValid`, `validate`                   |
| the validator's     | `setRules`, the check, then the error readers         |
| the rule groups     | the abstract and the contract, then the kinds by name |

---

## Using it

### Validate at the boundary, once

Validate where untrusted data enters, and let everything past that point hold a
value already checked. A rule applied in two places is a rule that will disagree
with itself.

### Prefer a struct over calling the validator directly

A protocol struct declares its fields and the rules each satisfies, so the
boundary is declarative and the validator runs underneath
([`HTTP.md`](../http/HTTP.md)). Reach for the validator directly only where there is no
struct to declare.

### Collect, then report

Run every rule and report every failure. Stopping at the first makes a person
submit a form once per mistake.

### Write a rule as a class

A new check becomes a rule class implementing the contract. That makes it
testable on its own, discoverable by name, and reusable — none of which a
condition written inline at a call site is.

---

## Permitted variation

| Variation        | Reason                                    |
| ---------------- | ----------------------------------------- |
| which rules ship | a language's own formats and types differ |

The two contracts, their operations and the collect-then-report behavior do not
vary.

---

## A rule is named for its check, and grouped by what it judges

**A rule's name says what it checks**, so the rule that asks whether a value is an
email address is `Email`. The name reads as the check at the call site.

**A rule's group says what kind of value it judges.** A rule about text sits with
the text rules, whatever its name begins with. `Rule/Is/` holds only the rules
that apply to a value of any kind.

So `Email` sits in the text group, because the value it judges is text.
