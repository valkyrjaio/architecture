# Auth

The Auth component: what it does, how it is used, and the names and behavior
every language port shares.

This is the definition the ports are built from. `README.md` beside this file is
the master copy of this component's README, which every port carries, so that
every port's document for this component reads alike.

It holds no code example of its own, because an example has to pick one language,
and the spelling then travels further than the rule.

---

## What the component owns

Auth decides **who the caller is**, and keeps that decision for the length of a
session. It is a **service component** on the shape in [`LOG.md`](../../valkyrja/log/LOG.md).

It owns authentication. It does not own authorization: whether a user may do a
thing is the application's rule, and the component's part is only to say which
user is asking and to carry the permissions the application attached.

**Hashing a password lives here, not in [`CRYPT.md`](../../valkyrja/crypt/CRYPT.md).** A password is
hashed one way, so that nothing — this application included — can read it back.
Encryption is two-way, and a password that can be decrypted is a password an
attacker can read.

---

## Hierarchy

| Subcomponent    | Holds                                                 |
| --------------- | ----------------------------------------------------- |
| `Authenticator` | the component contract: who is authenticated          |
| `Hasher`        | password hashing and confirmation                     |
| `Store`         | retrieval and persistence of the user record          |
| `Entity`        | the user contracts an application's user implements   |
| `Data`          | the configs, the attempts, and the retrieval criteria |
| `Constant`      | the shared vocabulary                                 |
| `Factory`       | the one-time code generator                           |
| `Provider`      | the service provider                                  |
| `Throwable`     | the component's throwable contract and its exceptions |

---

## The user is a set of opted-into contracts

**The application owns its user class.** It implements a base contract, and then
one further contract per capability it wants. A capability may build on another,
so implementing one can bring its prerequisite. Being verifiable requires being
mailable, because a verification has to be sent. The component reads only what the
user implements, so a feature the application did not opt into does not exist
for it.

The base contract declares the values authentication reads: the value that
identifies a user, and the value a check compares a password against.

A user is an entity, so the field each value lives in belongs to the `Registry`
rather than to the contract. The `Registry` also names the field a reset token is
stored under, and the metadata a capability below reads. Its entries are in
[`ORM.md`](../../mimir/orm/ORM.md).

Capabilities an application adds by implementing one more contract:

| Capability           | Lets the application                                              |
| -------------------- | ----------------------------------------------------------------- |
| verifiable           | require a confirmed address before access                         |
| mailable             | send to the user through [`MAIL.md`](../../valkyrja/mail/MAIL.md) |
| lockable             | lock an account after failed attempts                             |
| two-factor           | require a second factor                                           |
| pin                  | authenticate with a short code                                    |
| one-time code        | authenticate with a one-time code the component makes             |
| anti-phish code      | show the user a value only the real site knows                    |
| device-authenticated | recognize a known device, and record the ones it knows            |
| last-online          | record when the user was last seen                                |
| permissible          | carry the permissions the application authorizes against          |

A recovery code and a known device are **separate records** rather than
capabilities: each is its own entity the user relates to, so they are declared as
records and not as contracts the user class implements.

**This is the component's central design.** A fixed user class would force every
application to carry every feature's columns; a set of contracts means the
component's behavior follows what the application declared.

---

## Canonical operations

### The authenticator

| Operation               | Does                                                     |
| ----------------------- | -------------------------------------------------------- |
| `authenticate`          | establishes who the caller is, from an attempt           |
| `generateOneTimeCode`   | stores a new one-time code for a user, and returns it    |
| `unauthenticate`        | discards that                                            |
| `isAuthenticated`       | reports whether anyone is                                |
| `getAuthenticated`      | returns the user                                         |
| `getImpersonated`       | returns the user being acted as, where that differs      |
| `getAuthenticatedUsers` | returns the set, for an application with several at once |
| `setAuthenticatedUsers` | replaces that set                                        |

**Impersonation is in the contract, not bolted on.** An administrator acting as a
user needs both identities available — the acting one for permissions and the
real one for the audit record — so a single "current user" cannot express it, and
an application that fakes it loses the audit trail.

### The hasher

