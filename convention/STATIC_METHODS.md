# Static Methods — Cross-Language Design

## The Rules

**A contract declares no static method, in any port.** Java, Kotlin, TypeScript and Go
have no interface that can require one.

**No port calls a static method on a variable class, PHP included.** Where the framework
creates an object from a class that it holds in a variable, the application defines that
class in the container, and the framework asks the container. The categories below give
the replacement for metadata and for a behavior.

```php
// Wrong — the contract requires a static method, and the framework calls it on $class.
interface EntityContract
{
    public static function fromValue(mixed $value): static;
}

$entity = $class::fromValue($raw);
```

```php
// Right — the application defined $class in a service provider.
$entity = $container->getService($class, ['raw' => $raw]);
```

A call that a class makes on itself is not a call on a variable class, so this document
permits it. PHP writes it `static::`. In a static method, Python writes it `cls`, and
TypeScript writes it `this` ([`EXTENSIBILITY.md`](EXTENSIBILITY.md#the-form-in-each-port)).

An instance method can make the same call on its own class.

A class keeps its own named constructors. A named constructor returns its own type, and
the caller names the class. `StringT::fromValue($value)` ports to every language.

---

## What a Data Object Holds

A data object holds data and the behavior of its own state. A message, a model,
an entity, a type, and a config are all data objects.

A data object does not hold a static method. A static method describes the type,
not the state, so it belongs to another class. Three rules place it:

- A **factory** takes construction, such as the conversion of a raw value.
- A **support class** takes a calculation or a rendering.
- An **enum** is exempt. Every language gives an enum static members of its own
  (PHP `from`, `cases`), and a method on an enum case reads that case. The
  contract of an enum or a struct declares instance methods only, and the caller calls
  them on a case or a field.

One static method stays on the data object: a named constructor that returns its
own type. `Header::fromValue()` returns a `Header`, so `Header` keeps it. The
rule removes a static method that returns something else — a field name, a table
name, a format, or a validation result.

```php
// Wrong — the trait puts a rendering on the entity, and it returns a string.
trait Dateable
{
    public static function getFormattedDate(): string
    {
        return DateFactory::getFormattedDate(static::getDateFormat());
    }
}
```

```php
// Right — the factory renders the date. The entity does not repeat the factory.
$date = DateFactory::getFormattedDate(DateFormat::DEFAULT);
```

```php
// Right — the named constructor returns its own type, so the type keeps it.
class SlugT extends Type implements SlugContract
{
    public static function fromValue(mixed $value): static
    {
        return new static(SlugFactory::fromMixed($value));
    }
}
```

The return type is `static`, so a subclass gets its own type back. The body
delegates the conversion to the `*Factory` for the type.

The rule reaches every segment that puts a static method on a data object. An
`Abstract\` base holds a default, and a `Trait\` trait mixes the method in. Each one
obeys the rule.

Static metadata is the hard case. A method such as `getTableName` describes the
type and carries no instance state. The Static Metadata section below records
the replacement: a metadata registry that the developer fills in a service
provider, keyed by class token.

Warning: the named constructor stays on the class and never on its contract. Each
category below gives the replacement for one kind of call on a variable class.

---

## Categories of Static PHP Patterns

### 1. Construction Through a Variable Class

PHP pattern:

```php
// $type holds a class name. Java, Kotlin and Go cannot make this call.
$instance = $type::fromValue($raw);
```

The framework holds the class in a variable, and it must create an instance of
that class. The cross-language solution is **container-registered factories**:
the developer explicitly registers a callable that creates the type, and the
framework calls it.

A direct call such as `StringT::fromValue($raw)` is not this pattern. The caller
names the class, so every language can write it.

```java
// Registered in a service provider
container.bind(MyEntity.class, (c, args) -> new MyEntity(args.get("raw")));

// Framework resolves via container — no reflection, no convention
MyEntity entity = container.getService(MyEntity.class, Map.of("raw", raw));
```

The developer owns the creation logic. If no factory is registered, the
container throws a resolution error — explicit failure, not silent fallback.

#### Who holds the container

The factory answers **how** the type is built. It leaves open **where the
container is**, and that question has one answer: **a data object never holds the
container.** A data object holds data and the behavior of its own state, so a
route parameter that declares a cast cannot resolve it.

So the container lives with the **actor that needs the resolved value**, and each
protocol names that actor:

| Protocol | Declares the cast        | Resolves it |
| -------- | ------------------------ | ----------- |
| Cli      | an argument or an option | the caster  |
| Http     | a route parameter        | the matcher |

A **caster** takes the declaration and returns its values, cast. It holds the
container. It exists so that the declaration does not have to.

A protocol that already has a class resolving the value puts the container
there instead. Http resolves in the matcher, so Http adds no caster.

Two rules follow:

- **Resolve the cast with `getService`, never `get`.** `get` tries the singleton
  path first, and it passes no arguments there. A singleton under that id comes
  back as it was built, and the value is discarded. `getService` passes the value
  and builds each time ([`CONTAINER.md`](../projects/valkyrja/container/CONTAINER.md)).
- **The registered factory returns the type contract.** The caller asks the built
  object for its value, so a factory that returns anything else cannot be used. A
  port that detects this names the cast and the binding key in the error, because
  neither is recoverable from the failure itself.

```java
// Wrong — get tries the singleton path first and passes it no arguments, so a
// singleton under this id comes back as it was built and the value is dropped.
TypeContract type = container.get(cast.getType(), Map.of(VALUE, raw));
```

```java
// Right — getService passes the value and builds for this call.
TypeContract type = container.getService(cast.getType(), Map.of(VALUE, raw));
```

### 2. Static Metadata (`getTable`, `getPrimaryKey`, etc.)

PHP pattern:

```php
// $class holds a class name.
$table = $class::getTable();
$key   = $class::getPrimaryKey();
```

These return read-only metadata that describes the type — table names, primary
keys, column mappings, and similar. They carry no instance state and are
consulted by the framework at query-build time.

The cross-language solution is an **entity metadata registry** — a map of class
token to metadata object. The developer fills it in a service provider, and the
framework reads the metadata by the class:

```php
// The developer registers the metadata of each entity.
$container->setSingleton(
    EntityMetadataRegistryContract::class,
    new EntityMetadataRegistry()->withEntity(Post::class, $metadata),
);
```

The [Orm README](../projects/mimir/orm/README.md) shows the whole provider. Nothing is
inferred by convention.

### 3. A Behavior

PHP pattern:

```php
// $class holds a class name.
$class::validate($request);
```

The framework holds a class in a variable and calls an operation on it. The framework
resolves an instance from the container instead, and calls the operation through its
contract. The developer registers the class in a service provider, and the container
throws for a class with no binding:

```php
$container->getSingleton($class)->validate($request);
```

```java
container.getSingleton(validatorClass).validate(request);
```

---

## Why Not Annotations / Decorators?

Annotations (`@Entity(table = "users")` in Java, `@entity` in Python, struct tags
in Go) can express static metadata compactly. However, they do not generalize
cleanly across every language, and they push metadata discovery into the
framework's reflection layer — the same magic the registry approach avoids.

The registry approach is consistent across every port: the developer writes a
service provider. No reflection, no annotation scanning, no per-language metadata API.

Annotations and decorators remain available for ergonomic sugar in language-
specific implementations, but the canonical registration path is always the
registry.

---

## Summary

| PHP pattern                 | Cross-language equivalent                                   |
| --------------------------- | ----------------------------------------------------------- |
| `$class::fromValue($value)` | Container-registered factory                                |
| `$class::getTable()`        | Entity metadata registry keyed by class token               |
| `$class::getX()` generally  | Registry lookup via container, keyed by class token         |
| `$class::doX()`, a behavior | An instance from the container, called through its contract |

The rule: **no contract declares a static method, no port calls one on a variable class,
and every port uses an explicit registration**. The developer declares how the framework
finds or creates the value; the framework never guesses.

Each row holds `$class`, not a class name. `StringT::fromValue($value)` names the
class, so it needs no registration and it stays.
