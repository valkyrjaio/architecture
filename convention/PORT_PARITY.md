# Port Parity

The **baseline every port reaches**, and the order it reaches it in.

A gap between a port and this baseline is missing work, not a variation. The
baseline does not move to accommodate a port.

---

## What parity means

Two ports are at parity for a component when all of these hold:

1. The component's hierarchy matches its document.
2. Every canonical contract exists, with every canonical operation on it. Every canonical
   class without a contract exists too, with every public method that its document names.
   A variation that the document permits is no gap.
3. Every canonical name matches, except as the document that defines the name
   permits.
4. The component's tests cover the same behavior the other ports' tests cover.
   The tests consume every test vector of the component
   ([`TEST_VECTORS.md`](TEST_VECTORS.md)).
5. Coverage is 100%, line and branch
   ([`TESTING_METHODOLOGY.md`](TESTING_METHODOLOGY.md)).
6. The component's `README.md` is the master at `projects/<project>/<NAME>/README.md`,
   copied under the rules in [`projects/README.md`](../projects/README.md). A
   protocol component also carries each subcomponent's master, from
   `projects/<project>/<NAME>/<sub>/README.md`, copied under the same rules.

Parity is per component, not per repository. A port is "at parity for Http" or it
is not.

---

## The component baseline

Every port reaches this set, and a port does not start a component before the
ones it depends on.

| Tier | Components                                 | Why this tier                          |
| ---- | ------------------------------------------ | -------------------------------------- |
| 1    | Throwable, Type, Support                   | every other component depends on these |
| 2    | Container, Event, Application              | nothing runs without them              |
| 3    | Cli, Http                                  | the first two protocols                |
| 4    | Log, Validation, Queue, Grpc               | the remaining first-class protocols    |
| 5    | Cache, Session, Filesystem, Crypt, Jwt     | the service components                 |
| 6    | Auth, Orm, View, Mail, Sms, Broadcast, Api | the application components             |

A tier is a dependency order, not a priority. A port finishes a tier before it
starts the next one, because a component in a later tier depends on an earlier
one.

A bridge ([`BIFROST.md`](../projects/valkyrja/bifrost/BIFROST.md)) has no tier of its own. A
port adds a bridge after it has both of the bridge's components.

### Attributes are not part of the baseline

An attribute, an annotation and a decorator are features of a language. No port has to
read them, so the baseline holds no component for them and none for reflection.

**Every port must let an application register each route, each command and each listener
explicitly, in a provider** ([`PROVIDERS.md`](PROVIDERS.md)). An application works
without attributes.

A port can read attributes as well, when its language has them.
[`ATTRIBUTES.md`](ATTRIBUTES.md) then defines what an attribute declares, and it is the same
in every port that reads one.

---

## A port ships no stub

Every operation a component's document names is implemented. A port does not
ship a method that records what it would do, returns a value it did not compute,
or raises to say a caller reached it too early.

**An unimplemented operation is worse than an absent component.** A caller reads
the document, finds the operation, writes the call, and learns at run time that
this port alone does not answer it. An absent component tells the caller the
same thing at the first line of code.

So a port has a component in full, or it does not have the component. There is
no third state, and **The component baseline** above is a list of components to
finish rather than to begin.

### A declaration that raises is the document's defect, not the port's

A port sometimes cannot declare what a component's document asks for. The
language has no way to express it, so the port declares the shape and raises
from it, which is a stub the port did not choose.

Read that as a defect in the document. The document asks every port for a shape
one language cannot write, so the shape is wrong for a cross-port contract and
the document names a shape every port can declare.

Warning: a port that leaves the raising declaration in place and moves on turns
one document's defect into that port's permanent behavior. Report it against the
document.

## Status is not recorded here

**This document does not say which port has which component**
([`DOCUMENTATION_STYLE.md`](DOCUMENTATION_STYLE.md#state-what-must-be-never-what-exists)).
The component's document under `projects/` says what that component **must** be. Read
the port's own source tree for what the port has.

---

## The build tool reaches parity too

Each port ships `sindri`, and the tool is at parity when it generates every data
class the port's components need, from the same provider declarations, with the
same output shape ([`projects/sindri`](../projects/sindri/README.md)).

Booting without the cache is not optional, and it is not a parity milestone. It
is a correctness requirement every port satisfies from its first component
([`DATA_CACHE.md`](DATA_CACHE.md)).

---

## What every port ships beside the source

A repository is not at parity on its source alone. Each port also carries:

- the full CI gate its language has, with every check in it
- 100% coverage, line and branch, measured per file
- a `README.md` per component
- a `parity.json` manifest, and the harness package that its tests run the test
  vectors through ([`projects/forseti`](../projects/forseti/README.md))
- a `LIFECYCLE.md` describing that port's entry points and bootstrap
- the license header on every source file
- a `template` repository its new repos are scaffolded from

---

## The defining document permits a variation, never the port

The document that defines a name or a shape lists each permitted variation of it,
with the reason. The reason is a limit of the language, its runtime or its
ecosystem. A difference that no document permits is a defect.

A port never permits its own variation in a document of `language/<name>/`. Those
documents state how the port spells a shape where the defining document leaves the
spelling to it.

Warning: "the language cannot do this" is a claim, and it is checked before it is
written. Most apparent limits are a missing abstraction rather than a language
limit.
