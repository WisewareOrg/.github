# Python standard

How Python is written in WisewareOrg, and the tools that enforce it. The
[rules for every language](README.md#rules-for-every-language) apply. Each rule names the
published source it comes from, or is marked as an organization decision.

## Published standards

| Subject | Standard |
|---|---|
| Layout, naming, imports | PEP 8, *Style Guide for Python Code* |
| Docstrings | PEP 257, *Docstring Conventions*; the Google Python Style Guide §3.8 for the format of arguments, returns and raised errors |
| Types | PEP 484, *Type Hints*, and the Python typing specification |

No tool enforces a published security standard for Python. The OpenSSF *Secure Coding Guide for
Python*, v1.0.0, is the published reference for writing secure Python.

## Rules

- **PY-1, style.** Code follows PEP 8 for layout, naming and imports.
- **PY-2, format.** Code is formatted by the formatter, and never by hand.
- **PY-3, docstrings.** Every module, class, function and method has a docstring, in the Google
  format. A docstring documents every argument, and gives no types: the signature holds them.
- **PY-4, types.** Every function and method annotates each argument and its return, and the code
  passes the type checker.
- **PY-5, security.** Code passes the security analysis below, and a dependency with a known
  vulnerability fails (the plan's SEC-2).
- **PY-6, dependencies.** Dependencies are locked in a committed lock file, and every run uses the
  lock as committed.
- **PY-7, tests.** Tests are run by pytest, and coverage is measured by line and by branch. A test
  file is named `*_test.py` (LANG-9).
- **PY-10, container images.** A container build that installs the project installs it without
  its development dependencies.

Source: PEP 8, "Maximum Line Length", "Naming Conventions" and "Imports"; PEP 257, "All modules
should normally have docstrings, and all functions and classes exported by a module should also
have docstrings"; Google Python Style Guide §3.8, and §3.7, which starts a program's main file
with `#!/usr/bin/env python3` "to support virtualenvs" or with `#!/usr/bin/python3`; PEP 484 and
the typing specification. Organization decisions: a line of 120 characters, where PEP 8 says 79
and allows a team up to 99; PY-2, since PEP 8 names no formatter; PY-3's extension to private and
test functions, where PEP 257 covers public ones; PY-4's requirement to annotate, where PEP 484
leaves annotation optional; PY-6; PY-7's postfix; PY-10; the `env` form of the shebang, of the two
§3.7 allows; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | uv | One exact `X.Y.Z` in a single root `.python-version`, which uv reads in CI and locally; the forms that fail are below |
| PY-1 | ruff, linter | `lint.select` holds `E`, `W`, `F`, `I`, `N`, `UP`, `B`, `SIM` |
| LANG-7 | A line-length count | A line longer than 120 characters fails, except as LANG-7 allows; ruff's `line-length = 120`, with `E501` ignored, since the count is the rule's one holder |
| PY-2 | ruff, formatter | `ruff format --check`, defaults |
| PY-3 | ruff, linter | `lint.select` holds `D` and `D417`; `lint.pydocstyle.convention = "google"` |
| PY-3 | interrogate | `--fail-under 100`; `ignore-overloaded-functions = true`, since ruff's `D418` forbids a docstring on an `@overload` stub |
| PY-3 | pydoclint | `--style=google`; type hints in signatures and not in docstrings; `skip-checking-raises = true` |
| PY-4 | ruff, linter | `lint.select` holds `ANN` |
| PY-4 | ty | `ty check`, default rules; `[terminal] error-on-warning = true`; `[analysis] respect-type-ignore-comments = false`; `[rules]` `unused-ignore-comment` and `blanket-ignore-comment` at `error`. A record is `# ty: ignore[<rule>]` |
| PY-5 | ruff, linter | `lint.select` holds `S`; `lint.ignore = ["E501", "S101", "S603", "S607"]` |
| PY-5 | CodeQL | The Python analysis, in every repository that holds Python |
| PY-5 | pip-audit | Run against every tracked `uv.lock`, with PyPI's advisory service (`-s pypi`); any vulnerability fails |
| LANG-6 | ruff, linter | `lint.select` holds `C901`; `lint.mccabe.max-complexity = 15` |
| COD-3 | ruff, linter | `lint.select` holds `PGH004`, so a `# noqa` names its rule, and `RUF100`, so a `# noqa` that suppresses nothing fails |
| PY-6 | uv | Each project's `uv.lock` is committed at its workspace root and current with its `pyproject.toml` (`uv lock --check`); a tracked `uv.lock` that belongs to no project fails. No tracked recipe, workflow step, Dockerfile `RUN` line or script changes the lock: `uv lock` without `--check`, `uv add`, `uv remove`, and any uv command with `--upgrade`, `-U`, `--upgrade-package` or `-P` fail |
| PY-10 | uv | A Dockerfile `RUN` line that installs the project runs `uv sync --locked --no-dev` |
| PY-7 | pytest | The test runner; it collects `*_test.py` files, and `conftest.py` holds shared fixtures |
| PY-7, LANG-5 | coverage.py | `[run] branch = true`, `patch = ["subprocess"]`; `[report] exclude_lines` as PY-9 states, `partial_branches = []`, `fail_under = 100`; reported over every tracked Python file outside the stated system-test locations |

- **LANG-3 for Python.** The toolchain is the interpreter; uv, which selects and installs it, is
  a tool under LANG-4. Each of these, tracked anywhere, is a second pin and fails: a mise
  configuration file or `.tool-versions` naming `python`; a `Pipfile`'s `python_version`; a
  `runtime.txt`; an `environment.yml` listing `python`; a `python` entry under
  `[tool.poetry.dependencies]` or `[tool.pixi]`; a `FROM python:` line; a devcontainer image
  `python:`. `requires-python` states a floor and passes. A tracked Python file's shebang starts
  the interpreter through `env` (`#!/usr/bin/env python3`, or `#!/usr/bin/env -S uv run
  --script`) and never names an absolute path, so a script a test starts runs the interpreter the
  run resolves.
- **PY-8.** `S101` is ignored because tests are written with `assert`. `S603` is ignored because it
  fires on every subprocess call and cannot tell a safe one from an unsafe one; the rules for
  running a shell and for building a command from input stay, and CodeQL traces whether input
  reaches a command. `S607` is ignored because it fires on every command started by name, and the
  checks run with the pinned tools first on the `PATH`, so the name resolves to the pinned tool.
- **PY-9.** No `source` or `omit` is set: the files to report are handed to coverage.py, so a file
  no test imports counts as unreached. `fail_under = 100` is how the tool fails any unreached line
  or branch. `exclude_lines` holds no comment pattern, so `# pragma: no cover` counts its line, and
  `partial_branches = []` does the same for `# pragma: no branch`. It holds two patterns: a stub
  body, `'^\s*((async )?def .*?)?[\])]+(\s*->.*?)?:\s*\.\.\.\s*$'`, and
  `'^\s*if (typing\.)?TYPE_CHECKING:'`. A lone `...` is therefore measured, and a body that never
  runs, such as a Protocol's method, is a docstring alone.
- **PY-11.** No tool decides this, and review holds it: Raises lists the errors relevant to the
  interface (Google §3.8): those the function raises or lets propagate that a caller can act on;
  none that is impossible; none that only API misuse raises. pydoclint's Raises checks
  (`DOC501` to `DOC503`) are off because none separates an error that propagates from one that
  cannot be raised, and ruff's `DOC501` would require documenting what §3.8 says not to.

Source: the documentation of each tool; the ruff documentation for which published standard each
rule family implements (`E`, `W`: pycodestyle, PEP 8; `N`: pep8-naming; `D`: pydocstyle, PEP 257;
`ANN`: flake8-annotations; `S`: flake8-bandit; `C901`: McCabe).
