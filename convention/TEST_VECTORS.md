# Test Vectors

A **test vector** states one behavior of a contract as data: an input, and the
result every port must produce. The vectors live in
[Forseti](https://github.com/valkyrjaio/forseti), a repository of their own, and
only a file in Forseti is a vector. The unit
tests of each port load the vectors as data, so every port checks the same
behavior with its own tests.

A component document says what a contract is. A vector says what the contract
does. Together they are the definition of a component, and a port is measured
against both.

---

## Why vectors exist

Warning: a fix that lands in one port and not in the others is drift. A port
test cannot catch it, because each port tests only itself.

A vector catches it. A fix starts as a new vector in Forseti. Every port
that declares the component then fails that vector until the port has the fix.
A forgotten fix becomes a failing check.

This makes item 4 of [`PORT_PARITY.md`](PORT_PARITY.md#what-parity-means)
checkable. "The same behavior the other ports' tests cover" is the set of
vectors for the component.

---

## A vector states a result

A vector holds an input that no language owns, and the result that every port
must produce. The vector never states how a port gets the result, because each
language gets it in its own way.

| A vector holds                           | A vector never holds                    |
| ---------------------------------------- | --------------------------------------- |
| the HTML that a page renders             | the source of a template                |
| the rows that a query returns            | the text of the SQL statement           |
| the state that a write leaves in a store | the internal calls that make that state |

An order of calls belongs in a vector only when a document requires that order,
such as the order of the middleware.

---

## Where a vector lives

Forseti has one directory for each component that has vectors, with the same name as the
directory of its contract document in this repository:

```text
component/http/
├── VECTORS.md
├── fixtures/
│   └── uploaded-file/
│       └── file-content.txt
└── vectors/
    ├── message.header.header.from-value.json
    └── message.uri.factory.uri-factory.validate-port.json
```

One file holds the cases for one **operation**. An operation is one public
method of one class: a method on a contract, a static method of a factory, or
the value of a constant or an enum case. The file name is the operation id
without the component segment.

Every vector file and every manifest is JSON. Most languages parse JSON with no
library, so a harness adds the fewest dependencies to a port.

Warning: a rule that neither this repository nor Forseti holds is a rule that a port author
cannot read. A consumer then guesses the rule, and two ports test different
behaviors under one case id.

A vector can need a test double, an input shape, a fixture kind or a step call
that this document does not define. The component states each one in
`component/<name>/VECTORS.md`. A port author writes the consumer from this
document, `VECTORS.md` and the vector files alone. A `returns` note can point to
a section of `VECTORS.md` instead of repeating it.

---

## The vector file

A vector file names the operation, states the shape of the result, and lists
the cases:

```json
{
  "operation": "http.message.header.header.from-value",
  "returns": {
    "name": "string",
    "normalizedName": "string",
    "values": "list<string>",
    "headerLine": "string",
    "string": "string"
  },
  "cases": [
    {
      "id": "value-keeps-every-colon-after-the-first",
      "input": "Host: a:80",
      "expect": {
        "name": "Host",
        "normalizedName": "host",
        "values": ["a:80"],
        "headerLine": "a:80",
        "string": "Host: a:80"
      }
    }
  ]
}
```

A case that must fail names the throwable instead of a result:

```json
{
  "operation": "http.message.uri.factory.uri-factory.validate-port",
  "returns": "null",
  "cases": [
    {
      "id": "port-70000-above-the-tcp-range-is-rejected",
      "input": 70000,
      "throws": "HttpUriInvalidPortException"
    }
  ]
}
```

A case can also give the message of the throwable:

```json
{
  "id": "a-name-with-a-space-is-rejected",
  "input": "my users",
  "throws": "ComponentInvalidNameException",
  "message": "The name my users is not valid."
}
```

The rules:

- **The operation id is `<component>.<segment path>.<class>.<method>`**, in
  kebab case, with the `Contract` suffix removed. A constant or an enum case
  uses the method `value`.
  Where each port names a method after its own runtime, the `<method>` segment is one
  neutral name, and the component's `VECTORS.md` states which method it stands for.
  A check that covers every component provider of the framework calls no single
  method. It belongs to the Application component, and its last segment names the
  check, such as `application.provider.component-provider.provider-lists`.
- **An expected value comes from a document**: the component document, a
  convention, or an RFC. It never comes from what one port does. When the
  ports agree and no document covers the behavior, the agreed value stands.
- **A call that the contract does not allow fails, unless a document states
  another result.** The contract document says what a call takes and what it
  needs. A call outside those limits fails, and so does a call that needs a
  state the object does not have, such as a read of the current user when no user
  is current. The case uses `fails: true` unless a document names the throwable.
- **A case id is a sentence in kebab case** that states the behavior. A failing
  case names the behavior, and the reader does not have to open the file.
- **A case id never changes.** A port can refer to the id in a commit message.
- **`expect` holds neutral data only**: a string, a number, a boolean, null, a
  list, or a map. No value names a type of one language.
- **Every port can hold the value.** An integer lies between -(2^53 - 1) and
  2^53 - 1. A map never has exactly the keys `0`, `1`, `2` and on, in that order,
  because PHP reads such a map as a list.
- **A text that leaves the program is a string.** The harness compares `{}` with `[]`, and
  `1` with `1.0`, as equal values. A case where that difference matters, such as the JSON
  of a response, therefore gives the exact text, in `input` and in `expect`. When a
  document leaves the order of the members open, only the part where the difference
  matters is a text, and `VECTORS.md` says which part.
- **A list compares in order, unless `returns` or `VECTORS.md` says that it compares
  in any order or as a set.** Each element counts in both cases, so two equal elements
  are two elements.
- **`throws` names the throwable that the ports share.** A port matches the
  name after the suffix rule of [`THROWABLES.md`](THROWABLES.md). The
  vector holds the correct name under the naming rules there, and every port uses
  that name.
- **`message` beside `throws` gives the exact message of the throwable.** The
  message comes from the component document, as [`THROWABLES.md`](THROWABLES.md#messages)
  requires. The vector holds the final text, with each value in its place. The test
  compares the message alone, without the type name and without the cause. A case
  with no `message` key checks only the throwable. A `fails` case takes no message,
  because no document names its throwable. A step with `catches` gives the name
  alone, so a message gets a case of its own.
- **`returns` states the projection** from the result to neutral data. It is a
  type when `expect` is one value, such as `"bool"` or `"list<string>"`, and
  `"null"` when the operation returns nothing. It is a map of field to type when
  `expect` is a map of named fields. The test of each port reads each field
  through the getter that the field names. `returns` is for the author of a
  test, so a note can follow the type. No harness parses `returns`.

### Constructors, partial results, and sequences

Three shapes extend the basic case:

- **A constructor is the method `construct`.** The operation id is
  `http.message.response.text-response.construct`, and `input` names each
  argument.
- **`"compare": "subset"` compares only the fields that a case lists.** The key
  sits at the top level of the file, beside `returns`, and it applies to every
  case in the file. Use it
  when a case is about some of the fields, or when the full projection holds a value
  that no case can state in advance. The language, the runtime, the clock or a random
  source sets such a value, and the path of a source file is one. Another case, in the
  same file or in another one, then checks each field that a case leaves out and that
  a document defines. Never leave out a value only because no document defines it.
  When the ports agree, the vector holds the agreed
  value. When they differ, the component document defines the value first. Warning: a
  full projection copied from one port puts that port's behavior into the vector.
- **A stateful object takes a sequence.** `input.steps` lists the calls on one
  object, in order. `expect` holds one result for each step, and a call with no
  result gives `null`. When `returns` is a map of fields, `expect` holds those
  fields as they stand after the last step instead. A `throws` applies to the
  last step only:

```json
{
  "id": "seek-from-the-start-sets-the-position",
  "input": {
    "steps": [
      { "call": "write", "args": ["hello"] },
      { "call": "seek", "args": [1, 0] },
      { "call": "tell" }
    ]
  },
  "expect": [5, null, 1]
}
```

A step can carry two more keys:

- **`"on"` names the object that runs the step.** A sequence over more than one
  object, such as a parent container and its child, names the object in each
  step. A step with no `"on"` runs on the first object, which other steps name
  `parent`.
- **`"catches": true` gives the name of the throwable that the step threw, or
  `null`.** The sequence continues, so a later step checks the state after the
  failure. The key applies to a step in a nested list of steps too.

A step holds `call` and no key other than `args`, `on` and `catches`. An action of the
test itself, such as adding a row to a table, is a call too, and `VECTORS.md` defines it.
A nested step with no `"on"` runs on the object that the outer call gives it.

Two calls are not operations of the contract. The test of each port implements
`createChild`, and the harness implements `same`:

- **`createChild` with `[name, {"snapshot": bool}]` creates a child of the
  object that `"on"` names.** The child reads through its parent in both cases.
  With `true`, the child also receives a copy of the data of the parent. With
  `false`, the child receives no copy.
- **`same` with `[i, j]` gives `true` when steps `i` and `j` returned the same
  object.** Steps count from 0.

```json
{ "on": "parent", "call": "createChild", "args": ["child", { "snapshot": true }] }
```

The container vectors describe a factory or an object as neutral data. An id is
a neutral string, such as `service-a`, and a port with class keys maps each id
to a fixture class. A resolve gives the label of the object:

- **`bind` and `bindSingleton` take `[id, factory?]`.** With no factory spec,
  the container builds a new object with the label `id` on each call.
  `{"builds": "x"}` builds a new object with the label `x` on each call.
  `{"returns": "x"}` returns the case object `x`, the same object on each call.
  `{"returnsNothing": true}` returns the empty value of the language.
  `{"runs": [steps]}` runs those steps on the container that the factory
  receives. With `runs` alone, the factory then builds a new object with the
  label `id`. With `builds` or `returns` as well, the steps run first.
- **`setSingleton` takes `[id, object?]`.** With no object, it sets a new object
  with the label `id`. With `"x"`, it sets the case object `x`. The first use of
  a case object label creates the object.
- **`register` takes `{"publishers": {id: steps | null}}`.** Each publisher runs
  its steps on the container that it receives. `[]` is a publisher that
  registers nothing, and `null` is a publisher that cannot be called.

### A vector for one adapter

A component document can let each port choose its integrations, such as an S3
filesystem or a Pusher broadcaster. A vector for such an adapter names the adapter
in a top-level `adapter` key, beside `operation`:

```json
{
  "operation": "broadcast.broadcaster.pusher-broadcaster.send",
  "adapter": "pusher",
  "returns": { "triggers": "int", "channel": "string", "event": "string" },
  "cases": [
    {
      "id": "a-client-failure-fails-the-send",
      "input": {
        "client": "failing",
        "message": {
          "channel": "orders.4821",
          "event": "order.shipped",
          "message": "Your order has shipped."
        }
      },
      "fails": true
    }
  ]
}
```

The name is the adapter in kebab case, as the manifest `adapters` map lists it
for the component. A file with no `adapter` key applies to every port that
declares the component. An adapter that the component document requires in every
port, such as a null adapter, takes no key.

An adapter in a vector works with something that every language can reach, such as
an outside service or the local disk. An adapter for a package that one language
has, such as a template engine or a mail library, gets no vector.
The port that ships the package tests the package in its own suite.

An adapter can also name a kind of adapter, when a document states a rule for the whole
kind. An example is a renderer that reads a source file of the language. The class
segment of the operation is then a neutral name, and `VECTORS.md` says which class of a
port it stands for. A kind can hold an adapter for a package, because the vector tests
the rule of the kind, and not the package.

One operation can give different results on different outside systems, such as a query
on two databases. The component then has one file for each system, and the name of the
system is the first segment after the component:
`orm.mysql.repository.repository.create`. `VECTORS.md` lists the systems. Such a file
takes no `adapter` key when every port runs the system in its own test process, with or
without an adapter that it ships.

### Forseti describes every input

Warning: an input that no file in Forseti describes drifts like any other copy. Two
ports then test different inputs and report the same case id.

- **A file input is a fixture.** The fixture lives in `component/<name>/fixtures/`,
  and the case names the fixture by its path in that directory. For
  a map whose only key is `fixture`, the harness gives the test a copy in a temporary
  directory, so a test can change the copy. A test never changes a fixture that it reads
  in another way.
- **An enumerated input is the canonical case name.** A case writes
  `"error": "INI_SIZE"`, never the integer that one port stores.

```json
{
  "id": "a-file-backed-file-returns-the-file-content-and-leaves-the-file-unchanged",
  "input": { "file": { "fixture": "uploaded-file/file-content.txt" } },
  "expect": { "content": "file-content\n", "sourceAfter": "file-content\n" }
}
```

### An input that each port writes

Some inputs are source text in one language, such as a template. Forseti
cannot hold one file that every port reads. The vector then describes the input as
neutral data, and each port writes the input in its own test tree:

- **The case describes the input in full.** The description is what keeps the
  copies the same, so a port adds nothing to it. The component's `VECTORS.md`
  defines the shape of the description.
- **`VECTORS.md` gives the place of the port's files.** The place holds the case id,
  so a reader finds the files from the case.
- **`expect` holds the exact projected result**, and it is the same for every port.

```json
{
  "id": "each-variable-stands-where-the-template-writes-it",
  "input": {
    "templates": { "page": ["<h1>", { "var": "title" }, "</h1>"] },
    "name": "page",
    "variables": { "title": "Orders" }
  },
  "expect": "<h1>Orders</h1>"
}
```

### An outcome, when no document names the throwable

When no document names the throwable of a failure, the case states only the
outcome:

```json
{
  "id": "the-ini-size-upload-error-blocks-the-stream",
  "input": { "stream": "test", "error": "INI_SIZE" },
  "fails": true
}
```

A case with `"fails": true` passes when the operation throws, or, in a language
that returns an error instead, when the operation returns one. A test does not
read a returned value as a failure.

When an operation reports a condition as a value, and not as a failure, the
projection exposes the condition as a boolean field, such as `"failed": true`.

---

## Consuming a vector

A port does not run vectors in a separate suite. The port's own unit test
loads the cases of one operation as its data provider, and the test calls the
port's code with each input:

```php
public static function provideFromValueVectors(): array
{
    return self::provideVectors('http.message.header.header.from-value');
}

#[DataProvider('provideFromValueVectors')]
public function testFromValueVectors(VectorCase $case): void
{
    // assertVector compares the projection with expect, or checks throws and fails.
    self::assertVector($case, static function (mixed $input): array {
        $header = Header::fromValue(VectorInput::string($input));

        return [
            'name'           => $header->getName(),
            'normalizedName' => $header->getNormalizedName(),
            'values'         => array_map(strval(...), $header->getValues()),
            'headerLine'     => $header->getHeaderLine(),
            'string'         => (string) $header,
        ];
    });
}
```

The test names the operation, and the test decides which code to run against
it. A vector therefore runs in the normal test suite and counts toward normal
coverage. A drift fails the same check as any other broken test.

The rules:

- **Each repository uses the harness package that
  [`projects/forseti`](../projects/forseti/README.md) defines.** The harness loads
  the cases, compares each result, and reports each failure and gap in the same way
  in every language.
- **A test names the operation id as a literal string.** The parity check finds
  the consumers of an operation by that string.
- **A case that names `throws` passes only when the operation throws** that
  throwable, with the exact `message` where the case gives one.

Warning: a test that adds logic hides drift. The test calls the code and
projects the result. It does not correct the result, and it does not skip a
case. A projection that `VECTORS.md` defines is not a correction, because every
port applies the same one.

---

## The manifest

Each port repository holds a `parity.json` at its root. The manifest declares
the components and the adapters that the port implements:

```json
{
  "vectors": "2bda1bde0b2204febc91fbff1c0b6fefc894d3de",
  "components": [
    "container",
    "event",
    "http"
  ],
  "adapters": {
    "filesystem": [
      "s3"
    ]
  }
}
```

**Write `components` in alphabetical order, with one component on each line.** A person then
reads the list at a glance, and two pull requests that each add a component conflict less
often. Each other list of the manifest also has one name on each line, so the whole file has
one form. The indent is free, because each language has its own.

A parity test in the port's own suite reads the manifest and applies these rules:

| State                                                   | Result                         |
| ------------------------------------------------------- | ------------------------------ |
| A declared component, and a case fails                  | Failure                        |
| A declared component, and no test consumes an operation | Failure                        |
| A component that is not declared, and a case fails      | A gap, reported and not failed |
| A declared adapter, and a case of its files fails       | Failure                        |
| An adapter that is not declared, under any component    | No test runs its files         |

The rule "no test consumes an operation" counts the files with no `adapter` key,
and the files of each adapter that the port declares. A port with no S3 filesystem
therefore declares `filesystem` without an S3 consumer.

The failure row for an adapter applies only under a declared component. The
manifest can also declare an adapter of a component that it does not declare. The
files of that adapter run, and a failing case is a gap. The files of an adapter
that the manifest does not declare never run.

A port declares a component only when the port passes every vector for it.
There is no partial component, and no case is skipped. An adapter is one exception,
and a component provider in `unbuiltProviders` is the other. A component document lets a port leave an integration out for good,
so a port that does not ship an adapter has no code to run its files against,
and no gap to report.

A failing case of an undeclared component still runs, and the test reports it as
incomplete. The gap stays visible in the report, so a port grows one component
at a time and the reader sees what is missing.

Warning: a declared component that fails a case fails the build. Declare a
component in the same pull request that fixes its last failing case.

### A component provider that a port has not built

A port that is not finished names each missing component provider in
`unbuiltProviders`, by its neutral name ([`PROVIDERS.md`](PROVIDERS.md)):

```json
{
  "unbuiltProviders": [
    "queue-client",
    "view"
  ]
}
```

The key applies only to the provider table. The test fails when a component provider
in the list exists, so the port removes the name in the pull request that adds the
provider. [`VECTORS.md`](https://github.com/valkyrjaio/forseti/blob/master/component/application/VECTORS.md) of the Application
component gives the full rule.

---

## Which revision a port tests against

Warning: a port that reads Forseti at the tip of the branch fails on
every pull request as soon as a new vector lands. Unrelated work then stops in
every port at once.

Each port pins, in its manifest, the revision of Forseti that its
harness reads:

```json
{
  "vectors": "2bda1bde0b2204febc91fbff1c0b6fefc894d3de",
  "components": [
    "container"
  ]
}
```

**A pin on `master` names a commit of Forseti's `master`.** A pull request can pin the
head commit of an open Forseti pull request while it is a draft
([The order of a change of behavior](#the-order-of-a-change-of-behavior)).

A port moves its pin in a pull request, and that pull request also holds each fix that the
new vectors ask for. Its build fails until the port passes the new vectors of each component
that the manifest declares. The failing build is the visible record of the drift, and other
work in the port continues.

---

## Vectors for `sindri`

`sindri` generates code, and the generated code differs in each language by
design. A `sindri` vector therefore compares the **resolved data**, not the
generated text: the routes, the bindings, the listeners, and the middleware in
order.

- **The input** is a fixture application: an `AppConfig` and its providers.
- **The expected result** is the resolved data as neutral data.
- **The test** runs `sindri` on the fixture, and it projects the generated data
  class to neutral data.

The framework produces the same data at run time, without the cache. The same vector
therefore checks the framework and `sindri`, and a difference between the two is a
failure in both.

---

## Changing a vector

A vector is a contract, so a change to a vector follows the rules for a
cross-language change in [`PULL_REQUESTS.md`](PULL_REQUESTS.md#cross-language-changes):

- **A new case** states a behavior that every port must have.
- **A changed `expect`** changes the behavior of every port. The change is a
  fix or a break, and the commit type says which.
- **A removed case** drops a guarantee. A port can keep its own test for it.

### The order of a change of behavior

Write every pull request of the change before the first one merges: the rule in
architecture, the vectors in Forseti, and one for each language. The languages then test
the vectors before the vectors are final.

1. Open the pull request with the rule.
2. Open the pull request with the vectors as a draft, and leave the `claude-review` label
   off. The automated review reads only the merged rules, so it reports that no document
   gives the new one.
3. Open each language pull request as a draft, and pin the head commit of the vector pull
   request in its `parity.json`. Its tests then run the new cases. Move the pin when that
   head commit changes.
4. Wait until the checks of every pull request are green, every language passes the new
   cases, and the pull request with the rule has no open finding. Merge the rule.
5. Mark the vector pull request ready. To give it the label, add the label before you mark
   it ready. Merge it when it has no open finding.
6. Move the pin of each language pull request to the merged commit on Forseti's `master`.
   Mark the pull request ready. Merge it when it is green again and has no open finding.

When the rule is merged already, leave out step 1, and the parts of steps 2 and 4 about the
label and the rule. The vector pull request can then get the label as soon as it opens. It
still stays a draft until every language passes the new cases.

The pin is the only link between the pull requests. No description names another pull
request ([`PULL_REQUESTS.md`](PULL_REQUESTS.md#cross-language-changes)).

Warning: a green build does not prove the new cases. A failing case of a component that the
manifest does not declare is incomplete, and it does not fail the build. Read the test
report, and state in the description that the new cases pass.

A version branch whose pin stays on an older revision does not run the new cases. A fix on
that branch proves itself with a test of its own.
