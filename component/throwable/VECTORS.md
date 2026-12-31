# Throwable test vectors

This document defines the input shapes and the projection that the Throwable vectors use beyond
[`TEST_VECTORS.md`](../../convention/TEST_VECTORS.md).

## Throwables

`input.throwables` lists the throwables of a case, in order:

```json
[{ "type": "first", "message": "Failure", "site": "one" }, { "same": 0 }]
```

- **`type`** is `first` or `second`. Each one is a concrete throwable class in the fixtures of the
  port.
- **`message`** is the message of the throwable.
- **`site`** is `one` or `two`. Each one is a named function in the fixtures of the port. The
  function creates a throwable and returns it. Some languages record a trace only when a throwable
  is raised. The function then raises the throwable, catches it, and returns it.
- **`same`** is the index of an earlier entry. The entry is that object, and not a new throwable.

A trace must differ only where a case says so. The test therefore follows two rules:

- **The site function takes no argument.** It reads the type and the message from fixture
  properties that the test sets before the call. A language that prints the arguments of a call in
  a trace then prints neither of them.
- **One call expression in one loop creates every throwable of a case.** The loop picks the site
  function that the entry names. Two entries of one type with one site then have the same trace.

Warning: some languages also trace the constructor of the throwable. The trace then differs
between two types, so the case `a-different-type-from-one-site-gives-a-different-code` passes
there for a hash that leaves the type out. The unit tests of such a port check that the type is
in the hash.

## The projection

The test calls the operation once for each entry of the list, and it projects the codes:

- **`length`** is the number of characters in the first code.
- **`lowercaseHex`** is `true` when every code holds only the characters `0` to `9` and `a` to `f`.
- **`sameCode`** is `true` when every code of the case is equal.

No case states a code, because a code is comparable within one port only.
