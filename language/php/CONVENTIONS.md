# Conventions in the PHP port

The documents in [`convention/`](../../convention/) hold the rules that every port shares. This
document says how the PHP port writes them: where a file lives, what a method is named, how a step
stays open, and how each segment is spelled.

---

## Layout

The `project-template-php` repository is the source of truth for the structure of a repository, a file and a class.
Scaffold each new repository from it.

### Source and test roots

PSR-4 maps the namespaces. Each repository has one source root and one test root:

| Repository     | Source                                 | Tests                                       |
| -------------- | -------------------------------------- | ------------------------------------------- |
| framework      | `Valkyrja\` → `src/Valkyrja/`          | `Valkyrja\Tests\` → `tests/Tests/`          |
| `sindri`       | `Sindri\` → `src/Sindri/`              | `Sindri\Tests\` → `tests/Tests/`            |
| starter app    | `App\` → `app/src/App/`                | `App\Tests\` → `app/tests/Tests/`           |
| template       | `Valkyrja\Template\` → `src/Template/` | `Valkyrja\Template\Tests\` → `tests/Tests/` |
| CI-tool config | `Valkyrja\<Tool>\` → `src/<Tool>/`     | `Valkyrja\<Tool>\Tests\` → `tests/Tests/`   |

`<Tool>` is `Arkitect`, `CodeSniffer`, `Fixer`, `PhpStan`, `PhpUnit`, `Psalm` or `Rector`.

### Files and classes

- **The path of a class is `src/Valkyrja/<Module>/<SubComponent>/<Type>/<Class>.php`.** A contract
  lives in `Contract/` with the suffix `Contract`, and shared behavior lives in `Abstract/`.
- **The PHP version is `>=8.4.27`.** Every file starts with the license header and
  `declare(strict_types=1);`.
- **An override inherits its doc comment** with `@inheritDoc`, and `#[Override]` marks it.
- **A service class implements its contract, and it carries no registration code.** A service
  provider registers it. The framework constructs each service inline in the publisher
  ([`README.md`](README.md)).
- **A static `make(ContainerContract $container, array $arguments = []): static` factory is
  optional.** It is an alternative, and not a house rule.

### Unique provider names

A provider has the same name in every port, and the name is unique in the framework. The generated cache of PHP does not
need that, because it writes the full name of each provider.
[`PROVIDERS.md`](../../convention/PROVIDERS.md#the-forcing-function) gives the rule.

## Class references

Reference a class with `::class`. Never write the name of a class as a string
literal.

PHP resolves `::class` against the `use` statements of the file, so the name is
correct when the file compiles. A string literal is text. The IDE does not rename
it, PHPStan and Psalm do not check it, and PHPArkitect does not see the
dependency. A typo in a string survives every check in the gate and fails at run
time.

```php
// Wrong — a rename leaves this string behind, and no tool reports it.
$container->setSingleton('Valkyrja\Jwt\Contract\JwtContract', $container->getSingleton($default));
```

```php
// Right — the name resolves through the use statement above.
$container->setSingleton(JwtContract::class, $container->getSingleton($default));
```

The rule holds everywhere a class is named: a container binding key, a provider
list, a test data provider, and an `@var` or `@param` annotation.

A configuration format is the one exception, because NEON, YAML and JSON have no
`::class`. Warning: a class name in a config file drifts from the code without a
failure. Keep the authoritative list in PHP with `::class`, and assert that the
config matches it. `valkyrja/ci-phpstan` must do this: `Rules::getRules()` must
hold each rule as `::class`, `rules.neon` must register the same rules for
PHPStan, and a test must fail when the two disagree.

## Method names

[`METHOD_NAMING.md`](../../convention/METHOD_NAMING.md) defines the prefixes. A method name is camelCase.

- **The in-place form takes its argument by reference**, with `&`, so it can change a value of any type:

  ```php
  // Right — "parse" changes the argument; "getParsed" returns a copy.
  public function parsePath(string &$path): void

  public function getParsedPath(string $path): string
  ```

- **A `with` method returns `static`, and not `self`.** `self` is the class that declares the method, so a subclass loses
  its own type:

  ```php
  // Wrong — a subclass gets the declaring class back.
  public function withPath(string $path): self

  // Right — a subclass gets its own type back.
  public function withPath(string $path): static
  ```

- **Give the `@return static` tag on a templated contract a description.** Psalm needs the tag to infer the subtype. Rector
  deletes a plain `@return static` without a description, because its `RemoveUselessReturnTagRector` rule reads it as
  redundant. It keeps `@return static<T>`.
- **The stream of an HTTP message has no `getBytes` and no `writeBytes`.** A `string` holds any byte, so `getContents()` and `write()`
  keep every byte ([`HTTP.md`](../../projects/valkyrja/http/HTTP.md#the-stream)).

## Overridable steps

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md) says which class is open and which step an application replaces.

A step is a `protected` method, or a static method that the class calls with `static::`.
[Static methods](../../convention/EXTENSIBILITY.md#static-methods) says why `self::` is wrong, with an example.

## Structure taxonomy

**PHPArkitect** must enforce the shared taxonomy ([`STRUCTURE.md`](../../convention/STRUCTURE.md)).
The rules live in the `Rules` class of `valkyrja/ci-phparkitect`. Run them with
`composer phparkitect`.

A segment is a PascalCase part of the namespace, exactly as in `STRUCTURE.md`: `Contract\`,
`Provider\`, `Factory\`, `Constant\`, `Attribute\`, `Exception\`, `Throwable\`, `Abstract\`,
`Enum\`, `Trait\`, `Type\`, `Model\`, `Entity\`, `Security\`, `Cli\Command\`.

- **A base `*RuntimeException` or `*InvalidArgumentException` is `abstract`**, and it lives in
  `Abstract\`. A concrete exception is named `*Exception`, and it lives in `Exception\`.
- **An attribute carries `#[Attribute]`**, and it lives in `Attribute\`. No other class carries it.
- **A trait of the tests inverts the rule for the source.** In the tests, a trait lives in `Trait\`
  and is named `*Trait`. In the source, the name of a trait must not contain `Trait`.
