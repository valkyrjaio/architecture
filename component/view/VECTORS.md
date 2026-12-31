# View test vectors

This document defines the test machinery that the View vectors use in addition to [`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

## Adapter scoping

A vector file with the top-level key `adapter` tests one optional adapter. The file applies only to a port that lists that adapter for `view` in `parity.json`. The names are `php` and `twig`.

A file with no `adapter` key applies to every port that declares `view`. The null renderer has no key, because every port ships the null adapter.

```json
{ "operation": "view.renderer.twig-renderer.render", "adapter": "twig" }
```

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
- **A write** adds text to the newest capture. With no capture on the stack, the renderer discards the text.

`renderFile(name, variables)` renders one template:

1. A name that is not in `templates` fails.
2. The renderer calls `startRender`.
3. The renderer runs each part of the template, in order.
4. The renderer calls `endRender` and returns the text.

Each part is one of three shapes:

| Part                         | The renderer                                                                            |
| ---------------------------- | --------------------------------------------------------------------------------------- |
| a string                     | writes the string                                                                       |
| `{"var": k}`                 | writes the variable `k` from the `variables` that `renderFile` received                 |
| `{"call": m, "args": [...]}` | calls `m` on the template that runs the render, and writes the result if it is a string |

An absent variable writes empty text. An argument that is a map is a map of variables.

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

## Adapter fixtures

An adapter case names a template by its name, with no extension. The test builds the renderer over a directory in `fixtures/`:

| Adapter | Directory | The test builds the renderer with                                                     |
| ------- | --------- | ------------------------------------------------------------------------------------- |
| `php`   | `php/`    | the extension `input.fileExtension`, or `.phtml` when it is absent, and `input.paths` |
| `twig`  | `twig/`   | a Twig environment with a file loader on the directory, and the default Twig options  |

A Twig case names the file with its extension, because Twig reads the name as given.

`input.paths` maps a name that starts with `@` to a directory in `fixtures/`. The test turns each directory into its full path.

```json
{ "name": "@custom/widget", "paths": { "@custom": "php/custom" } }
```

The test copies no fixture, because no renderer changes a template file.
