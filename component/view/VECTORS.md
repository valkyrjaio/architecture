# View test vectors

This document defines the test machinery that the View vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

## Scope

Every file applies to every port that declares `view`. No file names an adapter, because a template engine belongs to one language or to a few. A case that only some kinds of engine can run names the kind in `input.engine` (see [Kinds of engine](#kinds-of-engine)). Each port tests every other feature of its own engines in its own test suite.

## Template steps

A `template.template.*` case builds one template, then runs `input.steps` on that template. The `escape` and `construct` cases are the exceptions: `escape` takes the value as `input`, `construct` takes `name` and `variables`, and each builds its template over a fixture renderer with an empty `templates` map.

A case with steps works in this order:

1. The test builds the fixture renderer from `input.templates`.
2. The test builds the template with `input.name` and `input.variables` over that renderer. An absent `variables` is an empty map.
3. The test runs each step on the template, in order.

A step that returns the template itself gives `null`. A step that returns nothing gives `null` too.

```json
{
  "input": {
    "name": "page",
    "templates": { "page": ["Hello"] },
    "steps": [{ "call": "setLayout", "args": ["layout"] }, { "call": "render" }]
  }
}
```

## The fixture renderer

The fixture renderer is a test double. The test of each port implements it as a renderer of that port. The renderer reads `templates`, a map of a template name to a list of parts. The fixture renderer collects text, so a port with no output buffer can implement it.

The renderer holds a stack of captures. A capture is a text that grows.

- **`startRender`** puts a new empty capture on the stack.
- **`endRender`** removes the newest capture and returns its text. With no capture on the stack, `endRender` returns empty text and does not fail.
- **A write** adds text to the newest capture.

`renderFile(name, variables)` renders one template:

1. A name that is not in `templates` fails, because the contract takes the name of a template.
2. The renderer calls `startRender`.
3. The renderer runs each part of the template, in order.
4. The renderer calls `endRender` and returns the text.

Each part is one of three shapes:

| Part                         | The renderer                                                                            |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| a string                     | writes the string                                                                       |
| `{"var": k}`                 | writes the variable `k` from the `variables` that `renderFile` received                 |
| `{"call": m, "args": [...]}` | calls `m` on the template that runs the render, and writes the result if it is a string |

An argument that is a map is a map of variables.

The template that runs the render is the template that called `renderFile`. Each port gives the renderer that template in its own way. The renderer must not build a new template.

`render(name, variables)` creates a template with `name` and `variables`, and returns the result of `render` on that template. `createTemplate(name, variables)` returns a template of the port over this renderer.

```json
{
  "templates": {
    "page": [{ "call": "setLayout", "args": ["layout"] }, { "call": "startBlock", "args": ["content"] }, "Page", { "call": "endBlock" }],
    "layout": ["<main>", { "call": "getBlock", "args": ["content"] }, "</main>"]
  }
}
```

The response factory vectors use the same renderer. The test builds the factory over the HTTP response factory of the port and over the fixture renderer from `input.templates`. `input.template`, `input.data`, `input.statusCode` and `input.headers` are the arguments. A status code is the canonical case name, such as `NOT_FOUND`. A header is a name with its list of values. The result gives the status code as an integer.

## The write step

`write` is not an operation of the contract. A `write` step writes its argument to the output of the language, as a template of a writing engine does. The step gives `null`.

```json
{ "call": "write", "args": ["Test content"] }
```

## A template that each port writes

A `renderer.renderer.render` or a `renderer.renderer.render-file` case runs on a renderer that the port ships, and not on the fixture renderer. The case describes each template, and each port writes that template in the syntax of its own engine. The HTML is the contract. How the engine makes the HTML is the port's own choice.

The cases test the renderer contract, so the test runs every case on each renderer that the port ships. A case with an `engine` key runs only on the kind of engine that the key names. The null renderer is the exception, because it renders empty text. A renderer over a template package runs the cases too. No case names the package, and the result is the same.

`input.templates` maps the name of a template to its parts. The parts have the shapes that "The fixture renderer" defines. A `var` part writes the variable with no escaping. One more shape writes a variable escaped, in the way the engine offers:

```json
{ "escape": "value" }
```

A `source-file` or an `orka` case has one more shape. It writes a variable in the way that the README shows for that engine, with no call to escape it. For the engine of this project, that is `{{ value }}`:

```json
{ "output": "value" }
```

A `call` part states what the template does, and not the call it makes. An engine with a layout syntax of its own uses that syntax in place of `setLayout`, `startBlock` and `getBlock`.

The port keeps the templates in its own test tree, in one directory for each case that has templates. The directory has the name of the case id, and each file has the name of the template, with the extension of the engine. The test builds the renderer over the directory of the case:

```text
the-page-renders-inside-the-layout-it-names/
├── layout.<extension>
└── page.<extension>
```

`input.fileExtension` is the extension that the test gives to the renderer and to the files. An absent `fileExtension` is the default of the engine. `input.namedTemplates` maps the name of an extra directory to its templates. The test writes them to a directory of their own, and it gives the renderer that directory under the name.

A case with an empty `templates` map has no files, so the test makes an empty temporary directory for it.

The projection of the result is the text with every line break removed. Engines differ in which line breaks of a template file they keep, and HTML gives those line breaks no meaning here.

## Kinds of engine

`input.engine` names the kind of engine that runs a case. A port runs the case on each renderer of that kind that it ships. A port that ships none of that kind has nothing to run for the case. One renderer can be of several kinds:

| Kind                | The renderer                                                                                                                 |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `reads-a-directory` | takes a directory, a file extension and extra named directories. It reads a source file, or it is the engine of this project |
| `source-file`       | reads a source file of the language as the template                                                                          |
| `orka`              | is the engine of this project                                                                                                |
| `wrapped`           | drives a template package                                                                                                    |
| `writes-output`     | has templates that write to the output of the language                                                                       |
| `returns-text`      | has an engine that returns text, so it captures nothing                                                                      |

The null renderer is of no kind. A case with no `engine` runs on every other renderer.

## The config of an engine

`data.view-engine-config.construct` stands for the constructor of the config of each engine. The input names each property without the prefix of the engine. A port adds the prefix, so `fileExtension` is `orkaFileExtension` in the config of this project's engine. The engine of a config is of the kind that `input.engine` names.
