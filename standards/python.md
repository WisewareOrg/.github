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
  framework's file (LANG-17). Where no tracked Python file is product code (LANG-17), no coverage
  judgement is made, and a measured run that collects no test passes.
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
argument annotated `Any` fails; PY-6; PY-7's postfix; PY-7's case of no product code; PY-9's two patterns; PY-10; PY-12, which
takes the `env` form of the two §3.7 allows, so a script a test starts runs the interpreter the run
resolves, and which allows `#!/usr/bin/env -S uv run --script`, a form §3.7 does not give; and the
choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | uv | One exact `X.Y.Z` in a single root `.python-version`, which uv reads in CI and locally, so the checks and the measured tests run that version; the forms that fail are below. Not run by the shared checks: the forms that fail. |
| PY-1 | ruff, linter | `lint.select` holds `E`, `W`, `F`, `I`, `N`, `UP`, `B`, `SIM` |
| LANG-7 | A line-length count | A line longer than 120 characters fails, except as LANG-7 allows; ruff's `line-length = 120`, with `E501` ignored, since the count is the rule's one holder. The shared checks run one search expression over every tracked `*.py` file, which fails a line of more than 120 code points that does not end in one item holding no space or tab with at most 120 characters before it. The shipped `ruff.toml` ignores `E501`, as this row states, so the search is the one holder. Not run by the shared checks: a line over the limit that a NUL byte splits into two lines each within it. |
| PY-2 | ruff, formatter | `ruff format --check`, defaults |
| PY-3 | ruff, linter | `lint.select` holds `D` and `D417`; `lint.pydocstyle.convention = "google"` |
| PY-3 | interrogate | `--fail-under 100`; `ignore-overloaded-functions = true`, since ruff's `D418` forbids a docstring on an `@overload` stub |
| PY-3 | pydoclint | `--style=google`; type hints in signatures and not in docstrings; `skip-checking-raises = true` |
| PY-4 | ruff, linter | `lint.select` holds `ANN` |
| PY-4 | ty | `ty check`, default rules; `[terminal] error-on-warning = true`; `[analysis] respect-type-ignore-comments = false`; `[rules]` `unused-ignore-comment` and `blanket-ignore-comment` at `error` |
| COD-3 | The check's own predicate | A `# ty: ignore[<rule>]` with no ` -- <reason>` after it fails. Not run by the shared checks. |
| PY-5 | ruff, linter | `lint.select` holds `S`; `lint.ignore = ["E501", "S101", "S603", "S607"]` |
| PY-5 | CodeQL | The Python analysis, in every repository that holds Python |
| PY-5 | pip-audit | Run against every tracked `uv.lock`, with PyPI's advisory service (`-s pypi`); any vulnerability fails. The shared checks run it so, with one `--ignore-vuln` for the `advisory` of each `[[advisory]]` entry of the `wise-ci.toml` beside the `uv.lock`; `package` and `reason` are read by no tool, and an entry that lacks a non-blank string `advisory`, `package` or `reason`, or whose `advisory` holds whitespace, fails the step naming it. A vulnerability no entry names still fails. Not run by the shared checks: that an entry matches a finding, since pip-audit accepts an advisory the locked dependencies no longer have and the step passes. |
| LANG-6 | ruff, linter | `lint.select` holds `C901`; `lint.mccabe.max-complexity = 15` |
| COD-3 | ruff, linter | `lint.select` holds `PGH004`, so a `# noqa` names its rule, and `RUF100`, so a `# noqa` that suppresses nothing fails |
| PY-6 | uv | Each project's `uv.lock` is committed at its workspace root and current with its `pyproject.toml` (`uv lock --check`); a tracked `uv.lock` that belongs to no project fails. No tracked recipe, workflow step, Dockerfile `RUN` line or script changes the lock: `uv lock` without `--check`, `uv add`, `uv remove`, and any uv command with `--upgrade`, `-U`, `--upgrade-package` or `-P` fail. Not run by the shared checks: the lock committed at its workspace root, a lock that belongs to no project, and the commands that change the lock. |
| PY-6, PY-10 | The check's own predicate | An install of the project by `pip install`, `pip3 install`, `python -m pip install`, `python3 -m pip install` or `uv pip install` in a tracked Dockerfile `RUN` line, recipe, workflow step, shell script or Python script fails, since it bypasses the lock and can install development dependencies. A target is the project when it is a path to a tracked uv project, from the repository root or, in a script, from the script's own directory, or names a tracked uv project's `[project] name`; a target that is not a literal fails, whatever it holds at run time, as in `["pip", "install", path]` or `pip install $TARGET`. A command whose leading word is not a literal is not an install and passes, as `$PIP install` does. In a Python script the check reads a call to `subprocess.run`, `call`, `check_call`, `check_output` or `Popen`, written `subprocess.<name>` or imported from `subprocess`, and a call to `os.system`, by its first positional argument alone: a list literal, whose elements are words (a string as written, a leading `sys.executable` as `python`, any other element not a literal), or one string constant, read as shell text, in which a `$VAR` or `$(...)` word is not a literal. Any other first argument (a variable, an f-string, a concatenation, a `.format()` call, a tuple, an `args=` keyword) gives no command and is not read, and neither is a call to `os.popen`, `os.exec*`, `os.spawn*`, `asyncio.create_subprocess_exec`, `asyncio.create_subprocess_shell`, `subprocess.getoutput` or `subprocess.getstatusoutput`, one through a module alias, `from os import system`, or a variable holding the function; the value of `-r` is skipped and its file is never opened. A Python file that does not parse is skipped here and fails the Python check. Not run by the shared checks. |
| PY-10 | The check's own predicate | A Dockerfile `RUN` line that runs `uv sync` without `--no-dev` fails. Not run by the shared checks. |
| PY-12 | The check's own predicate | A tracked Python file whose first line is an interpreter line that does not start `#!/usr/bin/env ` fails. Not run by the shared checks. |
| PY-7 | pytest | The test runner. The shared checks run it per tracked `uv.lock`; a tracked `.py` file under no `uv.lock` is not judged, which fails their run. |
| LANG-9 | pytest | `python_files = *_test.py`: a test file named otherwise is not collected, so the code it tests reads unreached. The shared checks run pytest with that option. Not run by the shared checks: a test file named otherwise that the coverage step reads as test code (README.md's LANG-17 row), such as `test_foo.py` or one under `tests/`, which is neither run nor failed (the coverage row below). |
| PY-7, LANG-5 | coverage.py | `[run] branch = true`, `patch = ["subprocess"]`; `[report] exclude_lines` with PY-9's two patterns and no other, `partial_branches = []`, `fail_under = 100`; reported over every tracked Python file of product code outside the stated system-test locations. The shared checks report over every tracked `.py` file they read as product code (README.md's LANG-17 row, with its departures): a file whose path names it test code under LANG-17 is not, unless `[tests] product-code` states it, and a file under an entry of `[tests] test-code` is test code whatever its path, with `product-code` read first. They read `[tests] system` too: each stated location that holds a tracked `.py` file is passed to the measured pytest run as `--ignore`, and a second, unmeasured pytest run over those locations follows, whose failure, collecting no test included, fails the step. The step runs per tracked `uv.lock`, over the tracked `.py` files under its directory. Where it reads none of them as product code (PY-7's case, applied per `uv.lock` directory), the measured run still runs under coverage and its failure fails the step, but no report is made and that run collecting no test (pytest's exit status 5) passes. The step makes PY-7's case per `uv.lock` directory, which departs from PY-7 where a tracked `.py` file under another `uv.lock`'s directory is product code: a directory holding none is given no coverage judgement, and its measured run that collects no test passes. With a product file under the `uv.lock`'s directory, a measured run that collects no test fails. Whether or not the directory holds product code, a test that neither pytest run collects or selects runs nowhere in the shared checks: one a repository's own `addopts`, `testpaths` or `collect_ignore` leaves out, and one in a file not named `*_test.py` that the step reads as test code (the LANG-9 row), which is not measured either. The step then passes where the tests it runs pass and reach every line and branch of product code, or where the directory holds none, which departs from the plan's TST-7: a release can be cut from a revision on which those tests have not passed. A test file not named `*_test.py` that the step reads as product code is reported, its own tests unreached. A value of any of the three keys that is not a list of strings, an entry that matches no tracked file of any kind, and a file under an entry of both `product-code` and `test-code` each fail the step naming it. A repository that states no `system` location has none left out, so a test of any tier that pytest runs counts toward the measure. Review holds that a `test-code` entry is not product code (README.md's review list). |
| LANG-5 | Review | That the measured run holds no system-tier test (the plan's TST-14), since no tool reads a test's tier |

- **LANG-3 for Python.** The toolchain is the interpreter; uv, which selects and installs it, is
  a tool under LANG-4. Each of these, tracked anywhere, is a second pin and fails: a mise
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
- **PY-9.** No `source` or `omit` is set: the files to report are handed to coverage.py, so a file
  no test imports counts as unreached. `fail_under = 100` is how the tool fails any unreached line
  or branch. `exclude_lines` holds two patterns, matched by their text, as a departure from LANG-5:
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
- **PY-6 and PY-10.** No tool decides this, and review holds it: an install of the project by a
  command a Python or shell script builds at run time, and by a Python call the install row names
  as not read, since no static tool decides what a program will build when it runs or what a name
  is bound to. Looked for: Python's `ast` and shfmt 3.15.0's syntax tree, which read a command
  written as a literal and not one held in a name or a variable.

Source: the documentation of each tool; `ruff format` holds PEP 8's indentation, whitespace,
blank-line and trailing-comma parts, since ruff's `E1`, `E2` and `E3` rules are preview and not
used; the ruff documentation for which published standard each rule family implements (`E`, `W`:
pycodestyle, PEP 8; `N`: pep8-naming; `D`: pydocstyle, PEP 257; `ANN`: flake8-annotations; `S`:
flake8-bandit; `C901`: McCabe).