| Operation         | Does                                             |
| ----------------- | ------------------------------------------------ |
| `hashPassword`    | turns a password into the value that is stored   |
| `confirmPassword` | checks a supplied password against a stored hash |

**No operation returns a password.** The component cannot read one back, and that is
the property being protected.

### The store

| Operation            | Does                                                                      |
| -------------------- | ------------------------------------------------------------------------- |
| `hasRetrievable`     | reports whether a user matching criteria exists                           |
| `retrieve`           | reads the user                                                            |
| `create`             | writes a new user                                                         |
| `update`             | writes changes to one                                                     |
| `storeOneTimeCode`   | replaces a user's one-time code, its expiration and its attempts          |
| `addCodeAttempt`     | adds one attempt to a user's one-time code, and reports whether it did so |
| `consumeOneTimeCode` | clears a user's one-time code, and reports whether it did so              |

---

## Attempts

An **attempt** is a typed request to do one thing, rather than a bag of
parameters. Each of these has its own type:

- authenticating
- generating a one-time code
- resetting a password
- requesting a reset
- locking
- unlocking

**The attempt is what makes the operation auditable and validatable.** A typed
attempt states what was asked, so the thing that logs it and the thing that rate
limits it read the same object rather than guessing from arguments.

### An authentication attempt carries a password, a code, or both

An authentication attempt gives a retrieval, a password and a code. The password
and the code are strings, and each one is optional. An empty string means that the
caller did not fill the field.

| The attempt fills | `authenticate` requires                      |
| ----------------- | -------------------------------------------- |
| the password only | the password matches                         |
| the code only     | the code matches                             |
| both              | the password matches, and the code matches   |
| neither           | nothing; it throws before it reads the store |

The exception for an attempt that fills neither field states that a password or
a code is required. It is a type of its own, so an application separates an
incomplete request from a wrong secret.

---

## The one-time code

A **one-time code** is a secret that the component makes, and that authenticates a
user one time. The application sends the code to the user, and the user gives it
back in an authentication attempt.

### Generate a code

`generateOneTimeCode` takes an attempt that names the user, and does these steps:

1. It reads the user from the store. The store throws for an unknown user.
2. It checks that the component supports the user type, and it throws when the
   component does not.
3. It makes a random code.
4. It hashes the code with the password hasher.
5. It adds the lifetime to the current time. The result is the expiration, a Unix
   timestamp in seconds.
6. It passes the hash and the expiration to `storeOneTimeCode`.
7. It returns the raw code.

`storeOneTimeCode` writes the hash, the expiration and 0 attempts in one write. It
always writes each of them. It throws when the store holds no such user.

Do not use `update` for this step, because `update` writes only the values that
changed. For a user that was read with 0 attempts, `update` omits the number. The
new code then keeps an attempt that another login added after that read.

The stored value is a hash, the same as a stored password. The component does not
encrypt it.

**The return value is the only place the raw code exists.** The component does
not store the raw code, does not log it, and does not put it in an exception
message. A port that can hide an argument from a stack trace hides the code.

A user has one code at a time. A new code replaces the previous one, and the
previous one no longer authenticates.

### The code

| Property   | Is                                                                |
| ---------- | ----------------------------------------------------------------- |
| characters | the 32 symbols `0123456789ABCDEFGHJKMNPQRSTVWXYZ`                 |
| length     | 8 characters by default                                           |
| randomness | the host's cryptographically secure source, uniform in each place |
| lifetime   | 600 seconds by default                                            |

The symbols leave out `I`, `L`, `O` and `U`, so a person does not misread one.
The comparison is exact. A form that accepts lowercase input changes the input
to uppercase before it builds the attempt.

The length and the lifetime have their own config contract,
`AuthOneTimeCodeConfigContract`, with the properties `oneTimeCodeLength` and
`oneTimeCodeSecondsToLive`. The contract has a default implementation, so an
application that does not use one-time codes configures nothing. A length below 1
throws.

### Check a code

A code matches only when all of these are true:

- The user supports one-time codes.
- The record holds a code.
- The current time is before the expiration. A code is expired at the exact
  second of its expiration.
- The limit is 0, or the limit allows one more attempt and the store added that attempt.
- The hasher confirms the raw code against the stored hash.

