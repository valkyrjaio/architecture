# Valkyrja Ports

## Overview

This table owns the list of the ports. Another document points here, and it does
not copy the table. The order is the priority, which comes from developer audience size, architectural fit, and the
framework's cross-language consistency goals.

| #   | Port                     | Why                                                          |
| --- | ------------------------ | ------------------------------------------------------------ |
| 1   | **PHP**                  | The original                                                 |
| 2   | **Java**                 | Enterprise market                                            |
| 3   | **Go**                   | Cloud-native sweet spot                                      |
| 4   | **Python**               | Large developer audience, clear differentiation from FastAPI |
| 5   | **TypeScript / Node.js** | Backend framework, explicit registration model               |
| 6   | **Kotlin**               | Maps 1:1 from the Java port                                  |

The tables below leave out Kotlin where it has the same answer as Java, because Kotlin builds on the Java port.

---

## A design must be expressible in every language

A solution that depends on a feature only one language has is not a design. It is
that language's habit.

The first port to build a shape is where this breaks first. Its shape reads as the
architecture rather than as a dependency on its language, so the dependency goes
unnoticed until a second port cannot express it.

Before a shape is settled, state how each port expresses it. A shape that cannot
be stated for one of them is rejected, not ported.

Construction through a variable class is the worked example:
[`STATIC_METHODS.md`](STATIC_METHODS.md).

---

## Core Philosophy Across All Ports

Every port shares the same architectural identity:

- **Explicit architecture first** — no magic, no hidden wiring
- **Language idioms respected** — ports feel native, not translated
- **Cross-port legibility** — a Go developer and a PHP developer can read each other's Valkyrja code and understand the
  structure
- **Flexible deployment** — every port supports both CGI/lambda and worker modes without requiring the developer to
  architect differently

---

## Language Comparison Summary

Every port works without a cache, and every port can run on a persistent runtime. The languages differ here:

| Language       | Execution                           | Concurrency                                                   | Annotations                     | Binding key     | Persistent runtime                 |
| -------------- | ----------------------------------- | ------------------------------------------------------------- | ------------------------------- | --------------- | ---------------------------------- |
| **PHP**        | interpreted                         | one process for each request, or the coroutines of OpenSwoole | attributes                      | `::class`       | FrankenPHP, OpenSwoole, RoadRunner |
| **Java**       | compiled for the JVM                | virtual threads                                               | annotations                     | `.class`        | the JVM process                    |
| **Go**         | compiled to one binary              | goroutines                                                    | none                            | string constant | the process of the binary          |
| **Python**     | interpreted                         | `asyncio`. The GIL limits the threads                         | decorators, which run at import | string constant | an ASGI server                     |
| **TypeScript** | the types are erased before it runs | the event loop of Node.js                                     | decorators                      | string constant | the Node.js process                |

The `README.md` of each language directory gives the decisions of that port, with the reason for each one.

---

## CLI argv conventions

The one place the CLI input mapping legitimately differs per port. Each language's runtime hands
`InputFactory::fromGlobals` a differently shaped argument vector, so the index the command name is
read from — and whether a caller is spelled in the vector at all — is language-specific. The parsed
result is identical everywhere: a caller, a command name, positional arguments, and options.

| Language   | Runtime vector        | Vector shape                  | Caller                     | Command name |
| ---------- | --------------------- | ----------------------------- | -------------------------- | ------------ |
| PHP        | `$argv`               | `[script, ...args]`           | index 0 (the script path)  | index 1      |
| Java       | `main(String[] args)` | `[...args]`                   | app name (not in vector)   | index 0      |
| TypeScript | `process.argv`        | `[execPath, script, ...args]` | index 0 (after slicing)    | index 1      |
| Go         | `os.Args`             | `[program, ...args]`          | index 0 (the program path) | index 1      |
| Python     | `sys.argv`            | `[script, ...args]`           | index 0 (the script path)  | index 1      |

Go and Python lead their vector with a path, as PHP does, so they need no normalization.

Rules that follow from this:

