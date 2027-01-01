# Testing in the Python port

[`TESTING_METHODOLOGY.md`](../../convention/TESTING_METHODOLOGY.md) holds the rules that
every port shares: what coverage means, which shapes a test covers, and how the tests are
organized. This document says how the Python port writes and runs its tests.

---

## The test tree

- **The tests live in `tests/{unit,functional,fixtures,abstract}`**, parallel to `src/`. The path
  of a unit test mirrors `src/`.
- **pytest runs the tests.** A file is named `test_*.py`, and the test classes and functions follow
  the convention of pytest.
- **The reusable doubles live in `tests/fixtures/`.** Each one is production-shaped. Its name has
  the suffix `Fixture`, and it is never named like a test.

## The form of a test in pytest

A test moves between the ports together with its code. The table gives the form of each PHPUnit
call:

| PHPUnit              | pytest                              |
| -------------------- | ----------------------------------- |
| `assertSame`         | `assert a == b` (`is` for identity) |
| `assertTrue/False`   | `assert x` / `assert not x`         |
| `assertInstanceOf`   | `assert isinstance(...)`            |
| `expectException`    | `with pytest.raises(...)`           |
| `@dataProvider`      | `@pytest.mark.parametrize`          |
| `setUp` / `tearDown` | fixtures / `yield` fixtures         |

## Coverage

`coverage.py` measures the coverage through `pytest-cov`, and it measures the branches too. Every
code branch has a test. The coverage is 100%, and it never drops.

The template holds one smoke test, because the gate fails when the suite is empty.