The checks run in this order. These cases give the same exception and the same
message:

- a missing code
- an expired code
- a wrong code
- a consumed code
- a code with no attempts left

The component reads the time from the Support clock
([`SUPPORT.md`](../../valkyrja/support/SUPPORT.md)), so a test controls the expiration.

Warning: the message is the same, but the time is not. A login that reaches the
hasher takes longer than a login that fails before it. The time therefore shows
whether a user has a live code. `generateOneTimeCode` hashes only for a known user,
so its time shows whether the user exists.

Queue the step that generates and sends the code. The queue hides whether the user
exists. Limit the login requests of each caller. The limit slows a search for live
codes, but it does not hide them.

### Limit the attempts

A code allows a fixed number of attempts. `getCodeAttemptsLimit` on the user
contract gives the number, and the component's own implementation returns 3. The
value 0 means no limit, and a value below 0 allows no attempt.

**The component adds the attempt before it compares the code.** `addCodeAttempt`
adds one in one conditional write. The condition is that the record still holds
the code and the number of attempts that the authenticator read. The code fails
when the operation reports that it did not add the attempt.

So parallel logins cannot pass the limit. Two logins that read the same number
cannot both add the attempt. Only the login that added the attempt compares the
code.
The other login fails, also when its code is correct.

- **At the limit**, the stored code no longer authenticates, and the user needs a
  new code. The limit does not lock the account, and it does not stop a login with
  a password.
- **A wrong password** in an attempt that fills both fields does not count. The
  component does not compare the code, so the caller learns nothing about it.
- **A new code** and **a login that uses the code** each set the number to 0. A
  login with only a password keeps the number. A reset at a password login gives a
  caller more guesses on the same code.
- **A limit of 0** adds no attempt, and it writes nothing before the comparison.

Warning: a transaction that rolls back when a login fails also removes the
attempt, and the limit then stops nothing. Do not authenticate inside one.

Warning: the limit counts the attempts on one code. A caller that can request new
codes gets new attempts, so the application limits those requests before it makes
the code shorter.

Warning: a caller that knows a username can use up the attempts on each new code.
The user then cannot log in with a code. The application limits the login
requests of each caller, because the component does not know the caller.

### Consume a code

**A login that uses a code consumes the code.** The authenticator consumes the
code after every check passes, and before it records the user as authenticated. A
wrong password leaves the code in place when the attempt fills both fields. A
login with only a password also leaves it in place.

`consumeOneTimeCode` clears the code, the expiration and the number of attempts in
one conditional write. The condition is that the record still holds the hash that
the authenticator checked. The operation reports whether this call cleared the code,
and `authenticate` fails when it did not.

**So one code authenticates at most one of two concurrent logins.** Each login
can confirm the code, but only one conditional write finds the hash. The condition also
protects a newer code: a login that checked the previous code does not clear the
code that replaced it.

A store must decide the condition and the write as one step, for `addCodeAttempt`
and for `consumeOneTimeCode`. A store that reads the record, compares, and then
writes does not satisfy the contract. Another login can write between those steps.

**A store operation on a code does not change the user object that it takes.** A
later `update` with that object then writes nothing to the code fields, so it does
not erase a newer code.

A store that holds its records in memory returns a copy from `retrieve`. A store
that returns the record itself compares the record with itself, so the condition
is always true. An `update` with that copy writes only the values that changed
after the read. A copy that writes more restores a consumed code.

Warning: a transaction that rolls back after the login also restores the code.
Commit the write before the application acts on the login.

### The user opts into one-time codes

The one-time code is a capability with user contracts of its own. It is not part
of the base contract, because the base contract would then force its columns on
every application.

| Contract                         | Extends                   | Declares                              |
| -------------------------------- | ------------------------- | ------------------------------------- |
| `OneTimeCodeUserContract`        | the base contract         | the stored code, and its expiration   |
| `OneTimeCodeAttemptUserContract` | `OneTimeCodeUserContract` | the number of attempts, and the limit |

The `Registry` names the field for each stored value.

