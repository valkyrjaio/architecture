# METHOD_NAMING.md — method name prefixes

The convention for naming a method. It applies in every Valkyrja port.

A reader of a method name must be able to answer two questions without opening the
method:

1. **What does the method do?**
2. **Does the caller's own value change?**

The prefix answers both. This document defines each prefix. "Method names" in
`language/<name>/CONVENTIONS.md` gives the spelling in that language.

---

## 1. The conventions

### Validation

A validation method examines a value and reports the result. It never changes the value.

| Prefix                  | The method does                       | On failure          |
| ----------------------- | ------------------------------------- | ------------------- |
| `validate{Something}`   | Makes sure the value **is** valid     | Reports the failure |
| `invalidate{Something}` | Makes sure the value **is not** valid | Reports the failure |
| `isValid{Something}`    | Checks whether the value is valid     | Returns `false`     |

`isValid` returns a boolean. `validate` and `invalidate` report a failure the way the
language does it. They throw in every port except Go, which
[returns an `error`](#4-go-returns-an-error-it-does-not-throw).

**Warning: `invalidate` does not mean "make invalid".** In many codebases `invalidate`
clears a cache or expires a token. It does not do that here. It asserts that a value is
_not_ valid, and throws when the value is valid. Do not use the name for anything else.

### Transformation that returns a copy

A `get` method returns a new value. The argument is unchanged.

| Prefix                   | The method returns           |
| ------------------------ | ---------------------------- |
| `get{Something}`         | A modified copy of the value |
| `getFiltered{Something}` | A filtered copy of the value |
| `getParsed{Something}`   | A parsed copy of the value   |

### Transformation in place

These methods change the value the caller passed in. They return nothing.

| Prefix               | The method does        |
| -------------------- | ---------------------- |
| `modify{Something}`  | Modifies the value     |
| `filter{Something}`  | Filters the value      |
| `parse{Something}`   | Parses the value       |
| `process{Something}` | Processes a collection |

**The pattern is regular.** A bare verb changes the argument and returns nothing. The
same verb behind `get` returns a copy and leaves the argument alone. `parse` and
`getParsed` are the same operation with opposite effects on the caller's value.

Read [§2](#2-in-place-transformation-does-not-exist-in-every-language) before you use
this convention. It does not translate to every port.

### A function that is passed as a value

Name the function for its role. The rule covers the type of the function, a method that gets or sets it, and a property,
a parameter and a variable that holds it.

| Word        | The function                                                             |
| ----------- | ------------------------------------------------------------------------ |
| `factory`   | Returns a new object                                                     |
| `publisher` | Registers a service in the container, and returns nothing                |
| `handler`   | Does the work of a route, a listener or a question                       |
| `validator` | Checks a value, and returns whether it is valid                          |
| `callback`  | Has no narrower role, such as a function that a config names to run once |

A component can have a role of its own, and then it has a word of its own, such as `CancellationListener` of gRPC.

**Never write `callable` in a name.** Every function can be called, so the word tells the reader nothing. A language keeps
it where it is the name of a type.

```php
// Right: the name says that the call returns a new object.
public function bind(string $id, callable $factory): static;

// Wrong: the name says only that the argument can be called.
public function bind(string $id, callable $callable): static;
```

### State on the host

These four put a value into an object. The prefix says whether the host changes, and
whether the value replaces what the host holds.

| Prefix                 | The host            | The value the host held | Returns                                                        |
| ---------------------- | ------------------- | ----------------------- | -------------------------------------------------------------- |
| `set{Something}`       | **Is modified**     | Is replaced             | Nothing, the host itself for chaining, or whether it succeeded |
| `add{Something}`       | **Is modified**     | Stays                   | Nothing, the host itself for chaining, or whether it succeeded |
| `with{Something}`      | **Is not modified** | Is replaced in the copy | A **new** instance carrying the value                          |
| `withAdded{Something}` | **Is not modified** | Stays in the copy       | A **new** instance carrying both                               |

**A `set` method never adds, and an `add` method never clears.** After `setErrors`, the
host holds the errors of that call and no other. After `addErrors`, it holds the earlier
errors too.

**A method that takes one key or one item changes one entry.** Every other entry stays:

- `set` takes the key and the value, and it replaces that entry, such as
  `setVariable(name, value)`.
- `add` takes an item that holds its own key, such as `add(cookie)`. Where the collection
  holds one value for a key, the new item replaces the one with the same key. Where it holds
  a list, the item joins the list. `add` and `withAdded` take one key and its
  value only for such a list, for example `withAddedAttribute(name, value)`.

**A method that takes the whole collection applies the rule to the whole collection.**
`setVariables(variables)` leaves only the entries of that call. `addVariables(variables)` and
`withAdded(params)` keep every key that the map does not name. For a key that it names, they
replace the value where the key holds one value, and append where it holds a list.

`with` is the immutable form. It clones the host, sets the value on the clone, and
returns the clone. The original is untouched, so a caller that holds a reference to it
sees no change.

`withAdded` follows every rule of `with`. Only the earlier value differs.

---

## 2. In-place transformation does not exist in every language

**Warning: the in-place convention in [§1](#transformation-in-place) assumes the language
can change the caller's value.** Most languages can change a mutable object only, and
not a string, a number or a boolean:

| Language       | Can change the caller's value | How                                 |
| -------------- | ----------------------------- | ----------------------------------- |
| **PHP**        | a value of any type           | a parameter by reference, `&$value` |
| **Go**         | a value of any type           | a pointer parameter, `*T`           |
| **Java**       | a mutable object only         | changes the object                  |
| **Kotlin**     | a mutable object only         | changes the object                  |
| **Python**     | a mutable object only         | changes the object                  |
| **TypeScript** | a mutable object only         | changes the object                  |

**Use the in-place convention only when the language can honor it. Otherwise use the
`get` form, which every language can express.** A `parsePath` that receives an immutable
string changes nothing, and the caller finds out at run time.

---

## 3. The spelling in a port

A port keeps the prefix, and it writes the name in the case of its language. A port never
drops a prefix because the idiom of the language does, because the prefix carries
meaning: `getParsedPath` and `parsePath` are different operations.

| Language       | Case                     | `isValid`       | `getParsed`       | `with` returns           | In place                         |
| -------------- | ------------------------ | --------------- | ----------------- | ------------------------ | -------------------------------- |
| **PHP**        | camelCase                | `isValidPath`   | `getParsedPath`   | `static`                 | `parsePath(string &$path): void` |
| **Java**       | camelCase                | `isValidPath`   | `getParsedPath`   | the type of the contract | a mutable argument only          |
| **Kotlin**     | camelCase                | `isValidPath`   | `getParsedPath`   | the type of the contract | a mutable argument only          |
| **Python**     | snake_case               | `is_valid_path` | `get_parsed_path` | `Self`                   | a mutable argument only          |
| **TypeScript** | camelCase                | `isValidPath`   | `getParsedPath`   | `this`                   | a mutable argument only          |
| **Go**         | PascalCase when exported | `IsValidPath`   | `GetParsedPath`   | the type of the contract | `ParsePath(path *string) error`  |

### `with` returns the type of the host

`with` clones the host, so it must return the **type of the object it was called on**,
not the type that declares the method. A subclass that inherits `withPath` must get its
own type back. A port whose language has no such type returns the type that the contract
declares.

---

## 4. Go returns an error, it does not throw

Go has no exceptions, so a Go method that can fail returns an `error`, and its signature
does not match the other ports. The prefix and its meaning do not change
([`language/go/CONVENTIONS.md`](../language/go/CONVENTIONS.md#method-names)).

| Prefix                                   | Every other port             | Go                               |
| ---------------------------------------- | ---------------------------- | -------------------------------- |
| `validate{Something}`                    | returns nothing, or throws   | returns an `error`               |
| `invalidate{Something}`                  | returns nothing, or throws   | returns an `error`               |
| `isValid{Something}`                     | returns a boolean            | returns a boolean                |
| `getParsed{Something}`, when it can fail | returns the value, or throws | returns the value and an `error` |
| `parse{Something}`, when it can fail     | returns nothing, or throws   | returns an `error`               |

---

## 5. Examples

The parse pair — the bare verb changes the argument, the `get` form does not:

```php
// Wrong — the name says "get", so the caller does not expect $path to change.
public function getParsedPath(string &$path): void
```

```php
// Right — "parse" changes the argument; "getParsed" returns a copy.
public function parsePath(string &$path): void

public function getParsedPath(string $path): string
```

The `set` and `with` pair — one modifies the host, the other does not:

```php
// Wrong — the name says "with", so the caller does not expect $this to change.
public function withPath(string $path): static
{
    $this->path = $path;

    return $this;
}
```

```php
// Right — "with" clones; "set" modifies the host.
public function withPath(string $path): static
{
    $new = clone $this;

    $new->path = $path;

    return $new;
}

public function setPath(string $path): void
{
    $this->path = $path;
}
```

The `set` and `add` pair — one replaces, the other keeps what is there:

```php
// Wrong — the name says "set", so the caller does not expect the earlier errors to stay.
public function setErrors(string ...$errors): void
{
    $this->errors = [...$this->errors, ...$errors];
}
```

```php
// Right — "set" replaces; "add" keeps the earlier errors.
public function setErrors(string ...$errors): void
{
    $this->errors = $errors;
}

public function addErrors(string ...$errors): void
{
    $this->errors = [...$this->errors, ...$errors];
}
```

Validation — `validate` reports a failure, `isValid` returns a boolean:

```php
// Right — the prefix says which one the caller gets.
public function validatePath(string $path): void;   // throws HttpUriInvalidPathException

public function isValidPath(string $path): bool;    // returns false
```

---

## 6. What this document does not cover

Three naming rules live elsewhere. They govern a different axis and do not repeat here.

- **The class name, the segment, and the modifier** — the structure taxonomy in
  [`STRUCTURE.md`](STRUCTURE.md).
- **A static method on a data object** — a named constructor stays on its own type;
  anything else moves to a factory or a support class. See
  [`STATIC_METHODS.md`](STATIC_METHODS.md).
- **An exception name** — [`THROWABLES.md`](THROWABLES.md).

### An open question, recorded rather than decided

A second naming convention has a worked-through position and no decision. It
governs a method that retrieves one item:

| Prefix         | Returns                                             | When it cannot  |
| -------------- | --------------------------------------------------- | --------------- |
| `Create…`      | a new instance                                      | throws          |
| `Get…`         | an expected existing instance                       | throws          |
| `Retrieve…`    | an expected existing instance                       | throws          |
| `GetOrCreate…` | an existing instance, or a new one when none exists | throws          |
| `Find…`        | an existing instance                                | returns nothing |

A collection query is the exception. `Get…` for a collection always returns a
collection, empty when nothing matches, and never throws.

The reasoning is a caller who asks a phone system for an operator by name. When
the operator exists, the system transfers the call. When the operator does not,
the system throws, and the middleware for that route handles the case with the
context intact. An empty object instead continues as though nothing happened,
which loses the context and still makes the caller handle absence.

A second rule falls out of the same thinking: **allow null only on a parameter
that takes an object.** An array defaults to empty, a string to empty, a boolean
to false, and a number to zero.

**Neither rule is adopted**, because neither has been decided. The reasoning is
explicitly cross-language, because both rules exist to give parity between the ports, so the
decision belongs here rather than in one port. Do not rely on it until it is
decided, and do not apply it to new code in the meantime.
