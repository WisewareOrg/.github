# Python standard

How Python is written in WisewareOrg, and the tools that enforce it. It applies to every tracked
Python file in every repository, tests included. The
[software development plan](../PROCESS.md) requires it (COD-1). Each rule names the published
source it comes from, or is marked as an organization decision.

## Published standards

| Subject | Standard |
|---|---|
| Layout, naming, imports | PEP 8, *Style Guide for Python Code* |
| Docstrings | PEP 257, *Docstring Conventions*; the Google Python Style Guide §3.8 for the format of arguments, returns and raised errors |
| Types | PEP 484, *Type Hints*, and the Python typing specification |
| Security | The OpenSSF *Secure Coding Guide for Python*, v1.0.0 |

## Rules

- **PY-1, style.** Code follows PEP 8 for layout, naming and imports.
- **PY-2, line length.** A line is at most 120 characters.
- **PY-3, format.** Code is formatted by the formatter, and never by hand.
- **PY-4, docstrings.** Every module, class, function and method has a docstring, in the Google
  format. A docstring documents every argument, and gives no types: the signature holds them.
- **PY-5, types.** Every function and method annotates each argument and its return, and the code
  passes the type checker.
- **PY-6, security.** Code follows the OpenSSF guide. Its findings are fixed, or recorded at the
  line with the reason the finding cannot be exploited (the plan's SEC-2).
- **PY-7, complexity.** The cyclomatic complexity of a function is at most 15.
- **PY-8, interpreter.** A repository pins one exact interpreter version, and the automated
  dependency update keeps it at the latest stable release. Code is written for that version.
- **PY-9, dependencies.** Dependencies are locked in a committed lock file, and every run uses the
  lock as committed.
- **PY-10, coverage.** Coverage is measured by line and by branch (the plan's TST-14).
- **PY-11, one configuration.** Every repository uses the settings below, unchanged. A repository
  adds no rule, ignores no rule and exempts no file.

Source: PEP 8, "Maximum Line Length", "Naming Conventions" and "Imports"; PEP 257, "All modules
should normally have docstrings, and all functions and classes exported by a module should also
have docstrings"; Google Python Style Guide §3.8; PEP 484 and the typing specification; the OpenSSF
*Secure Coding Guide for Python*; NPR 7150.2D SWE-220 for the complexity figure of 15.
Organization decisions: PY-2, where PEP 8 says 79 characters and allows a team up to 99; PY-5's
requirement to annotate, where PEP 484 leaves annotation optional; PY-4's extension to private
functions; PY-8; PY-11.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| PY-1 | ruff, linter | Rule families `E`, `W`, `F`, `I`, `N`, `UP`, `B`, `SIM` |
| PY-2 | ruff | `line-length = 120` |
| PY-3 | ruff, formatter | Defaults |
| PY-4 | ruff, linter | Rule family `D` with `D417`; `pydocstyle.convention = "google"` |
| PY-4 | interrogate | Every docstring present: `--fail-under 100` |
| PY-4 | pydoclint | `--style=google`, types in signatures and not in docstrings |
| PY-5 | ruff, linter | Rule family `ANN` |
| PY-5 | ty | Default rules |
| PY-6 | ruff, linter | Rule family `S`, without `S101` and `S603` |
| PY-6 | CodeQL | The Python analysis, in every repository that holds Python |
| PY-7 | ruff, linter | `C901` with `mccabe.max-complexity = 15` |
| PY-8, PY-9 | uv | A committed `uv.lock`; runs use `--locked` |
| PY-10 | coverage.py | `branch = true` |

- **PY-12.** Each tool is pinned to an exact version, in the shared check that runs it.
- **PY-13.** `S101` is left out because tests are written with `assert`. `S603` is left out because
  it fires on every subprocess call and cannot tell a safe one from an unsafe one; the rules for
  running a shell and for building a command from input stay, and CodeQL traces whether input
  reaches a command.

Source: the ruff documentation, for which published standard each rule family implements (`E`, `W`:
pycodestyle, PEP 8; `N`: pep8-naming; `D`: pydocstyle, PEP 257; `ANN`: flake8-annotations; `S`:
flake8-bandit; `C901`: McCabe). Organization decisions: the choice of each tool, and PY-13.
