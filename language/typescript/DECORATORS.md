# Route and listener decorators — design rationale (TypeScript, and what it means for Python)

Why Valkyrja's TypeScript route and listener decorators look the way they do, which
alternatives were tried and rejected, and which parts of this carry over to
Python.

This is the **design record**.

---

## 1. The core insight

The difficulty with decorators in TypeScript is **not** that decorators are a
weaker feature than PHP attributes or Java annotations. It is that the
languages _encode a class reference differently_:

| Language       | Reference inside the attribute / decorator                                                 | Evaluated eagerly? | Safe in a cycle |
| -------------- | ------------------------------------------------------------------------------------------ | ------------------ | --------------- |
| **PHP**        | `HttpRouteProvider::class` — a **compile-time string literal**                             | No                 | ✅              |
| **Java**       | `HttpRouteProvider.class` — a **constant-pool entry**, resolved lazily by the classloader  | No                 | ✅              |
| **TypeScript** | `[HttpRouteProvider, 'method']` — a **live binding dereferenced at class-definition time** | **Yes**            | ❌              |
| **Python**     | `[HomeController, 'method']` — a **live attribute read at import time**                    | **Yes**            | ❌              |

PHP and Java store _inert data_. TypeScript and Python evaluate a _real value_.
Everything below follows from that single difference.

`#[Route]` in PHP is inert until `ReflectionAttribute::newInstance()` is called;
a Java annotation is inert until reflected. A TypeScript decorator is an
**ordinary function call** that the language runs while defining the class.

### The precise rule

> **Never name a class in a decorator argument.**

It is not about "same class vs. different class", and not about _where_ handlers
live. It is only about whether the argument expression dereferences a class
binding that has not finished initializing.

---

## 2. Evidence (all verified, Node 24.15.0)

| Observation                                                                                 | Result                                                                                                                     |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Decorator syntax under `node --experimental-strip-types` / `--experimental-transform-types` | ❌ `SyntaxError` — Node strips types but does not lower decorators                                                         |
| Decorator syntax under Vitest 4 (Rolldown/oxc)                                              | ❌ `SyntaxError`                                                                                                           |
| Decorator syntax under `tsx` / esbuild                                                      | ✅ executes                                                                                                                |
| Stage-3 `context.metadata` → `Class[Symbol.metadata]`                                       | ✅ round-trips (this is the NestJS mechanism)                                                                              |
| `tsc` output for a decorated class                                                          | **Lowered to `__esDecorate(...)` calls — NOT stripped.** Production runs them too                                          |
| Decorator _argument_ evaluation timing                                                      | At class definition, **before** the class exists and without any instantiation                                             |
| `@Handler([HomeController, 'x'])` _inside_ `HomeController`                                 | ❌ `ReferenceError: Cannot access '_HomeController' before initialization`                                                 |
| Cross-module cycle (controller names provider, provider imports controller)                 | ❌ TDZ **if the provider module evaluates first**; works if the controller does — i.e. order-dependent, therefore unusable |
| Wrapping the class in a closure _inside_ `getControllerClasses()`                           | ❌ No effect — a method body already defers; the eager dereference is in the decorator                                     |
| `[() => Class, 'method']` (thunk)                                                           | ✅ Works in **every** case above, including self-reference                                                                 |
| Distinguishing a thunk from a class at runtime                                              | ✅ Arrow functions have `prototype === undefined`; classes have an object prototype                                        |

### Production is not exempt

`tsc` lowers decorators into `__esDecorate` calls that still run at class
definition, so a compiled production build carries the identical hazard. What it
does _not_ do is duplicate work: decorators only write to a per-class
`Symbol.metadata` object, and the only reader — `AttributeRouteCollector` — runs
only when the application boots without the cache: in debug mode, or when the
application binds no generated data. In cached mode the generated data stays
authoritative and the metadata is simply never read.

That residual cost (a few object writes per decorated class at import) is
**unavoidable** for decorators in any runtime-evaluated language. Eliminating it
would require Angular-style AOT stripping via a custom build transform, which we
rejected: it is non-standard and would make development and production behave
differently — the exact class of problem this effort exists to remove.

---

## 3. Options considered

### ✅ Chosen — thunk the class reference

```ts
@Handler([() => HttpRouteProvider, 'versionHandler'])
```

Creating a closure **captures** a binding without dereferencing it; TDZ fires
only on access. `() => HomeController` is JavaScript's native inert class
reference — the true analogue of PHP's `::class`.

- Works for cross-class references **and** self-reference, in any module order.
- Covers CLI `helpText`: a class cannot name itself while defining, so
  `[TestCommand, 'help']` fails and `[() => TestCommand, 'help']` works.
- Handlers stay **on the route provider**; routes stay **on the controller
  action**; controller signatures stay clean; **no extra class**.
