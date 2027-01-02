# Session

The Session component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

A session carries state for one visitor across several units of work. It is a
**service component** on the shape in [`LOG.md`](../log/LOG.md): one contract, several
adapters behind it, and the application names the one it wants in config.

The component also owns the **cross-site request forgery token**, because that
token is session state and nothing else has the session to put it in.

---

## Hierarchy

| Subcomponent | Holds                                                      |
| ------------ | ---------------------------------------------------------- |
| `Manager`    | the component contract, and one class per adapter          |
| `Data`       | the component config, and one config per adapter           |
| `Provider`   | the service provider that binds the contract to an adapter |
| `Throwable`  | the component's throwable contract and its exceptions      |

---

## The session is mutable

**A session is the one piece of request state that is not immutable.** Every
message type in the framework returns a copy from a `with` form; a session
modifies itself through `set` and `remove`.

That is deliberate. `set` modifies the host and `with` returns a copy, which is
what each name promises. A session is a single thing shared by everything
handling this unit of work, so a copy would be the wrong shape. Two holders
would write into two sessions, and one would lose.

---

## Canonical operations

| Operation             | Does                                            |
| --------------------- | ----------------------------------------------- |
| `start`               | begins the session, reading whatever was stored |
| `isActive`            | reports whether it has started                  |
| `getId` / `setId`     | reads and replaces the session identifier       |
| `generateId`          | makes a random identifier, and returns it       |
| `setGeneratedId`      | replaces the identifier with a random one       |
| `getName` / `setName` | reads and replaces the session's name           |
| `has`                 | reports whether a key holds a value             |
| `get`                 | reads one value                                 |
| `set`                 | writes one value                                |
| `remove`              | removes one key                                 |
| `all`                 | reads everything the session holds              |
| `clear`               | removes every value, and keeps the session      |
| `destroy`             | ends the session and discards it                |

**`clear` and `destroy` differ, and the difference matters.** Clearing empties a
session the visitor still has; destroying ends it. A sign-out destroys, so the
identifier the visitor holds stops naming anything.

### The id of a stored session

An adapter can keep the sessions of all visitors in one store, each under its id.
The cache adapter does. Such an adapter must follow the rules below. They do not apply to a
cookie adapter, whose id names the cookie. They do not apply to the adapter over the
session of a runtime either, because the runtime gives each visitor an id.

- **The adapter must use the id that it gets.** The configured `sessionId` is such
  an id.
- **It must make a random id with `generateId` when it gets none**, and an empty id
  counts as none.
- **It must never fall back to a shared key**, because all visitors would then share
  one session.
- **It must store no entry until the session holds a value.**

These operations change the stored entry:

- **`setId` must move the values to the new id and remove the old entry** when the
  store holds no session under the new id. The old id then names nothing.
- **`setId` must open the session that the store holds under the new id.** The
  stored values replace the current ones, and the old entry stays. The stored
  session can belong to a visitor, so the current values must never overwrite it.
- **`setGeneratedId` must give the session an id from `generateId`, move the values
  to it and remove the old entry.**
- **`destroy` must remove the entry, and a later value must go under a new random id.**
  The adapter replaces the ended id by itself, so an application makes no call for it.

The adapter must take an optional lifetime. Without one, an entry stays until
something removes it, so an application that uses random ids needs a lifetime.
Opening a session that holds values renews it, and so does each write.

The application chooses how the id travels. A browser can carry the id in a cookie,
but a command, a queue job and a gRPC call carry it another way. An application that
carries the id reads it with `getId`.

### A random id

The framework makes each random id, so an application never has to.

- **`generateId` must return an id from a source that nobody can predict, with at
  least 128 bits.** A visitor who guesses an id reads the session of somebody else.
  The operation only returns the id, and the session does not change.
- **`setGeneratedId` must use `generateId`**, except in a cookie adapter. An
  application that overrides `generateId` then changes every random id that its
  adapter makes.
- **The adapter over the session of a runtime must move the values and remove the
  earlier session too**, when `setGeneratedId` replaces its id.
- **`setGeneratedId` must do nothing in a cookie adapter.** The id is the name of the
  cookie and identifies no visitor, and the next request looks for the values under
  that name.
- **`setGeneratedId` changes only the id** in an adapter that stores nothing under it.

### The cookie of a cookie adapter

