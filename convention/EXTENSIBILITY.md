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
3. A method does one step, so it is short and simple.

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

Name a step with the prefixes in [`METHOD_NAMING.md`](METHOD_NAMING.md). Do not
add a step to the contract of the class. The contract holds what a caller needs,
and a step is for a subclass.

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
[Application README](../component/application/README.md#extending-an-entry-point)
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

Each of these tools needs care:

- **PHP CodeSniffer** allows 20 lines by default. Set `maxLinesLength` to 25. It
  reports complexity as a warning up to `absoluteComplexity`, and the gate hides
  warnings. Set `complexity` and `absoluteComplexity` to 10.
- **Checkstyle** allows 150 lines by default, and it counts the line of each brace.
  Set `max` to 27. Set `countEmpty` to `false`, which leaves out each blank line, each
  line comment and each block comment. Its `CyclomaticComplexity` allows 10 by
  default.
- **ESLint** counts the signature and the closing brace. Set `max` to 27, and
  set `skipBlankLines` and `skipComments`. A signature on several lines makes the
  check stricter. Set `complexity` to 10, because its default is 20.
- **`funlen`** counts blank lines, so Go is stricter. Set `lines` to 25, and set
  `ignore-comments`.
- **Ruff** counts statements, not lines. Set `max-statements` to 25, and
  `max-complexity` to 10.
- **detekt** allows more by default. Set `allowedLines` to 25, and
  `allowedComplexity` to 10.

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

### Java

A static method in a subclass hides the static method of the base. A call inside
the base class still runs the method of the base. So a step that an application
replaces is never a static method. Mark each override `@Override`, because the
compiler then rejects a static method that only hides.

```java
// Wrong — OrdersNotifier.getText() hides this method, and send() never calls it.
protected static String getText(String message)
```

```java
// Right — an instance method, so the call reaches the override.
protected String getText(String message)
```

The steps of an entry point follow the same rule:

```java
// Right — run() is an instance method, so it reaches each step of OrdersApp.
new OrdersApp().run(new Config());
```

### Kotlin

A Kotlin class and its methods are closed until each one says `open`. Write
`open` on the class and on every step. A method marked `override` is the
exception: it stays open until it says `final`. A companion object holds no
overridable step.

```kotlin
// Right — the class and the step are both open.
open class SlackNotifier : NotifierContract {
    protected open fun getText(message: String): String = message
}
```

### TypeScript

`protected` and `private` exist at compile time only. A step calls another step
through `this`, in a static method too. A static method that the caller passes
as a bare reference loses `this`, so pass a closure instead.

```ts
// Wrong — run() loses its class, and its first step throws a TypeError.
process.nextTick(OrdersApp.run, config);
```

```ts
// Right — the closure keeps the class.
process.nextTick(() => OrdersApp.run(config));
```

### Python

Python has no access modifier. One leading underscore means `protected`, by
convention. Two leading underscores mean `private`. Python adds the name of the
class to that method, so an override in a class with another name never runs.

A static step is a `@classmethod`, because a `@staticmethod` receives no class.

```python
# Wrong — a subclass cannot replace this step.
def __get_text(self, message: str) -> str: ...
```

```python
# Right — self._get_text() reaches the override.
def _get_text(self, message: str) -> str: ...
```

### Go

Go has no inheritance. An outer struct embeds a base struct, and it can declare
a method with the same name. The base never calls that method, because its
receiver is always the base.

So a base struct reaches its steps through a **steps contract**:

- The steps contract is an interface that lists each step. Its name is
  `<Struct>StepsContract`, and it lives in the `contract` package.
- The base struct holds the steps contract in a field named `self`. The
  constructor sets `self` to the base struct.
- The base struct calls each step through `self`.
- `SetSelf` replaces `self`. The constructor of the outer struct calls it.

```go
// Right — the base calls each step through self, so an override runs.
type SlackNotifierStepsContract interface {
	GetText(message string) string
	Send(text string) error
}

func (n *SlackNotifier) Notify(message string) error {
	return n.self.Send(n.self.GetText(message))
}
```

```go
// Right — the outer struct installs itself, and it replaces one step.
type OrdersNotifier struct{ *SlackNotifier }

func NewOrdersNotifier(webhookURL string) *OrdersNotifier {
	notifier := &OrdersNotifier{NewSlackNotifier(webhookURL)}
	notifier.SetSelf(notifier)

	return notifier
}

func (n *OrdersNotifier) GetText(message string) string {
	return "[orders] " + n.SlackNotifier.GetText(message)
}
```

Warning: every step is exported. An outer struct in another package can declare
an unexported method with the same name, and Go ignores it without an error.

Warning: an outer struct that does not call `SetSelf` compiles, and its override
never runs. Test each override through the public method that uses the step.

Warning: call `SetSelf` in the constructor only. A later call is a data race
when goroutines share the struct.

Only a service and an entry point have a steps contract. A `with` method copies
the struct, and the copy still holds the `self` of the original. An application
replaces a data object with its own implementation of the contract.