- Sindri unwraps the arrow body to the identifier, so generated output is
  byte-identical to the non-thunk form.
- **Thunk-only** — the bare `[Class, 'method']` form is deliberately _not_
  accepted. It appears to work whenever module order happens to favour it, then
  fails with an opaque TDZ error when an unrelated import reorders the graph.
  One shape that always works beats two shapes where one is a trap.

### ❌ Rejected

| Option                                                                 | Why rejected                                                                                                                                                                                                                    |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Scan-only markers**                                                  | The simplest form: a decorator does nothing, and only Sindri reads it. The routes then exist only in the generated cache, and every port must run without one. So a runtime collector reads the decorators too.                 |
| **Handlers moved into the controller**                                 | Impossible without a thunk — the decorator names the class it lives in (self-TDZ). Possible with a thunk, but it loses the separation: the class that holds the actions then also holds methods that take the container.        |
| **Plain string** (`['App\Http\Provider\HttpRouteProvider', 'method']`) | Semantically closest to PHP, but a handler is a _callable_; a string forces a name→class registry plus a call convention. Large machinery for no gain over the thunk.                                                           |
| **Closure around the whole tuple** (`() => [Class, 'method']`)         | A closure of a closure. The handler is already a callable, so this reads as double-wrapping, and any closure taking the handler's parameters would duplicate the signature.                                                     |
| **Separate `RouteHandlerProvider` class**                              | Works, but adds a third class per component and makes the route provider inconsistent with service/event providers unless they all gain one. Rejected as structural noise.                                                      |
| **`@Route` on the provider's handler methods**                         | Works and removes the reference entirely — but forfeits class-wide annotations (`@Path`, `@Name`) and the principle of _annotating the thing actually being used_. Routes belong next to the controller action, as in PHP/Java. |
| **Controller method _is_ the handler**                                 | Works, but forces every controller method to take `(container, route)`, defeating the reason the handler middleman exists — to keep controller methods expressed in terms of what they actually need.                           |
| **AOT-strip decorators in production**                                 | Non-standard, and creates dev/prod divergence.                                                                                                                                                                                  |

---

## 4. Handler typing — an orthogonal fix

Do not conflate these. **The thunk solves the runtime TDZ. It does nothing for
types.** The type safety comes from a mapped type that is equally valid with or
without a thunk:

```ts
type HttpHandlerKeys<T> = {
  [K in keyof T]: T[K] extends HttpHandler ? K : never;
}[keyof T];
export type HttpHandlerReference<T> = [() => T, HttpHandlerKeys<T> & string];
```

`T` is inferred from the thunk's return type; `HttpHandlerKeys<T>` narrows the
second element to only those keys whose value matches the handler signature. A
misspelled method **and** a correctly-named method with the wrong signature both
become compile errors.

Do not use the plain type `[new (...args: unknown[]) => unknown, string]`. It
catches neither error. The constructor type erases the static methods of the class,
so the compiler cannot look up the handler, and `string` accepts any name.

> Keep a comment at both sites recording which fix does what. A future reader who
> assumes the thunk is load-bearing for _typing_ may "simplify" it away and
> silently reintroduce the TDZ.

---

## 5. What this means for Python

Python **does** have decorators (`@decorator`, since 2.4) and they behave like
TypeScript's for the purposes above: the decorator expression and its arguments
are evaluated **at class-body execution / import time**, not lazily. Python also
has the same partial-initialization hazard for circular imports, surfacing as
`ImportError: cannot import name … (most likely due to a circular import)` or an
`AttributeError` on a half-initialized module — the same failure, different
message.

So the Python port should inherit these conclusions directly:

- **Thunk the class reference.** `lambda: HomeController` is the exact analogue of
  `() => HomeController`.
- **Detect the thunk at runtime.** Prefer an explicit convention (always a thunk);
  if both forms must be supported, `inspect.isclass(ref[0])` distinguishes them
  cleanly — the counterpart of the `prototype === undefined` check.
- **Expect decorators to run in production too.** Python has no AOT-stripping
  step either; the cached data remains authoritative and the decorator metadata
  simply goes unread.
- **Static reading is unaffected.** The build tool parses the decorator with `ast`
  and unwraps the lambda body to the class name, exactly as Sindri unwraps the
  arrow body.

PHP and Java need none of this: their references are inert by construction, so
they keep the plain `::class` / `.class` form.

---

## 6. Practical rules

1. Never name a class directly in a decorator argument. Write a handler or a help
   text as `[() => Class, 'method']`, and write a middleware as `() => Class`. Give
   the arrow an expression body, because the build tool does not unwrap a block
   body.
2. Keep handlers on the route provider; keep `@Route` on the controller action.
   Keep the handler of a listener on the listener provider in the same way.
