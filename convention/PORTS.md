# Valkyrja Ports

## Overview

This table owns the list of the ports and their status. Another document points here, and it does
not copy the table. The order is the priority, which comes from developer audience size, architectural fit, and the
framework's cross-language consistency goals.

| #   | Port                     | Status      | Why                                                          |
| --- | ------------------------ | ----------- | ------------------------------------------------------------ |
| 1   | **PHP**                  | Production  | The original, and the most complete port                     |
| 2   | **Java**                 | In progress | Enterprise market                                            |
| 3   | **Go**                   | In progress | Cloud-native sweet spot                                      |
| 4   | **Python**               | Skeleton    | Large developer audience, clear differentiation from FastAPI |
| 5   | **TypeScript / Node.js** | In progress | Backend framework, explicit registration model               |
| 6   | **Kotlin**               | Planned     | Maps 1:1 from the Java port                                  |

- **Production** — an application can depend on the port.
- **In progress** — the port has framework components, and it does not have all of them.
- **Skeleton** — the repositories and their checks exist, and the port has no framework component.
- **Planned** — the port has no repository.

The first five ports shaped the architecture, and the rest of this document compares those five.
Kotlin builds on the Java port.

Future ports (lower priority, some nearly free from earlier work):

- **Scala** — JVM overlap with Java/Kotlin
- **Rust** — performance-critical niche, when the time is right
- **Ruby** — existing community, lower growth trajectory

---

## A design must be expressible in every language

A solution that depends on a feature only one language has is not a design. It is
that language's habit.

The most complete port is where this breaks first. Its shape reads as the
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

## PHP

**Key characteristics:**

- `::class` provides compile-time verified FQN string constants
- Attributes (`#[...]`) supported since PHP 8.0
- Interpreted — no compile step, cache is optional
- FrankenPHP and OpenSwoole/Swoole enable true worker mode
- CGI mode with pre-built cache is the original and primary deployment model

**Language-specific notes:**

- All exception roots available natively (`\Throwable`, `\RuntimeException`, `\InvalidArgumentException`)
- Reflection via `ReflectionClass::getFileName()` resolves class name to source file
- nikic/php-parser provides full AST for the build tool
- `::class` used for container bindings — compiler-verified, not a raw string
- Closure-based handlers only — the framework calls no method through reflection

**Worker mode:** FrankenPHP (Go runtime underneath), OpenSwoole/Swoole (coroutine-based C extension), RoadRunner

---

## Java

**Key characteristics:**

- `.class` provides compile-time verified type tokens (`Class<T>`)
- Annotations (`@...`) native, processed at compile time via annotation processor
- Compiled — JVM, Project Loom virtual threads for concurrency
- Lambda/serverless cold start is a known pain point — cache data files critical
- JavaPoet used for code generation in annotation processor

**Language-specific notes:**

- `IllegalArgumentException` replaces `InvalidArgumentException` as the language root — Valkyrja names
  `ValkyrjaInvalidArgumentException` for cross-port parity, extending `IllegalArgumentException` under the hood
- All Valkyrja exceptions extend `RuntimeException` (unchecked) — no `throws` declarations needed
- Trees API in annotation processor can extract lambda source text from AST at compile time
- Spotless flags same-named exceptions across packages — `ComponentName*` prefix resolves this
- Kotlin maps 1:1 — identical roots, all exceptions unchecked by default

**Worker mode:** JVM stays warm, Project Loom virtual threads, no FrankenPHP equivalent needed

**Build toolchain:** Spotless, ArchUnit, ErrorProne + NullAway, JUnit 5

**Package namespace:** `io.valkyrja`

**Build tool:** Gradle for internal tooling

---

## Go

**Key characteristics:**

- No class hierarchy — errors implement the `error` interface
- No annotations or decorators of any kind
- Compiled to a single static binary — startup is near-instant
- Goroutines provide native concurrency — no worker mode complexity
- Explicit over implicit is a core Go philosophy

**Language-specific notes:**

- `ValkyrjaThrowable` is an unexported interface implementing `error`
- `ValkyrjaRuntimeException` and `ValkyrjaInvalidArgumentException` are exported structs implementing `error`
- "Abstract" enforcement via unexported embedded fields — outside packages cannot construct component categoricals
  directly, must use provided constructors