- **Normalize to `[caller, ...args]` at the entry point, not in the factory.** Only Node deviates by
  leading with the interpreter path, so its CLI entry passes `process.argv.slice(1)`. Every other
  runtime's vector already has that shape. Java is the exception that cannot be normalized — its
  vector genuinely has no caller slot — so its factory reads the command name from index 0 and takes
  the caller from the configured application name.
- **Match options before the command-name slot.** A port whose command-name slot can hold a real
  user token (Java's index 0) must test `startsWith("-")` _first_, or an option spelled there is
  swallowed as the command name. Ports whose index 0 is always a path (PHP, Go, Python, and
  TypeScript after slicing) cannot reach that case, but ordering the checks the same way everywhere
  keeps the ports legible and immune to a future entry-point change.
- **Only the first positional slot can set the command name.** If an option occupies it, the default
  command name stands and a later bare token becomes a positional argument — never a late-binding
  command name.
- **Test with the runtime's real vector shape.** A unit test that hands the factory a synthetic
  PHP-shaped array will pass while the real entry point is off by one; assert through the entry
  point, or with a vector shaped exactly as the runtime produces it.

---

## Why These Languages Are the Right Architectural Foundation

The chosen languages are not arbitrary. Together they represent the full spectrum of paradigms any port can
encounter. Every architectural decision must hold for the hardest cases that each paradigm presents.

**PHP** — dynamic, interpreted, autoloaded. The origin. Establishes the baseline patterns
everything else maps from. If a decision works cleanly in PHP it is a valid framework pattern.

**Java** — strictly compiled, JVM, annotations, generics, checked exceptions. The enterprise end of the
spectrum. Forces the framework to work in a fully static type system with no runtime dynamism. If a decision works in
Java it works in any compiled statically-typed language.

**Go** — compiled but opinionated, no classes, no annotations, no inheritance, interface-implicit. Forces the framework
to work without any of the OOP assumptions PHP and Java share. The most structurally different of them — if a
decision survives Go it survives anything.

**Python** — dynamic like PHP but with completely different import semantics, no native interfaces, decorators instead
of annotations, eager imports, the lazy loading problem. Forces lazy loading discipline and the string constant
resolution into the architecture at the design level.

**TypeScript** — type erasure at runtime, interface-as-contract without runtime identity, compiled but the type system
disappears at execution. Forces the framework to work where static types are a development-time construct only.

### The Paradigm Coverage

| Paradigm characteristic               | Covered by                             |
| ------------------------------------- | -------------------------------------- |
| Dynamic typing                        | PHP, Python                            |
| Static typing, compiled               | Java, Go, TypeScript                   |
| Annotations / attributes / decorators | PHP, Java, Python, TypeScript          |
| No annotations at all                 | Go                                     |
| Runtime class identity                | PHP, Java, Python                      |
| No runtime class identity             | Go, TypeScript                         |
| Eager import system                   | Python                                 |
| Compiled binary, near-zero cold start | Go                                     |
| JVM / bytecode                        | Java                                   |
| Type erasure at runtime               | TypeScript                             |
| Native concurrency primitives         | Go (goroutines)                        |
| Async / event loop                    | Python (asyncio), TypeScript (Node.js) |

### How Another Language Maps onto Them

These ports cover every paradigm combination, so any other language maps onto one or more of them:

| Language   | Maps onto                                                                                                                     |
| ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Kotlin** | Java — identical JVM, all exceptions unchecked by default, the same annotations                                               |
| **C#**     | Java + TypeScript hybrid — compiled, static types, attributes like Java, nullable reference types like TypeScript strict mode |
| **Swift**  | Go + TypeScript — compiled binary, no JVM, protocol-oriented (like Go interfaces), type erasure in generics                   |
| **Rust**   | Go — compiled binary, no classes, trait-based (like Go interfaces), explicit over implicit. Add ownership semantics on top    |
| **Ruby**   | Python — dynamic, interpreted, open classes. Module system differs but provider/handler patterns map directly                 |
| **Scala**  | Java — JVM, same annotations, functional additions are additive not structural                                                |
| **Dart**   | TypeScript — compiled, type erasure optional, async/await, null safety                                                        |

No port requires a new architectural discovery. Implementation is a mapping exercise, not a design exercise.
