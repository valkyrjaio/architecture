# Contracts

Valkyrja uses contracts to define the shape that every implementation must satisfy. This document says what a contract is,
what it is named, and how the languages differ.

---

## What a Contract Is

A contract defines:

- The methods a class must implement
- The parameter types and return types of those methods
- The intent and the behavior expected (the contract documents them, and the type system does not enforce them)

Contracts are never instantiated directly. Implementations satisfy the contract. The framework and the application code
depend on the contract, and never on the implementation.

**A contract never holds an implementation**, also where the language permits one. So an implementer inherits no behavior
that it did not choose. The implementation that Valkyrja ships shows how it can be done. Shared behavior goes in an
abstract base, and an implementer chooses whether to extend it.

The rule also holds for a new method on a contract. The new method breaks each implementation, so the change takes the `!`
marker ([`COMMIT_CONVENTION.md`](COMMIT_CONVENTION.md)).

A contract declares no static method, in any port ([`STATIC_METHODS.md`](STATIC_METHODS.md#the-rules)).

---

## How a language checks a contract

Most languages check a contract by its name: a class states which contracts it implements. These are the exceptions:

- **Go and TypeScript check a contract by its shape.** A type satisfies a contract when it has each member of the
  contract, and it does not have to name the contract.
- **TypeScript has no contract at run time.** The compiler removes each interface, so `instanceof` cannot name a
  contract, and a container key cannot be a contract. A type guard tests for a member of the contract instead.
- **Go has no abstract class.** A struct embeds another struct to share an implementation.

|                | Contract                  | Checked by | A missing method fails                                        | Shared implementation | Test at run time | Reflection                                                  |
| -------------- | ------------------------- | ---------- | ------------------------------------------------------------- | --------------------- | ---------------- | ----------------------------------------------------------- |
| **PHP**        | `interface`               | name       | when the class loads                                          | `abstract class`      | `instanceof`     | `ReflectionClass`                                           |
| **Java**       | `interface`               | name       | at compile time                                               | `abstract class`      | `instanceof`     | `java.lang.reflect`                                         |
| **Kotlin**     | `interface`               | name       | at compile time                                               | `abstract class`      | `is`             | as in Java, because both run on the JVM                     |
| **Go**         | `interface`               | shape      | at compile time, where the code uses the type as the contract | embedded struct       | a type assertion | the `reflect` package, with no lookup of a type by its name |
| **Python**     | `ABC` + `@abstractmethod` | name       | at construction, except in an exception class                 | `ABC`                 | `isinstance()`   | `__mro__` and `inspect`                                     |
| **TypeScript** | `interface`               | shape      | at compile time                                               | `abstract class`      | a type guard     | none, because no contract exists at run time                |

A type can satisfy more than one contract in every language.

The section "Contracts" of each language document has the form and an example: [PHP](../language/php/README.md),
[Java](../language/java/README.md), [Go](../language/go/README.md), [Python](../language/python/README.md) and
[TypeScript](../language/typescript/README.md). A contract of Kotlin has the form of Java, and
[the Kotlin guide](../language/kotlin/CONVENTIONS.md) states the differences.

---

## Naming Convention

All Valkyrja contracts have the `*Contract` suffix in every language:

```
StreamContract
ContainerContract
RouterContract
HttpRouteProviderContract
ServiceProviderContract
ComponentProviderContract
ApplicationContract
```

This applies in every port. The suffix is the signal to any developer that this type is a contract — never instantiated,
always implemented.

[`STRUCTURE.md`](STRUCTURE.md#which-class-has-a-contract) says which class has a contract.
[`CONTRACT_PROTO.md`](CONTRACT_PROTO.md) says where each contract lives, and how its shape is defined.