3. `getControllerClasses()` and `getListenerClasses()` return plain class
   references. Each one is a method body, so it is already deferred and needs no
   thunk. A provider whose controllers declare every route returns an empty list
   from `getRoutes()`, and a listener provider does the same with
   `getListeners()`. A provider can also use both lists.
4. Decorated source cannot run under `node --experimental-strip-types`. A
   decorator-capable loader (`tsx`, or `node --import` with an esbuild/swc hook),
   or a bundler that lowers decorators, is required in development and in
   production.
5. Test runners that cannot lower decorators (Vitest 4 / Rolldown-oxc) need an
   esbuild transform plugin for files containing decorators; otherwise test the
   decorators by invoking them directly against a synthetic context.
6. Use the standard (TC39 Stage 3) decorators, never `experimentalDecorators`. They
   are the standardized form, and TypeScript 5.0 and later compile them with no
   flag.
7. A standard decorator marks a class, a method, a getter, a setter, a field or an
   `accessor` field. It cannot mark a parameter. Declare each HTTP route parameter
   in the `parameters` option of `@Route` or `@DynamicRoute`. A CLI command declares
   each argument with `@ArgumentParameter` and each option with `@OptionParameter`,
   on the command method.
8. The build tool reads a decorator from the source and never executes it. The
   routes from the decorators and the routes from `getRoutes()` merge into the same
   generated data. Listeners from the decorators and from `getListeners()` do too.

### The decorators

| Protocol  | Decorator                                            | Declares                                                  |
| --------- | ---------------------------------------------------- | --------------------------------------------------------- |
| Http      | `@Route`, `@DynamicRoute`                            | a route, on a controller action                           |
| Http      | `@Path`, `@Name`                                     | a part of the path or of the name, on a class or a method |
| Http      | `@RequestMethod`, and one per method, such as `@Get` | the request methods                                       |
| Http      | `@RequestStruct`, `@ResponseStruct`                  | the struct of the request or of the response              |
| Cli       | `@Route`                                             | a command, on a command method                            |
| Cli       | `@Name`                                              | a part of the name, on a class or a method                |
| Cli       | `@ArgumentParameter`, `@OptionParameter`             | one argument or one option                                |
| Event     | `@Listener`                                          | a listener, on a class or a method                        |
| All       | `@Handler`                                           | the handler                                               |
| Http, Cli | `@Middleware`                                        | one middleware class                                      |

These decorators declare routes and listeners. A container binding has no decorator,
because the `publishers()` map is the only source for the bindings of a service provider. A
`@Service` decorator for the container would be a design of its own, and rule 1
would apply to it too.

---

## 7. What the build tool writes

**An explicit route goes into the generated file as it is.** Sindri copies the
`new Route(...)` expression from `getRoutes()`. It then derives the `paths`, the
`dynamicPaths` and the `regexes` from the arguments. A cached run and an uncached
run must match the same routes, so the derivation must follow the same rules as the
runtime `Processor`: the leading `/`, no trailing `/`, and a computed regex for a
dynamic route that gives none.

**A decorated route becomes a constructor call.** The arguments must follow the
order of the constructor:

```ts
new DynamicRoute(path, name, regex, parameters, handler, requestMethods);
```

Warning: the computed regex is the third argument. Never append it at the end. The
parameters then take the place of the regex, and every later argument moves one
place.

**The data from a decorator must equal the data from the same route in
`getRoutes()`**, with the same names, paths, request methods and regexes. The golden
files of the Sindri generators pin the exact output, and the `sindri-vitest` check of
the application reads the generated classes. Neither one compares the two sources, so
test a decorator with both forms of the same route. Change a golden file only when
the change of the output is the purpose of the work.

To check a change of Sindri before its release, build it and run it on an
application:

```bash
npm run build
cd <application>
node <sindri>/dist/bin/sindri.cjs generate src/App/Http/Config.ts
```

Then compare the maps of `AppHttpRoutingData` with the earlier ones: `routes`,
`paths`, `dynamicPaths` and `regexes`.

**Release a new decorator in this order: the framework, then Sindri, then the
application.** The application imports the decorator from the framework package, so
the framework is first. Sindri finds a decorator by its name. An application can
use a decorator that its version of Sindri does not read. The value of that
decorator then applies without the cache, and it is lost with the cache.

---

## 8. Related finding

PHP writes `Regex.START`/`END` as `'/^'` and `'$/'`. JavaScript's `RegExp`
constructor treats those delimiters as **literal characters**, so a regex that
carries them never matches. Use the bare anchors `'^'` / `'$'`. Ports carrying
regex constants over from PHP should check the same thing.

Test this with a route that has no regex of its own. `Processor` computes a regex
only when the route gives none, and a decorated route gives none. An explicit
`new DynamicRoute(...)` can supply its regex and skip the computation, so a test of
such a route alone cannot find a wrong anchor.