- No `.class` / `::class` equivalent — string constants used for container bindings
- No annotations — explicit route registration only, no annotated class scanning
- `errors.As` / `errors.Is` are the idiomatic catch boundaries
- Result pattern native — `(T, error)` return is idiomatic Go
- `go/analysis` AST tooling used by the build tool for cache data file generation

**Worker mode:** Go binary stays running, goroutines handle concurrency natively — single bootstrap always

**Port order:** see the dependency tiers in [`PORT_PARITY.md`](PORT_PARITY.md)

---

## Python

**Key characteristics:**

- Interpreted — no compile step, cache optional exactly like PHP
- Decorators are executable at import time, so a decorator must be metadata only and never self-register
- **Minimum version: Python 3.14** — lazy imports used natively, no older version support
- GIL limits true thread parallelism — ASGI async is the idiomatic concurrency model
- Python 3.14 lazy imports resolve the eager import cold start problem at the language level
- String constants for binding keys — same as Go and TypeScript, sindri generates constants files
- No existing Python framework achieves lazy provider loading at the container level — Valkyrja is first
- For Lambda workloads where cold starts remain a concern, switch to the Go or TypeScript port
- `inspect.getfile()` resolves class to source file — equivalent of PHP's `ReflectionClass::getFileName()`

**Language-specific notes:**

- `BaseException` is the Throwable equivalent
- `RuntimeError` is the RuntimeException equivalent
- `ValueError` is the closest to `InvalidArgumentException` — `ValkyrjaInvalidArgumentException` extends `ValueError`
  for language-level catchability while preserving cross-port parity name
- Abstract classes via ABC — `abstract class` raises `TypeError` on direct instantiation
- No checked exceptions — convention and ABC enforce the hierarchy
- `class_(cls)` helper (note: `class` is a reserved word) constructs FQN from `__module__.__qualname__`
- A decorator attaches metadata at import time; registration stays with the provider, never the decorator
- `ast` module provides full AST for the build tool

**Deployment models:**

- CGI mode: cache optional, works without it, build tool generates cache for production
- ASGI worker (Uvicorn/Hypercorn): bootstrapped once per process, cache largely irrelevant
- Gunicorn + Uvicorn workers: multi-process, each bootstrapped once
- Granian (Rust-based): newer option, true multi-threaded workers via Rust runtime

**Valkyrja differentiation from FastAPI:**

- FastAPI re-resolves dependencies per request by default — Valkyrja pre-resolves at bootstrap
- FastAPI has no disk cache of compiled routes — Valkyrja caches to disk, skipping bootstrap on cache hit
- FastAPI assumes long-lived workers — Valkyrja supports both CGI and worker equally
- Serverless/lambda cold start is where Valkyrja's cache approach has the clearest edge

---

## TypeScript / Node.js

**Key characteristics:**

- Compiled via `tsc` but type information is erased at runtime
- Routing decorators are supported, alongside explicit registration
- `Function.prototype.toString()` unreliable after any build step
- TypeScript compiler API provides full AST and type information pre-compile
- Node.js worker model — single bootstrap, routes in memory

**Language-specific notes:**

- Single root: `Error` — all three exception branches (Throwable, RuntimeException, InvalidArgumentException) extend
  `Error`
- `abstract class` prevents instantiation at compile time — same guarantee as other ports, different mechanism
- No typed throws on function signatures — hierarchy is enforced structurally, not by the compiler
- Result pattern available as additive opt-in layer (`tryMake<T>` style) — not required
- String constants required for container bindings — no `.class` / `::class` equivalent
- TypeScript compiler API used by build tool for pre-compile AST extraction and cache data file generation
- Both explicit route registration and decorator scanning, through `getControllerClasses()`

**Worker mode:** Node.js stays running, single bootstrap, routes in memory permanently

**Frontend note:** Core container and DI designed to be isomorphic (runnable in both Node and browser) — opens door to
frontend use without requiring it. Positioning stays: backend framework that happens to work anywhere TypeScript runs.

---

## Language Comparison Summary

