# CI tools in the Python port

[`CI_TOOLS.md`](../../convention/CI_TOOLS.md) says what the gate of every port must check, and it
compares the tools of the ports. This document names the tools of the Python port, and it says why the
port has each one, how to run it, and how to configure it.

---

## Run a tool

- **The tools** are a check on `ast` for the structure taxonomy, `import-linter` for the boundaries of
  the modules, **Ruff** for the lint rules and the format, **mypy** (`strict`), **Bandit** for the
  security, **Vulture** for dead code, and **pytest** with the coverage.
- **Each tool lives in its own `.github/ci/<tool>/`**, with its own `pyproject.toml` and `uv.lock`.
  This is the form that **uv** gives to the `composer.json` and `vendor` of each tool in PHP, and to
  the `package.json` and `node_modules` of each tool in TypeScript. The directory of `import-linter`
  is `.github/ci/importlinter`, and its task sets `PYTHONPATH=src`.
- **`poethepoet` supplies the tasks of the root**, because `uv` has no block for scripts. Each task is
  in `[tool.poe.tasks]` in the root `pyproject.toml`. Run a tool from the root of the repository
  through its task, such as `uv run poe ruff`.
- **A task runs `uv run -q --project .github/ci/<tool> …`.** Use `--project`, and not `--directory`.
  `--directory` changes the working directory, and the paths `src` and `tests` then do not resolve.
  `-q` hides the messages of `uv`, and it keeps the output of the tool.
- **The build tool `sindri-python`** uses the standard library only, with `ast` for the source. It
  reads the `@route`, `@handler` and `@parameter` calls and the provider tree, and it generates the
  cache data file of each major component. The tool is for development only, and the framework has no
  AST dependency.

```bash
uv run poe ci               # the full gate
uv run poe ruff-format      # write the format
uv run poe copyright-header # write the license header
```

## Why these tools

- **The check on `ast` and `import-linter` divide the work.** `import-linter` reads the import graph only. So a check that
  this project writes reads the source with `ast`, and it enforces the structure taxonomy.
- **Ruff and mypy** do different work, and the port needs both. Ruff does the format and the lint rules, and it takes the
  place of flake8, black and isort. mypy checks the types.
- **Bandit** does the security analysis. It finds hardcoded credentials, injection risks and insecure calls. So Ruff does
  not select its own security rules (`S`).
- **Vulture reports the public API of the framework as unused.** Name the API in a whitelist, and let Vulture read the tests
  too.
- **No tool does an automated migration.** The port requires a recent Python version, so it has no old code to migrate.
  Write a script for a migration.
- **mutmut or Cosmic Ray** does the mutation testing.

Each tool has a `pyproject.toml` of its own. Ruff must have these rules and limits. mypy runs with `strict = true`.

```toml
# .github/ci/ruff/pyproject.toml
[tool.ruff]
line-length = 120

[tool.ruff.lint]
select = ["E", "F", "I", "N", "UP", "B", "C4", "SIM", "RUF", "CPY001", "PLR0915", "C901"]
ignore = ["N818"]
preview = true
explicit-preview-rules = true # a preview rule runs only when its own code selects it

[tool.ruff.lint.pylint]
max-statements = 25

[tool.ruff.lint.mccabe]
max-complexity = 10
```

## Limits on a method

[`EXTENSIBILITY.md`](../../convention/EXTENSIBILITY.md#length-and-complexity) states the
limits: 25 lines, and a complexity of 10.

**Ruff** counts statements, and not lines. Set `max-statements` to 25, and `max-complexity` to 10.

## The gate

**Every check green, all tests pass, coverage 100% (line and branch).** Run the
full gate with `uv run poe ci`: `copyright-header-check` → `ruff-format-check` →
`ruff` → `mypy` → the check on `ast` → `import-linter` → `bandit` → `vulture` →
`pytest-coverage` (100%).

Ruff reports a wrong license header (`CPY001`) and corrects nothing. The
`valkyrja-ruff-header` command of the `valkyrja-ci-ruff` package writes the
header, and the `copyright-header` task runs it.
