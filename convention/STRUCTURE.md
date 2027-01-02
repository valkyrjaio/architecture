# STRUCTURE.md — the structure taxonomy

The **cross-language** convention for the structure taxonomy. It applies in
every Valkyrja port, and to every contributor, human or agent.

A class's _kind_ is encoded three ways at once — its **name suffix**, the
**segment** (namespace/package/directory) it lives in, and its **modifier** —
and all three must agree. **The table below is the spec**, and each port's
architecture check enforces it in the gate. [`CI_TOOLS.md`](CI_TOOLS.md#summary-by-role)
and `language/<name>/CONVENTIONS.md` name the check. PHP segment spellings are
shown; **`language/<name>/CONVENTIONS.md` gives the per-language spelling** (case +
reserved-word handling + constructs a language lacks).

## The taxonomy

| Kind                                                   | Identified by                                          | Name                               | Segment                        | Modifier  |
| ------------------------------------------------------ | ------------------------------------------------------ | ---------------------------------- | ------------------------------ | --------- |
| Contract                                               | is an interface                                        | `*Contract`                        | `Contract\`                    | interface |
| Service provider                                       | implements `ServiceProviderContract`                   | `*ServiceProvider`                 | `Provider\`                    | —         |
| Component provider                                     | implements `ComponentProviderContract`                 | `*ComponentProvider`               | `Provider\`                    | —         |
| Route provider                                         | implements the route provider contract of its protocol | `*RouteProvider`                   | `Provider\`                    | —         |
| Listener provider                                      | implements `ListenerProviderContract`                  | `*ListenerProvider`                | `Provider\`                    | —         |
| Factory                                                | —                                                      | `*Factory`                         | `Factory\`                     | —         |
| Constant                                               | —                                                      | must **not** contain `Constant`    | `Constant\`                    | final     |
| Attribute / annotation                                 | has the attribute marker                               | —                                  | `Attribute\`                   | —         |
| CLI command                                            | —                                                      | `*Command`                         | `Cli\Command\`                 | —         |
| Security                                               | —                                                      | `*Security`                        | `Security\`                    | final     |
| Concrete exception                                     | implements Throwable                                   | `*Exception` (Go: `*Error`)        | `Exception\`                   | —         |
| Any throwable                                          | extends/implements Throwable                           | —                                  | `Throwable\`                   | —         |
| Base `*RuntimeException` / `*InvalidArgumentException` | —                                                      | as-is                              | `Abstract\`                    | abstract  |
| Type / Model / Entity                                  | extends the base                                       | —                                  | `Type\` / `Model\` / `Entity\` | —         |
| Abstract class                                         | is abstract                                            | must **not** contain `Abstract`    | `Abstract\`                    | abstract  |
| Enum                                                   | is an enum                                             | must **not** contain `Enum`        | `Enum\`                        | enum      |
| Trait                                                  | is a trait                                             | must **not** contain `Trait` (src) | `Trait\`                       | trait     |
| Test fixture                                           | reusable double in `Fixtures\`                         | `*Fixture`                         | `Fixtures\`                    | final     |

A dash in the Modifier column means that the class is open
([`EXTENSIBILITY.md`](EXTENSIBILITY.md)).

**Gleipnir has no segment for the kind.** In a component with a proto, a contract, an enum and a throwable of Gleipnir
live directly in their component or protocol subcomponent ([`CONTRACT_PROTO.md`](CONTRACT_PROTO.md)). The name and the
modifier of the table still apply.

## The relationships are bidirectional

Everything in `Contract\` must be an interface _and_ named `*Contract`;
everything in `Enum\` must be an enum; every final constant lives in
`Constant\`; and so on. For `Abstract`, `Enum`, `Trait`, and `Constant` the
_segment_ carries the meaning, so the **name must not repeat it** — an abstract
`Stream` is `Abstract\Stream`, never `AbstractStream`, and a holder of route
name constants is `Constant\RouteName`, never `Constant\RouteNameConstant`.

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

## What architecture defines about a class

**The test: would a person who moves from one language to another notice the difference?**
When the answer is yes, architecture defines it, and every language has it in the same way.

- **Defined:** the class, its public methods, what each method returns, and how it fails. The
  shared cases check the results ([`TEST_VECTORS.md`](TEST_VECTORS.md)).
- **Not defined:** the protected steps inside the class. Each language chooses its own
  [small steps](EXTENSIBILITY.md#which-steps-become-a-method). Otherwise each small refactor
  needs a change in architecture and in every language.
- **Defined after all:** a protected step that a component document names for an application to
  override, such as the rules of the response cache in
  [`HTTP.md`](../projects/valkyrja/http/HTTP.md). The boot steps of an entry are public, so they are
  defined too.

### Which class has a contract

**A class that does work has a contract only when an application can replace it.** The
application binds its own class under the contract in the container, or another contract returns
the class. The Orm manager returns its query builder factory in that way.

| Class                                                        | Contract | Why                                                                                            |
| ------------------------------------------------------------ | -------- | ---------------------------------------------------------------------------------------------- |
| A factory that is injected, or that another contract returns | yes      | an application replaces it, such as the response factory or the job factory                    |
| A factory of static methods                                  | no       | a caller names the class, and [a contract holds no static method](STATIC_METHODS.md#the-rules) |
| An entry                                                     | no       | nothing injects it, because it creates the container                                           |

[`APPLICATION.md`](../projects/valkyrja/application/APPLICATION.md#entry-points) defines the name of an
entry. The [Application README](../projects/valkyrja/application/README.md#extending-an-entry-point)
shows the boot steps that an application replaces. The list of servers that a language
supports goes in the `README.md` of that language. A shared document names a server only as an
example.

This test is for a class that does work. A data object, such as a message, a route or a config,
has a contract because other contracts take it or return it. A middleware, a provider and a
validation rule have one because an application writes its own.

**A class that serves the ecosystem of one language goes in the documents of that language**,
such as the factories for the PSR interfaces of PHP. This section permits such a class, and no
other language misses it.

Any other class that only one language has is a defect, until the document of its component
permits it
([`PORT_PARITY.md`](PORT_PARITY.md#the-defining-document-permits-a-variation-never-the-port)).

## The order of the methods

The `Order` table of the component document sets the order of the methods of a contract,
and every port follows it. Where that table does not name them, the table of the
operations in the same document sets the order.

A contract that extends another lists only its own methods. The inherited methods come
first in an implementation.

A class holds its methods in this order:

1. The constructor, then the destructor.
2. The static methods: `public`, then `protected`, then `private`.
3. The instance methods of the contract, in the order of the contract. A class with
   several contracts follows the order in which it names them.
4. The other `public` methods.
5. The `protected` methods.
6. The `private` methods.

An abstract method comes after each other method of the same visibility. The static
methods count apart from the instance methods. So an abstract `public` instance method
comes after group 4, also when the contract declares it.

These rules do not cover a test class.

```php
interface ReaderContract
{
    public function open(string $path): void;

    public function read(): string;
}

interface SeekableReaderContract extends ReaderContract
{
    public function seek(int $offset): void;
}
```

```php
// Wrong — the step comes before the methods of the contract, and read comes before open.
class SeekableReader implements SeekableReaderContract
{
    public function __construct(protected StreamContract $stream) {}

    protected function getLength(): int {}

    public function read(): string {}

    public function open(string $path): void {}

    public function seek(int $offset): void {}
}
```

```php
// Right — the constructor, the static method, the methods of the contract, the step.
class SeekableReader implements SeekableReaderContract
{
    public function __construct(protected StreamContract $stream) {}

    public static function fromPath(string $path): static {}

    public function open(string $path): void {}

    public function read(): string {}

    public function seek(int $offset): void {}

    protected function getLength(): int {}
}
```

**Each port applies the groups to its own kinds of method.** A step that is static in PHP
and an instance method in Java sits in the static group in PHP, and in the group of its
visibility in Java.

In Go, the `New…` function takes the place of the constructor, and each other function
that returns the type follows it. An embedded interface is the first line of the
contract that extends it. A step of a service is a method of the steps contract, and it
takes the place of a `protected` method ([`language/go/CONVENTIONS.md`](../language/go/CONVENTIONS.md#overridable-steps)). A
step of an entry point is `public`
([`EXTENSIBILITY.md`](EXTENSIBILITY.md#static-methods)). Each other exported method is
`public` too, and each unexported method is `private`.

[`COMPONENT_CONFIG.md`](COMPONENT_CONFIG.md#the-order-a-config-declares-its-properties)
sets the order of the properties of a config.

## Tests

Concrete test classes are `final`, live in `Unit\`/`Functional\`, and are named
`*Test`; reusable doubles live in `Fixtures\`, named `*Fixture`, never `*Test`.
A fixture that is itself an enum, trait, or contract keeps that type's naming
(`*Enum` / `*Trait` / `*Contract`) — the type rule supersedes the fixture
marker, just as the segment does for `Abstract`/`Enum`/`Trait` above.

## No author docblock

No class carries an `@author` docblock. The rule governs every class in every
segment, in `src` and in the tests alike.