|              | Concurrency               | Annotations              | `class` ref     | Works without cache | Worker mode |
| ------------ | ------------------------- | ------------------------ | --------------- | ------------------- | ----------- |
| PHP          | FPM / FrankenPHP / Swoole | ✅ Attributes            | ✅ `::class`    | ✅ always           | ✅ yes      |
| Java         | Virtual threads (Loom)    | ✅ Annotations           | ✅ `.class`     | ✅ always           | ✅ yes      |
| Go           | Goroutines (native)       | ❌ none                  | ❌ string const | ✅ always           | ✅ always   |
| Python 3.14+ | asyncio / ASGI            | ✅ Decorators (metadata) | string const    | ✅ always           | ✅ yes      |
| TypeScript   | Node.js event loop        | ✅ decorators            | ✅ instances    | ✅ always           | ✅ yes      |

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
| Go         | `os.Args`             | `[program, ...args]`          | _CLI input not yet ported_ | —            |
| Python     | `sys.argv`            | `[script, ...args]`           | _CLI input not yet ported_ | —            |

Go and Python already lead their vector with a path, so when their CLI input lands they follow the
PHP row — caller at index 0, command name at index 1 — with no normalization needed.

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

## Discussion Summary

The port list was arrived at by evaluating developer audience size, architectural fit, and the framework's ability to
express its core concepts idiomatically in each language. The original list considered C#, Scala, Play, C++, and Ruby
alongside the five chosen.

C++ was dropped — no meaningful web framework audience. Play was identified as a Scala/Java framework, not a language.
C# and Kotlin were retained as future ports (C# for enterprise/Azure, Kotlin nearly free from Java). Rust and Ruby were
acknowledged as valid but lower priority.

The key insight driving the final list: Go and Java are being developed concurrently with Java taking priority given
further progress. Python was chosen over C# primarily due to audience size and a clear architectural differentiation
story against FastAPI — Valkyrja's compile-once cached bootstrap model offers something FastAPI explicitly doesn't.
TypeScript was identified as missing from the original list and added due to the prevalence of Vue.js and React.js
ecosystems and NestJS being the closest philosophical equivalent.

The cross-port legibility goal — that a developer familiar with one Valkyrja port can immediately read another — was
established as a north star that guides every language-specific architectural decision.

---

## Why These Five Languages Are the Right Architectural Foundation

The five chosen languages are not arbitrary. Together they represent the full spectrum of paradigms any future port
could encounter. Every architectural decision made for these five has already been stress-tested against the hardest
cases each paradigm presents.

**PHP** — dynamic, interpreted, autoloaded. The origin, and the most complete port. Establishes the baseline patterns
everything else maps from. If a decision works cleanly in PHP it is a valid framework pattern.

**Java** — strictly compiled, JVM, annotation processor, generics, checked exceptions. The enterprise end of the
spectrum. Forces the framework to work in a fully static type system with no runtime dynamism. If a decision works in
Java it works in any compiled statically-typed language.

**Go** — compiled but opinionated, no classes, no annotations, no inheritance, interface-implicit. Forces the framework
to work without any of the OOP assumptions PHP and Java share. The most structurally different of the five — if a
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

### Future Ports Are Already Solved

Because the five ports cover every paradigm combination, any future language port maps onto patterns already designed
and documented:

| Future port | Maps onto                                                                                                                     |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **Kotlin**  | Java — identical JVM, all exceptions unchecked by default, annotation processor available                                     |
| **C#**      | Java + TypeScript hybrid — compiled, static types, attributes like Java, nullable reference types like TypeScript strict mode |
| **Swift**   | Go + TypeScript — compiled binary, no JVM, protocol-oriented (like Go interfaces), type erasure in generics                   |
| **Rust**    | Go — compiled binary, no classes, trait-based (like Go interfaces), explicit over implicit. Add ownership semantics on top    |
| **Ruby**    | Python — dynamic, interpreted, open classes. Module system differs but provider/handler patterns map directly                 |
| **Scala**   | Java — JVM, same annotation processor, functional additions are additive not structural                                       |
| **Dart**    | TypeScript — compiled, type erasure optional, async/await, null safety                                                        |

No future port requires a new architectural discovery. The decisions are made. The patterns exist. Implementation is a
mapping exercise, not a design exercise.

### Why This Was Done Now

All architectural decisions were made with all five ports in mind before any port reached mass adoption. This is
deliberate — a multi-language reorg after adoption would require coordinated breaking changes across all five language
implementations simultaneously, effectively making reorg impossible. The diversity of the five languages is what makes
the architecture robust: a decision that survives the constraints of Go, Python, and TypeScript simultaneously is a
decision that will survive any future language's constraints.