**A cookie adapter must add its cookie to the
[response cookie collection](../http/HTTP.md#the-response-cookie-collection) when the
container holds one.** The adapter has no access to the response, and the collection puts
the cookie there. The client then receives the cookie in every runtime, and the response
cache refuses a response that carries it.

The adapter looks for the collection each time it writes the cookie, and not when it is
built. The container holds no collection before the request handler runs. The adapter then
sends the cookie through the runtime, where the runtime can send one. Both ways must send
the same cookie, with the same path, domain and attributes.

### The forgery token

| Operation           | Does                                                        |
| ------------------- | ----------------------------------------------------------- |
| `generateCsrfToken` | creates a token for a form, and stores it in the session    |
| `validateCsrfToken` | checks a submitted token, and fails loudly when it is wrong |
| `isValidCsrfToken`  | checks a submitted token, and answers with a boolean        |

**Two forms exist because the caller's intent differs.** A middleware that
rejects a bad request wants the failing form; code that chooses between two paths
wants the boolean. The naming rule makes which is which readable without the
documentation ([`METHOD_NAMING.md`](../../../convention/METHOD_NAMING.md)).

---

## Structure

| Subcomponent | Holds                                                              |
| ------------ | ------------------------------------------------------------------ |
| `Manager/`   | the component contract, one class per adapter, and the areas below |
| `Data/`      | the component config, and one config per adapter                   |
| `Provider/`  | the component aggregator, and the component's bindings             |
| `Throwable/` | the component's throwable contract and its exceptions              |

`Manager/` holds areas of its own, because a session is carried as well as
stored.

| Directory           | Holds                                           |
| ------------------- | ----------------------------------------------- |
| `Manager/Abstract/` | the behavior every adapter shares               |
| `Manager/Cookie/`   | how a session identifier travels with a visitor |
| `Manager/Token/`    | the forgery token, and how it is checked        |
| `Manager/Jwt/`      | a session carried as a signed token instead     |

### An adapter is named for what it wraps, then for the role

| Adapter               | Wraps                                     |
| --------------------- | ----------------------------------------- |
| `<Integration><Role>` | one library or service the port speaks to |
| `Null<Role>`          | nothing; every call is discarded          |

The role comes last, so a reader scanning a directory sees what the classes are
before seeing what each one wraps. A name stacks where an integration has
variants of its own, with the narrower part first.

Every port ships the null adapter. Which integrations ship is the port's own
choice.

**A session may be stored in another component.** An adapter named for a
component stores through that component rather than reaching a store itself, so
the dependency runs from this component to that one.

### Order

| In                   | The order is                                       |
| -------------------- | -------------------------------------------------- |
| the adapters         | each integration, then the shared kinds, then null |
| the config contracts | the component's own, then one per adapter          |
| the provider's map   | the configs, the component contract, the adapters  |
| the throwables       | the contract, the bases, then the concrete ones    |

---

## Using it

### Configure it

The component config names the **default session**: the adapter the component
contract resolves to. Each adapter gets its own config contract
([`COMPONENT_CONFIG.md`](../../../convention/COMPONENT_CONFIG.md)).

### Start before reading

A session reads its stored state when it starts. Reading before that answers from
an empty session rather than failing, which is the harder bug of the two.

### Put identifiers in the session, not the data

Store what identifies the visitor and read the rest from a real store. A session
is copied to wherever it is stored on every unit of work, so a large session is a
cost paid on every request.

### Regenerate the identifier when the trust level changes

A sign-in must call `setGeneratedId` by itself, before it stores the user in the session.
The purpose is that a token captured before the sign-in is of no use after it. An
application calls `setGeneratedId` at any other change of the trust level. `setId` has
another use: it opens the stored session of a visitor.

### Destroy on sign-out

Destroy rather than clear, so the identifier the visitor holds stops naming a
session.

After `destroy`, the same session must never store a value under the ended id, unless the
application gives it that id again with `setId`. The adapter takes care of it. A cookie
adapter keeps its id, because that id is the name of the cookie. An adapter that stores
nothing under the id keeps its id too.

After `destroy`, an adapter that needs `start` before it can store a value again must
answer false from `isActive`. The adapter over the session of a runtime is one. Every
other adapter stays active. An adapter that reads the request in `start` would otherwise
bring the ended session back.

---

## The adapters every port ships

| Adapter | Does                                                      |
| ------- | --------------------------------------------------------- |
| null    | holds nothing, so every read reports an empty session     |
| log     | records each operation, through [`LOG.md`](../log/LOG.md) |

---

## Permitted variation

| Variation                       | Reason                                                     |
| ------------------------------- | ---------------------------------------------------------- |
| which integrations ship         | each ecosystem has its own session stores                  |
| whether a runtime owns sessions | a language with a built-in session gets an adapter over it |

The contract, the operations and their names do not vary.
