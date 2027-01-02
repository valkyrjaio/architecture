# EXTENSIBILITY.md — open classes and small steps

The **cross-language** convention for how a class stays open to a change. It
applies to the framework classes in every Valkyrja port, and to every
contributor, human or agent.

An application changes one behavior of a framework class by replacing one
method. It never copies the rest of the class to do that. Three rules make this
possible:

1. A concrete class is open to extension.
2. Each step that an application may want to change is its own overridable
   method.
3. A method [does one thing](#a-method-does-one-thing), so it is short and simple.

This document uses the keywords of PHP. [The form in each port](#the-form-in-each-port)
gives the spelling for every other language.

---

## A concrete class is open

Do not mark a concrete class `final`. These kinds are closed, and
[`STRUCTURE.md`](STRUCTURE.md) marks each one:

- an enum
- a constant holder
- a security class
- a test class and a test fixture

A type that the language can only write as closed is closed too, such as a Java
record or a Kotlin data class. An application replaces such a type with its own
implementation of the contract.

## Which steps become a method

A public method states the order of the steps. Each step is a `protected`
method. Give a step its own method when it does one of these:

- **It decides.** The step chooses a branch, a status, or a match.
- **It creates.** The step constructs an object that an application may want to
  replace, such as a default response.
- **It produces text or a format.** The step writes a message, a header, or a
  payload.
- **It calls the runtime or another system.** The step holds that one call and
  nothing else.
- **It handles one item of a loop.** The method that loops calls the step for
  each item.

Name a step with the prefixes in [`METHOD_NAMING.md`](METHOD_NAMING.md). Do not
add a step to the contract of the class. The contract holds what a caller needs,
and a step is for a subclass. Each language chooses its own steps,
except a step that a component document names
([`STRUCTURE.md`](STRUCTURE.md#what-architecture-defines-about-a-class)).

```php
// Wrong — a subclass that changes the text must write the request again.
class SlackNotifier implements NotifierContract
{
    public function notify(string $message): void
    {
        $body = new Stream();
        $body->write(json_encode(['text' => $message]));
        $body->rewind();

        $this->client->sendRequest(new Request($this->uri, RequestMethod::POST, $body));
    }
}
```

```php
// Right — each step is a method, and notify() states the order.
class SlackNotifier implements NotifierContract
{
    public function notify(string $message): void
    {
        $this->send($this->getBody($this->getText($message)));
    }

    protected function getText(string $message): string { /* … */ }

    protected function getBody(string $text): StreamContract { /* … */ }

    protected function send(StreamContract $body): void { /* … */ }
}
```

```php
// Right — the application replaces one step and keeps the others.
class OrdersNotifier extends SlackNotifier
{
    #[Override]
    protected function getText(string $message): string
    {
        return '[orders] ' . parent::getText($message);
    }
}
```

## A method does one thing

Write a method that does one thing. An application then replaces that one thing,
and it copies nothing else. When one method does two things, an override of the
first must also hold a copy of the second. That copy does not get a later fix of
the framework.

A method that calls the steps in order does one thing too: it states the order.

**Never put a loop inside a loop.** A method that loops passes each item to
another method, and that method does the work on the item. That method is a step,
so it is overridable wherever the language and the class permit it. When an item
holds a list of its own, the method for the item calls a method that loops over
that list. An application can then change the work on one item and keep each loop.

**A branch inside a loop follows the same rule.** A branch that does its own work
becomes a method. A branch that only skips an item or ends the loop can stay. When
its condition is a decision that an application may want to change, the condition
is a call to a step.

```php
// Wrong — to change one send, a subclass must copy both loops and the branch.
public function sendAll(array $messages): void
{
    foreach ($messages as $message) {
        if ($message->isUrgent()) {
            $this->client->call($message->getPhone(), $message->getText());

            continue;
        }

        foreach ($message->getRecipients() as $recipient) {
            $this->client->send($recipient, $message->getText());
        }
    }
}
```

```php
// Right — sendAll() loops, and send() handles one message.
public function sendAll(array $messages): void
{
    foreach ($messages as $message) {
        $this->send($message);
    }
}

protected function send(Message $message): void
{
    if ($message->isUrgent()) {
        $this->sendUrgent($message);

        return;
    }

    $this->sendToRecipients($message);
}
```

```php
// Right — the special case, the inner loop and its item each have a method.
protected function sendUrgent(Message $message): void
{
    $this->client->call($message->getPhone(), $message->getText());
}

protected function sendToRecipients(Message $message): void
{
    foreach ($message->getRecipients() as $recipient) {
        $this->sendToRecipient($recipient, $message);
    }
}

protected function sendToRecipient(string $recipient, Message $message): void { /* … */ }
```

A method can break this rule and stay under both [limits](#length-and-complexity),
so the review checks the rule.

## When `private` is right

`protected` is the default. `private` needs a reason, and only two reasons
count:

- **Another part of the class relies on a guarantee that an override can
  break.** A report that must always reach the terminal is one case.
- **The language needs it to prevent construction.** A Java constant holder has
  a private constructor for this reason.

"No subclass needs this today" is not a reason. State the guarantee in a comment
inside the method, so that the next editor does not open it.

```php
// Wrong — nothing breaks when a subclass changes the text.
private function getText(string $message): string
```

```php
// Right — the comment names the guarantee that an override can break.
private function getRecoveryText(Throwable $throwable): string
{
    // The caller writes this text unguarded, so this step must never throw.
    return $throwable->getMessage();
}
```

A `final` method follows the same rule.

## Properties

A dependency and a setting are `protected`, so that an overridden step can read
them. A property is `private` only when it records work in progress, or when it
holds a cache, and a wrong write breaks the class.

```php
class SlackNotifier implements NotifierContract
{
    public function __construct(
        // Right — an overridden step reads both.
        protected ClientContract $client,
        protected UriContract $uri,
    ) {
    }
}
```

A subclass changes a value through the constructor. It does not declare the
property again. Java then holds two fields, and the base class still reads its
own.

Warning: a step that a constructor calls must not read a property that the
subclass sets. In Java, Kotlin and TypeScript, the constructor of the base class
always runs before the subclass sets that property. In PHP and Python it runs
first too, unless the subclass sets the property before it calls the base
constructor.

## Static methods

A static step is overridable only in a language that dispatches a static call on
the class the caller named. PHP, TypeScript and Python can do this. Java, Kotlin
and Go cannot.

The call inside the class decides the result. `static::` reaches the override,
and `self::` never does.

```php
// Wrong — self:: calls the step of this class, so an override never runs.
public static function run(HttpConfigContract $config): void
{
    self::bootstrapThrowableHandler($app, $container);
}
```

```php
// Right — static:: calls the step of the class that the caller named.
public static function run(HttpConfigContract $config): void
{
    static::bootstrapThrowableHandler($app, $container);
}
```

An entry point holds its boot in steps. The steps are static in PHP, TypeScript
and Python. In Java, Kotlin and Go they are instance methods, so an application
constructs its own entry point and calls `run` on it. Each step is `public`,
because a runtime that cannot subclass the entry point calls the steps in order
itself. The
[Application README](../projects/valkyrja/application/README.md#extending-an-entry-point)
shows both routes.

[`STATIC_METHODS.md`](STATIC_METHODS.md) says which classes may hold a static
method.

---

## Length and complexity

| Measure               | Limit | What counts                                                 |
| --------------------- | ----- | ----------------------------------------------------------- |
| Length                | 25    | lines of code in the body, without blank lines and comments |
| Cyclomatic complexity | 10    | the method itself, plus one for each branch and each loop   |

The linter of the port decides what counts as a branch, because each linter
counts a different set of operators.

Each limit is a ceiling, and not the goal. Divide a method that is under both
limits too, when it does more than [one thing](#a-method-does-one-thing).

Divide a method that is over a limit into steps. Do not join two statements on
one line to pass the check.

One kind of method may be longer: a method that only returns a list, such as the
publishers of a service provider. It holds no step to override. Suppress the
rule on that method, and give the reason beside the suppression.

Configure the linter of the port to fail at each limit:

| Port       | Length                                                             | Complexity                                              |
| ---------- | ------------------------------------------------------------------ | ------------------------------------------------------- |
| PHP        | PHP CodeSniffer, `SlevomatCodingStandard.Functions.FunctionLength` | PHP CodeSniffer, `Generic.Metrics.CyclomaticComplexity` |
| Java       | Checkstyle, `MethodLength`                                         | Checkstyle, `CyclomaticComplexity`                      |
| Go         | golangci-lint, `funlen`                                            | golangci-lint, `cyclop`                                 |
| Python     | Ruff, `PLR0915`                                                    | Ruff, `C901`                                            |
| TypeScript | ESLint, `max-lines-per-function`                                   | ESLint, `complexity`                                    |
| Kotlin     | detekt, `LongMethod`                                               | detekt, `CyclomaticComplexMethod`                       |

Ruff and `funlen` cannot count only the lines of code. Ruff counts statements, so the limit in
Python is 25 statements. `funlen` counts blank lines too, so Go is stricter. The other
linters reach the limit with a setting of their own. "Limits on a method" in
`language/<name>/CI_TOOLS.md` gives the setting.

---

## The form in each port

| Port       | Overridable step               | Closed method                             | Overridable static step           |
| ---------- | ------------------------------ | ----------------------------------------- | --------------------------------- |
| PHP        | `protected`                    | `private`                                 | `static`, called with `static::`  |
| Java       | `protected`                    | `private`                                 | —                                 |
| Go         | a method of the steps contract | an unexported method                      | —                                 |
| Python     | one leading underscore         | two leading underscores                   | `@classmethod`, called with `cls` |
| TypeScript | `protected`                    | `private`                                 | `static`, called with `this`      |
| Kotlin     | `protected open`               | no `open`, `final override`, or `private` | —                                 |

These languages need more than another keyword:

- **Go has no inheritance.** A base struct reaches its steps through a
  [steps contract](../language/go/CONVENTIONS.md#overridable-steps), because the receiver of a
  base method is always the base.
- **Java and Kotlin have no overridable static method** ([Static methods](#static-methods)).
- **Python has no access modifier.** The number of leading underscores takes its place.
- **A Kotlin class and its methods are closed** until each one says `open`.
- **The access modifiers of TypeScript exist at compile time only.**

"Overridable steps" in `language/<name>/CONVENTIONS.md` has the detail and the examples.
