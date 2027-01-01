# Testing in the TypeScript port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the TypeScript port writes and runs its tests.

---

## The test tree

- **The tests live in `tests/Tests/{Unit,Functional,Fixtures}`**, parallel to `src/`. The path of a
  unit test mirrors `src/`.
- **A file is named `*.test.ts`**, and not `*.spec.ts`.
- **The reusable doubles live in `tests/Tests/Fixtures/`.** Each one is named `*Fixture`, such as a
  `ServiceFixture` with a static `make(container, args)` factory.

## The form of a test in Vitest

A test moves between the ports together with its code. The table gives the form of each PHPUnit
call:

| PHPUnit              | Vitest                      |
| -------------------- | --------------------------- |
| `assertSame`         | `expect().toBe`             |
| `assertTrue/False`   | `expect().toBe(true/false)` |
| `assertInstanceOf`   | `expect().toBeInstanceOf`   |
| `expectException`    | `expect(() => …).toThrow`   |
| `@dataProvider`      | `it.each([...])`            |
| `setUp` / `tearDown` | `beforeEach` / `afterEach`  |

## Coverage

Vitest runs the tests, and it measures the coverage with V8 for the files in `src/**/*.ts`. Every
code branch has a test. The coverage is 100% (line and branch), and it never drops.
