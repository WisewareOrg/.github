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
- **PY-7, tests.** Tests are run by pytest, and coverage is measured by line and by branch.

Source: PEP 8, "Maximum Line Length", "Naming Conventions" and "Imports"; PEP 257, "All modules
should normally have docstrings, and all functions and classes exported by a module should also
have docstrings"; Google Python Style Guide §3.8; PEP 484 and the typing specification.
Organization decisions: a line of 120 characters, where PEP 8 says 79 and allows a team up to 99;
PY-2, since PEP 8 names no formatter; PY-3's extension to private and test functions, where PEP
257 covers public ones; PY-4's requirement to annotate, where PEP 484 leaves annotation optional;
PY-6; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| PY-1 | ruff, linter | `lint.select` holds `E`, `W`, `F`, `I`, `N`, `UP`, `B`, `SIM` |
| LANG-7 | ruff, linter | `line-length = 120`; `E501` fails a longer line |
| PY-2 | ruff, formatter | `ruff format --check`, defaults |
| PY-3 | ruff, linter | `lint.select` holds `D` and `D417`; `lint.pydocstyle.convention = "google"` |
| PY-3 | interrogate | `--fail-under 100` |
| PY-3 | pydoclint | `--style=google`; type hints in signatures and not in docstrings |
| PY-4 | ruff, linter | `lint.select` holds `ANN` |
| PY-4 | ty | `ty check`, default rules |
| PY-5 | ruff, linter | `lint.select` holds `S`; `lint.ignore = ["S101", "S603"]` |
| PY-5 | CodeQL | The Python analysis, in every repository that holds Python |
| PY-5 | pip-audit | Run against the lock; any vulnerability fails |
| LANG-6 | ruff, linter | `lint.select` holds `C901`; `lint.mccabe.max-complexity = 15` |
| PY-6 | uv | A committed `uv.lock`; runs use `--locked` |
| PY-7 | pytest | The test runner |
| PY-7, LANG-5 | coverage.py | `[run] branch = true`, `source` naming the repository's own packages, `patch = ["subprocess"]`, `parallel = true`; `coverage combine` over every tier; `[report] fail_under = 100` and `exclude_lines = []` |

- **PY-8.** `S101` is ignored because tests are written with `assert`. `S603` is ignored because it
  fires on every subprocess call and cannot tell a safe one from an unsafe one; the rules for
  running a shell and for building a command from input stay, and CodeQL traces whether input
  reaches a command.
- **PY-9.** `source` makes a file no test imports count as unreached. `patch` and `combine` count
  code a test reaches only by running the program. `fail_under = 100` is how the tool fails on any
  unreached line or branch. `exclude_lines = []` removes the default `# pragma: no cover`.

Source: the documentation of each tool; the ruff documentation for which published standard each
rule family implements (`E`, `W`: pycodestyle, PEP 8; `N`: pep8-naming; `D`: pydocstyle, PEP 257;
`ANN`: flake8-annotations; `S`: flake8-bandit; `C901`: McCabe).
