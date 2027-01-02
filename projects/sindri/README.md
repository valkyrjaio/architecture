# Sindri

The **cross-language** definition of `sindri`, the build tool that reads an
application's declarations and writes its data classes.

This document holds no code example. What the tool produces is in
[`DATA_CACHE.md`](../../convention/DATA_CACHE.md).

---

## What it is

Every port ships `sindri`, under that name, and **it is never a production
dependency.** It is installed for development and removed from
a deployed application.

The split is strict: **the framework has zero source-reading dependencies.** Every
parser, every syntax-tree walk and every code generator lives in `sindri`. A
framework repository that takes a parser dependency has broken the rule.

The framework therefore holds **no cache-generation command**. Generating is the
tool's job, and the framework never invokes it.

---

## What it does

| Job                       | Means                                                    |
| ------------------------- | -------------------------------------------------------- |
| generate the data classes | read the provider tree and write one class per component |
| list its own commands     | report what the tool can do                              |

It is a CLI application built on the framework's own Cli component, so its
commands are routes and its output follows [`CLI.md`](../valkyrja/cli/CLI.md).

---

## The config is the entry point

The tool takes one argument: the path to the application's config class. There is
**no tool configuration file** — no YAML, no JSON. Everything the tool needs is
already declared in the config, because the config already lists the component
providers the application registers.

So the tool and the framework read the **same declaration**. The framework walks
it at run time; the tool reads it statically. One source, two readers.

**Both walks register a provider each time the tree names it, and neither
dedupes.** A provider that two parents name registers under each parent, in the
order of the tree. Both walks fail on a cycle, and the framework throws
`ApplicationProviderCycleException` ([`APPLICATION.md`](../valkyrja/application/APPLICATION.md)).

A walk detects a cycle from the providers on the current path from the config to
the provider it walks. It compares providers by class, not by instance, because
the framework's provider list constructs a new instance each time it runs, and
the tool reads a class name. A walk that dedupes,
or that does not throw for a cycle, makes the cached and uncached paths disagree.
That is a defect in the port, not a difference to preserve.

---

## How it reads

The tool **reads** a declaration. It never runs one.

It resolves the config class to a file, parses that file into a syntax tree, and
reads the return value of each provider list method. It then resolves each
provider named there to its own file and repeats, depth first, in declaration
order. It reads a provider again each time a list names it.

**A list must be a plain literal** — no variable, no method call, no conditional,
no loop. This is a hard contract, not a preference: a syntax-tree reader can read
a literal and cannot evaluate an expression.

**A declaration the tool cannot read stops the run.** The tool cannot read:

- a config, a provider, a controller or a listener whose file it cannot find or parse
- a list method that does not return a plain literal
- an entry whose key or value is not in the readable shape
- a marker with an argument that is not a literal ([`HANDLERS.md`](../../convention/HANDLERS.md#the-marker-is-metadata-only))

So a package that registers a provider ships its source.

A provider cycle stops the run too. The tool writes an error that names the file,
and the provider and the entry where they exist. For a cycle, the error names each
provider on the cycle. The run then returns the general error of
[`CLI.md`](../valkyrja/cli/CLI.md#exit-codes).

Warning: a tool that passes over an entry hides a defect. The binding is absent from
the generated class, so the application runs correctly without the cache and is
missing a service with it, and the failure surfaces far from its cause.

**The tool reads every declaration that feeds a class of the run before it writes the
first class.** So a run that stops on a declaration writes nothing, and the classes of
an earlier run stay as they are.

**Imperative code inside a provider method is invisible to the tool.** A binding
registered there reaches the uncached run only. See
[`DATA_CACHE.md`](../../convention/DATA_CACHE.md).

### The tool reads a protocol's routes where the application does

**The tool reads a protocol's route list only from a provider that implements
that protocol's component provider contract.** That contract is the
`ComponentProviderContract` in the protocol's `Application` subcomponent. The
tool reads `getHttpProviders` from a provider whose class implements Http's
`ComponentProviderContract`, and from no other. This is the same test the
protocol's application makes at run time
([`APPLICATION.md`](../valkyrja/application/APPLICATION.md#the-shared-component-provider-contract)),
so the cached and uncached paths collect the same routes.

The tool decides that a class implements the contract the same way its port
decides at run time:

| Port                      | A class implements the contract when                                                       |
| ------------------------- | ------------------------------------------------------------------------------------------ |
| PHP, Java, Kotlin, Python | the class, a parent, or an interface either one extends names the contract (nominal)       |
| TypeScript                | the class or a parent declares the protocol's getter (structural, like the run-time guard) |
| Go                        | the type's method set holds the protocol's getter (structural, like the type assertion)    |

A nominal port passes over a method of the right name on a class that does not
name the contract. A structural port reads it, because its run time reads it
too.

**A config for one protocol yields that protocol's routing data.** A Cli config
that implements `CliHttpConfigContract` for `http:list` does not make the tool
write HTTP routing data for the Cli application. Run the tool on the HTTP config to cache
the HTTP application that Cli boots.

---

## How a port reads source

Each language has its own facility, and the choice is the port's:

| Reads source with      | Available where                              |
| ---------------------- | -------------------------------------------- |
| the standard library   | a syntax-tree module ships with the language |
| the compiler's own API | the compiler exposes its tree                |
| a parser library       | a library parses the language                |

**The tool needs the framework's own source available.** A language that
distributes compiled artifacts has to obtain the sources explicitly, where a
language that distributes source always has them. That is a packaging
difference, not a difference in what the tool does.

---

## The tool bootstraps itself

The tool is built on the framework, so it has the same boot cost, and generating
its own cache would seem to need its own cache. It does not.

The framework runs without a cache, so the first run is simply slower. The tool
runs once uncached, generates its own data classes, and every later run is fast.
There is no circular dependency, only one slow first run.

---

## Output

The tool's output follows the same structure as any Valkyrja CLI application: the
identity header, the work, then a summary. The rules in
[`CLI.md`](../valkyrja/cli/CLI.md) govern it, and these are the ones specific to
generating:

- **One line per generated class**, naming what is being generated.
- **A status per line**, from a closed set: the class was written, the class was
  unchanged and so skipped, or generating it failed.

**Skipped is not a failure.** A generated class whose content has not changed is
not rewritten, so a repeated run reports skipped.

**A failure says what failed.** The tool writes the reason on a detail line under
the line of the failed class. A class fails when the tool cannot write its file. A
declaration that the tool cannot read fails no single class, because it
[stops the run](#how-it-reads) first.

**One failed class fails the run.** The tool continues with the next class, so one
run reports every class that it cannot write. The run then returns the general error
of [`CLI.md`](../valkyrja/cli/CLI.md#exit-codes). A run returns success only when it
wrote or skipped every class.

---

## Permitted variation

| Variation                              | Reason                                           |
| -------------------------------------- | ------------------------------------------------ |
| the source-reading facility            | each language has its own                        |
| how the framework's source is obtained | each ecosystem packages differently              |
| when generation runs                   | a compiled language may generate at compile time |
| which data classes it writes           | one per protocol the port holds                  |

What the tool reads, and the literal-only contract it reads under, do not vary.
