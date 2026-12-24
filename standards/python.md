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
- **PY-3, docstrings.** Every module, class, function and method, other than an `@overload` stub,
  has a docstring, in the Google format. A docstring documents every argument, and gives no types:
  the signature holds them.
- **PY-4, types.** Every function and method annotates each argument other than `self` and `cls`,
  and its return, and the code passes the type checker.
- **PY-5, security.** Code passes the security analysis below, and a dependency with a known
  vulnerability fails (the plan's SEC-2).
- **PY-6, dependencies.** Dependencies are locked in a committed lock file, and every run uses the
  lock as committed.
- **PY-7, tests.** Tests are run by pytest, and coverage is measured by line and by branch. A test
  file is named `*_test.py`. A `conftest.py`, which pytest loads for tests alone, is the test
  framework's file (LANG-17).
- **PY-10, container images.** A container build that installs the project installs it without
  its development dependencies.
- **PY-12, interpreter line.** A Python file's interpreter line, where it has one, starts the
  interpreter through `/usr/bin/env`.

Source: PEP 8, "Maximum Line Length", "Naming Conventions" and "Imports"; PEP 257, "All modules
should normally have docstrings, and all functions and classes exported by a module should also have
docstrings"; Google Python Style Guide §3.8, and §3.7, which starts a program's main file with
`#!/usr/bin/env python3` "to support virtualenvs" or with `#!/usr/bin/python3`; ruff's `D418`, which
forbids a docstring on an `@overload` stub; PEP 484 and the typing specification. Organization
decisions: a line of 120 characters, comments and docstrings included, where PEP 8 says 79, and 72
for comments and docstrings, and allows a team up to 99; PY-3's Google format where PEP 257 differs,
so a summary line is descriptive and not imperative, no blank line follows a class docstring, and a
summary line ends in a period, question mark or exclamation mark; PY-2, since PEP 8 names no
formatter; PY-3's extension to private and test functions, where PEP 257 covers public ones; PY-4's
requirement to annotate, where PEP 484 leaves annotation optional, and `ANN401`, under which an
argument annotated `Any` fails; PY-6; PY-7's postfix; PY-9's two patterns; PY-10; PY-12, which
takes the `env` form of the two §3.7 allows, so a script a test starts runs the interpreter the run
resolves, and which allows `#!/usr/bin/env -S uv run --script`, a form §3.7 does not give; and the
choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | Review | One exact `X.Y.Z` in a single root `.python-version`, which uv reads in CI and locally, so the checks and the measured tests run that version; the forms rejected are below |
| PY-1 | ruff, linter | `lint.select` holds `E`, `W`, `F`, `I`, `N`, `UP`, `B`, `SIM`; the checks run the `ruff.toml` they ship, and not the repository's own ruff settings |
| LANG-7 | Review | A line longer than 120 characters is rejected, except as LANG-7 allows; the shipped `ruff.toml` sets `line-length = 120` for `ruff format` and ignores `E501`, so no count of lines holds the rule |
| PY-2 | ruff, formatter | `ruff format --check`, defaults |
| PY-3 | ruff, linter | `lint.select` holds `D` and `D417`; `lint.pydocstyle.convention = "google"` |
| PY-3 | interrogate | `fail-under = 100`; `ignore-overloaded-functions = true`, since ruff's `D418` forbids a docstring on an `@overload` stub |
| PY-3 | pydoclint | `style = "google"`; `arg-type-hints-in-signature = true` and `arg-type-hints-in-docstring = false`, so type hints are in signatures and not in docstrings; `skip-checking-raises = true` |
| PY-4 | ruff, linter | `lint.select` holds `ANN` |
| PY-4 | ty | `ty check`, default rules; `[terminal] error-on-warning = true`; `[analysis] respect-type-ignore-comments = false`; `[rules]` `unused-ignore-comment` and `blanket-ignore-comment` at `error`; run against the project's `.venv` after the tests, whose `uv run --locked` syncs it, and with no `.venv` ty fails with its own error |
| COD-3 | Review | The reason after ` -- ` of a `# noqa` or a `# ty: ignore[<rule>]`: one with no reason is rejected |
| PY-5 | ruff, linter | `lint.select` holds `S`; `lint.ignore = ["E501", "S101", "S603", "S607"]` |
| PY-5 | CodeQL | The Python analysis, in every repository that holds Python |
| PY-5 | pip-audit | In the directory of every tracked `uv.lock`, `uv export --locked --no-emit-project --no-hashes` piped to `pip-audit -s pypi --no-deps --disable-pip`, so PyPI's advisory service is the source; any vulnerability fails |
| LANG-6 | ruff, linter | `lint.select` holds `C901`; `lint.mccabe.max-complexity = 15` |
| COD-3 | ruff, linter | `lint.select` holds `PGH004`, so a `# noqa` names its rule, and `RUF100`, so a `# noqa` that suppresses nothing fails |
| PY-6 | uv | Each project's `uv.lock` is current with its `pyproject.toml` (`uv lock --check`, run in the directory of each tracked `uv.lock`) |
| PY-6 | Review | Each project's `uv.lock` is committed at its workspace root, and a tracked `uv.lock` that belongs to no project is rejected. No tracked recipe, workflow step, Dockerfile `RUN` line or script changes the lock: `uv lock` without `--check`, `uv add`, `uv remove`, and any uv command with `--upgrade`, `-U`, `--upgrade-package` or `-P` are rejected |
| PY-6, PY-10 | Review | An install of the project by `pip install`, `pip3 install`, `python -m pip install`, `python3 -m pip install` or `uv pip install` in a tracked Dockerfile `RUN` line, recipe, workflow step, shell script or Python script is rejected, since it bypasses the lock and can install development dependencies. A target is the project when it is a path to a tracked uv project, or names a tracked uv project's `[project] name` |
| PY-10 | Review | A Dockerfile `RUN` line that runs `uv sync` without `--no-dev` is rejected |
| PY-12 | Review | A tracked Python file whose first line is an interpreter line that does not start `#!/usr/bin/env ` is rejected |
| PY-7 | pytest | The test runner, started as `coverage run -m pytest` through `uv run --locked` in the directory of each tracked `uv.lock`; a failing test fails the step |
| LANG-9 | Review | A test file is named `*_test.py`, and a test file named otherwise is rejected. The checks set no `python_files`, so the repository's own pytest settings decide what is collected, and a test not collected leaves the code it tests reading unreached |
| PY-7, LANG-5 | coverage.py | `[run] branch = true`, `patch = ["subprocess"]`; `[report] exclude_lines` with PY-9's two patterns and no other, `partial_branches = []`, `fail_under = 100`, from the shipped `coverage.toml`; measured with `--source=.` and reported over every tracked `.py` file that is product code (LANG-17); no system-test location is read, so a test of any tier that pytest runs counts toward the measure |

- **LANG-3 for Python.** The toolchain is the interpreter; uv, which selects and installs it, is
  a tool under LANG-4. Each of these, tracked anywhere, is a second pin and is rejected: a mise
  configuration file or `.tool-versions` naming `python`; a `Pipfile`'s `python_version`; a
  `runtime.txt`; an `environment.yml` listing `python`; a `python` entry under
  `[tool.poetry.dependencies]` or `[tool.pixi]`; a `FROM python:` line; a devcontainer image
  `python:`; an `actions/setup-python` `python-version` or `python-version-file` in any tracked
  GitHub Actions file; an `astral-sh/setup-uv` `python-version`; `UV_PYTHON` set in a mise
  `[env]`, a workflow `env:`, or a recipe or step line; uv's `--python` or `-p`, through `uvx` as
  through `uv`, on a recipe, step or `RUN` line; an image whose name or tag names Python (`python:`
  under any registry, a `uv:python3.13-…` tag, a `devcontainers/python` image) in a `FROM`, a
  `COPY --from=`, a compose `image:`, a workflow `container:` or `services:` entry, or a
  devcontainer `image`; a devcontainer `python` feature; a `.prototools` naming `python`.
  `requires-python` states a floor and passes.
- **PY-8.** `S101` is ignored because tests are written with `assert`. `S603` is ignored because it
  fires on every subprocess call and cannot tell a safe one from an unsafe one; the rules for
  running a shell and for building a command from input stay, and CodeQL traces whether input
  reaches a command. `S607` is ignored because it fires on every command started by name, and the
  checks run with the pinned tools first on the `PATH`, so the name resolves to the pinned tool.
- **PY-9.** No `source` or `omit` is set in the shipped file: the run measures with `--source=.`
  and the files to report are handed to the report, so a file no test imports counts as
  unreached. `fail_under = 100` is how the tool fails any unreached line or branch. `exclude_lines` holds two patterns, matched by their text, as a departure from LANG-5:
  an `if TYPE_CHECKING:` or `if typing.TYPE_CHECKING:` line, which excludes the block only a type
  checker reads; and a stub body `...` on the line that ends its signature, which excludes a body
  that never runs. A `...` on a line of its own is not excluded, so it cannot hide an untaken
  branch. No comment pattern is held, so `# pragma: no cover` counts its line, and
  `partial_branches = []` does the same for `# pragma: no branch`.
- **PY-11.** No tool decides this, and review holds it: Raises lists the errors relevant to the
  interface (Google §3.8): those the function raises or lets propagate that a caller can act on;
  none that is impossible; none that only API misuse raises. pydoclint's Raises checks
  (`DOC501` to `DOC503`) are off because none separates an error that propagates from one that
  cannot be raised, and ruff's `DOC501` would require documenting what §3.8 says not to. Looked
  for: pydoclint 0.12.0's Raises checks and ruff's `DOC501`.
- **PY-13.** No tool decides these parts of PEP 8, PEP 257 and Google §3.8, and review holds them:
  whether a name is descriptive; whether an abbreviation in a class name is an acronym, written in
  capitals; whether a module-level name is a constant, and so written in capitals; whether an
  attribute is public; whether a docstring lists what PEP 257 asks of a module, class or script
  docstring, states a function's side effects and restrictions, and says more than the name or
  type it describes; and a docstring's grammar. They are judgements of meaning. Looked for: ruff
  0.17.8, every rule read; pycodestyle 2.15.0; pylint 4.2.1; pydoclint 0.12.0; flake8-docstrings
  1.7.0; docformatter 1.7.8; refurb 2.3.1; codespell 2.4.3 and typos 1.53.0, which decide spelling
  and not grammar.
- **PY-6 and PY-10.** No tool decides the install rows, and review holds them, an install by a
  command a Python or shell script builds at run time included, since no static tool decides what a
  program will build when it runs or what a name is bound to. Looked for: Python's `ast` and
  shfmt 3.15.0's syntax tree, which read a command written as a literal and not one held in a name
  or a variable.

Source: the documentation of each tool; `ruff format` holds PEP 8's indentation, whitespace,
blank-line and trailing-comma parts, since ruff's `E1`, `E2` and `E3` rules are preview and not
used; the ruff documentation for which published standard each rule family implements (`E`, `W`:
pycodestyle, PEP 8; `N`: pep8-naming; `D`: pydocstyle, PEP 257; `ANN`: flake8-annotations; `S`:
flake8-bandit; `C901`: McCabe).