**The component accepts a code only for a user type that implements
`OneTimeCodeAttemptUserContract`.** A user type with only
`OneTimeCodeUserContract` declares no limit, so the component does not support
it. An application that wants no limit declares 0, and a code never has no limit
by accident.

- `generateOneTimeCode` throws for a user type that the component does not
  support.
- `authenticate` fails when the attempt fills the code and the component does not
  support the user type. It never ignores the code, also when the password
  matches.

---

## Structure

| Subcomponent     | Holds                                                          |
| ---------------- | -------------------------------------------------------------- |
| `Authenticator/` | the component contract, the base, and one class per capability |
| `Entity/`        | the user contracts an application's own user implements        |
| `Store/`         | where a session's authentication is kept, one per backing      |
| `Hasher/`        | how a password is hashed and checked                           |
| `Data/`          | the component config, an attempt, and a retrieval              |
| `Constant/`      | the shared vocabulary                                          |
| `Factory/`       | how a one-time code is made                                    |
| `Provider/`      | the component aggregator, and the component's bindings         |
| `Throwable/`     | the component's throwable contract and its exceptions          |

### The surfaces, each swappable on its own

| Surface          | Decides                                      |
| ---------------- | -------------------------------------------- |
| `Authenticator/` | what authenticating means for one capability |
| `Store/`         | where the decision is kept between requests  |
| `Hasher/`        | how a secret is turned into something stored |
| `Entity/`        | what the application's user is               |

They are separate because an application changes one without the others. Moving
a session from a cookie to a store changes the store alone, and changing a hash
changes the hasher alone.

### `Data/` holds what a request carries

| Class       | Is                                                              |
| ----------- | --------------------------------------------------------------- |
| `Attempt`   | what a caller offered: the retrieval, and each secret it filled |
| `Retrieval` | which user to look for                                          |

An attempt and a retrieval are separate objects, so the component never holds a
caller's secret beside the record it was checked against.

### Order

| In                   | The order is                                              |
| -------------------- | --------------------------------------------------------- |
| the surfaces         | the authenticator, the store, the hasher, then the entity |
| the capabilities     | the base, then each one by name                           |
| the entity contracts | the base contract, then one per capability                |

---

## Using it

### Configure it

The component config names the adapters. The session-backed form and the one-time
code each have their own config
([`COMPONENT_CONFIG.md`](../../../convention/COMPONENT_CONFIG.md)).

### Declare only the capabilities you want

Implement the base user contract, then add a capability contract per feature. Each
one you add is behavior the component starts applying, so adding them all is
adding work the application does not need.

### Always hash, never encrypt

Store the hash. A password the application can read back is the failure this
component is shaped to prevent. A one-time code takes the same rule.

### Authenticate through an attempt

Build the attempt and pass it. Code that reaches past the attempt loses the record
of what was asked.

### Keep authorization in the application

The component says who the caller is and carries the permissions attached. What
those permissions mean is the application's, enforced in middleware at the
`RouteMatched` stage ([`LIFECYCLE.md`](../../../convention/LIFECYCLE.md)).

### The session identifier changes on sign-in

Authentication changes the trust level, so the session identifier changes with it. When
a user signs in, the session authenticator must replace the identifier with a random one by
itself ([`SESSION.md`](../../valkyrja/session/SESSION.md)). It does so before it stores the user, and the
session keeps its values. An application that signs its users in through this
authenticator adds no call of its own.

These sessions keep their identifier, and the sign-in must succeed for each:

- **A cookie session**, because the identifier is the name of the cookie and identifies no
  visitor.
- **The session of a runtime after the response headers are sent**, because the runtime
  cannot change the identifier any more.

A token or JWT session stores nothing under its identifier, so the replacement has no effect
there.

`setGeneratedSessionId` is the protected step of the authenticator that replaces the
identifier. An application must be able to override it, because an application with one
user can need to keep its identifier.

---

## Permitted variation

| Variation                           | Reason                                                          |
| ----------------------------------- | --------------------------------------------------------------- |
| which hashing algorithm ships       | each ecosystem has its own, and the strongest changes over time |
| where the authenticated set is kept | a port may hold it in a session or in a token                   |
| which store adapters ship           | a user record may live in any store                             |

The contracts, the capability set and the operation names do not vary.
