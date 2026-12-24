# Language standards

The organization's standard for each language it accepts, as the
[software development plan](../PROCESS.md) requires (COD-1). Each names the published coding
standard for the language and the tools and settings that enforce it. The tools run in the shared
checks of [wise-ci](https://github.com/WisewareOrg/wise-ci): a repository runs them all through
one entry, and each tool's exit status is the verdict. A repository states which of its files are
product code in one file, `wise-ci.toml`, under `[tests] product-code`, the only key the checks
read. A rule that no tool run decides is held by review, and its row names Review as its tool.

| Language | Standard |
|---|---|
| Python | [`python.md`](python.md) |
| Go | [`go.md`](go.md) |
| TypeScript, with Svelte components | [`typescript.md`](typescript.md) |
| C and C++ | [`cpp.md`](cpp.md) |
| Shell | [`shell.md`](shell.md) |

Build and configuration languages (BitBake, FPP, CMake, Just, Dockerfile) have no standard of
their own.

## Rules for every language

Each language standard applies these and does not restate them.

- **LANG-1, scope.** A standard applies to every tracked file in its language, in every
  repository, tests included, unless a rule says otherwise.
- **LANG-2, one configuration.** Every repository uses the settings its language standard states,
  unchanged apart from the names of its own paths: it adds no rule, turns no rule off and exempts
  no file.
- **LANG-3, toolchain.** A repository names one exact version of each language's toolchain in one
  tracked place, and no other tracked file selects that toolchain, at any version. The toolchain
  is what compiles or runs the language's code; a tool that checks, formats, tests or installs
  code is pinned under LANG-4.
- **LANG-4, pins.** Every tool a standard names is pinned to an exact version (the plan's COD-4).
- **LANG-5, coverage.** Coverage counts the unit, integration and contract tests; the system tier
  tests the product as built for release and is not measured (the plan's TST-14). Product code
  (LANG-17) that no measured test reaches fails, with no percentage to meet (TST-15, TST-16), except
  where a language standard states a departure. A comment that excludes code from coverage is not
  used, and the tool's support for one is turned off where it can be.
- **LANG-6, complexity.** The cyclomatic complexity of a function is at most 15, except where a
  language standard says otherwise.
- **LANG-7, line length.** A line is at most 120 characters, counted as Unicode code points
  without its line terminator, except where a language standard sets no limit. A longer line is
  allowed only when it ends in one item that holds no space or tab, and what comes before that
  item is at most 120 characters.
- **LANG-8, proof.** A setting stated in a standard is relied on once the check that applies it
  has been seen to fail and to pass (the plan's CHK-2).
- **LANG-9, test names.** A test file is named with a test postfix its language's standard names.
- **LANG-10, encoding.** Every tracked file in an accepted language is UTF-8.
- **LANG-11, records.** A finding that is not fixed is recorded in the form the table below gives
  its tool, naming the one finding and giving its reason (the plan's COD-3). A tool the table does
  not list has no record form, and its finding is fixed.
- **LANG-12, toolchain updates.** Each toolchain pin is kept at the toolchain's latest stable
  release.
- **LANG-13, unit tests.** A unit test sits beside the unit it tests.
- **LANG-14, system tests.** A repository states where its system tests are.
- **LANG-15, security dismissals.** A security alert is dismissed only as a false positive, used
  in tests or mitigated, with the reason it cannot be exploited.
- **LANG-16, stale dependency records.** A repository's `wise-ci.toml` holds no dependency entry
  that matches no finding.
- **LANG-17, test code.** Test code is the test files, a file its language's standard names as
  its test framework's, and a file whose path names it test code, a mock, a test helper or a
  fixture; all other code is product code, whatever imports or includes it. A mock is named a mock.
  A repository states which of its files are product code whatever their name, such as a fixture
  that is the product, in `[tests] product-code` of its `wise-ci.toml`: each entry is a tracked file,
  or a directory by whole path segments.

| Tool | Record | What holds its form and reason |
|---|---|---|
| ruff | `# noqa: <code> -- <reason>` | ruff `PGH004` and `RUF100` (python.md) hold that a `# noqa` names its code and suppresses a finding; review holds its reason |
| ty | `# ty: ignore[<rule>] -- <reason>` | ty's `unused-ignore-comment` and `blanket-ignore-comment` (python.md) hold that a `# ty: ignore` names its rule and suppresses a finding; review holds its reason |
| golangci-lint | `//nolint:<linter> // <reason>` | nolintlint (go.md) |
| gosec | `#nosec <rule> -- <reason>` | gosec's `nosec-require-rules` and `nosec-require-justification` (go.md) hold that a `#nosec` names its rule and gives its reason; review holds that it suppresses a finding |
| ESLint and its plugins | `// eslint-disable-next-line <rule> -- <reason>` | eslint-comments and ESLint's `reportUnusedDisableDirectives` (typescript.md) |
| ShellCheck | `# shellcheck disable=<code> # <reason>` | Review (shell.md) |
| clang-tidy | `// NOLINT(<check>) -- <reason>` or `// NOLINTNEXTLINE(<check>) -- <reason>` | Review (cpp.md); the shared checks do not run clang-tidy |
| zizmor | `# zizmor: ignore[<audit>] -- <reason>` | Review: zizmor honours the comment, and review holds that it suppresses a finding and gives its reason |
| gitleaks | `# gitleaks` joined without a space to `:allow -- <reason>`, or a `.gitleaksignore` entry with its reason on a `#` line directly above it | Review: gitleaks honours the marker and the entry, and review holds that each matches a finding and gives its reason |
| CodeQL | The alert's dismissal, with a comment giving the reason | Review: no check reads a dismissal's comment |
| pip-audit, govulncheck, `npm audit`, osv-scanner | None: no key of `wise-ci.toml` records an advisory, so a finding is fixed | The tool's exit status |

zizmor and gitleaks run over every repository, whatever its languages, so their forms, and when a
record of theirs suppresses nothing, are stated here. gitleaks honours its allow marker anywhere on
a line, in any file, so a line holding the marker whole is a record wherever it sits, prose and
tests included; a tracked file that only names the marker writes it in parts, as the gitleaks row
does.

Source: NPR 7150.2D §3.7.5 (SWE-220), which requires safety-critical components to "have a
cyclomatic complexity value of 15 or lower"; the Go specification, "Source code is Unicode text
encoded in UTF-8", and PEP 3120, which makes UTF-8 Python's source encoding; the plan's SEC-2,
which admits two outcomes for a security finding, fixed or shown not exploitable, so won't fix
records neither. Organization decisions: LANG-2; LANG-3, under which a declaration of the
versions the code supports selects nothing and passes; LANG-12; LANG-6's application of that
figure to all code; LANG-7, whose exception is for an item that cannot be split, such as a URL;
LANG-9; LANG-13, which sets no other location for a test, and LANG-14, which leaves where a
repository's system tests are to the repository; LANG-10's application to every accepted
language; LANG-11's forms; LANG-15; LANG-16; LANG-17, under which a file's name, and not what
imports it, makes it test code, so code between two layers is product code whoever imports it;
and the list of accepted languages.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | Review | The pin and the forms that are rejected are each language standard's LANG-3 row |
| LANG-12 | Renovate, with the organization's shared preset | Opens a pull request for each stable release of a pinned toolchain; the pin is current once that pull request merges, and no check fails a pin whose update is left unmerged |
| LANG-9 | Review | Each language standard's LANG-9 row |
| LANG-10 | Review | A tracked file of the language that does not decode as UTF-8 is rejected |
| LANG-14 | Review | Where the repository states its system tests, and that each stated location holds a tracked file; no key of `wise-ci.toml` holds the locations, and no coverage step leaves out a test under one |
| LANG-15 | Review | A security alert dismissed as won't fix is rejected; no check reads a dismissal |
| LANG-16 | Review | `wise-ci.toml` holds no dependency entry (its one key is `[tests] product-code`), so none matches no finding; a dependency entry added to it is rejected |
| LANG-17 | Python's coverage step | A file's path names it test code when `mock`, `mocks`, `test`, `tests`, `testing`, `fixture` or `fixtures`, in any case, is a word of its tracked path, the path's words being split at `/`, `.`, `_` and `-` and before an upper-case letter that follows a lower-case one: `labgrid_mock.py`, `mock/actuator/Actuator.cpp`, `mocks/Card.svelte`, `Card.mock.svelte`, `read-mock.ts`, `MockClock.hpp`, `_testing/repo.py`, `fixtures.py`, `tests/helpers.py`; a `conftest.py` is test code too. A `[tests] product-code` entry, a tracked file or a directory by whole path segments, is product code whatever its path; a value that is not a list of strings, or an entry that matches no tracked `.py` file, fails the step |
| LANG-17 | Review | In Go, TypeScript, C and C++ and shell: that a file whose path names it test code is test code, and that each product file so named is stated in `[tests] product-code`; no step of those languages reads either |

No tool decides these, and review holds them, since each is a judgement of what code or text
means: whether a record's reason is true, and whether a security dismissal's comment shows why the
flaw cannot be exploited (a tool decides that the reason is there only where the record table says
so); that a unit test sits beside its own unit (LANG-13), since an integration test has no single
unit and no test runner records a test's tier; which tier a test belongs to (the plan's TST-3), and so whether every system test is
under a stated location (LANG-14); and that a mock is named a mock, that a file whose path names
it test code is test code, and that the repository states each product file so named (LANG-17).
Looked for: a marker or convention of a test's tier in the tree (none), the test runners'
selection options (they say what runs, not its tier), and import heuristics (unsound, since the
lower tiers start the product as a child process).

That no install command, `PATH` change or wrapper selects a second toolchain (LANG-3) is held by
review, as is every other form; each language standard's LANG-3 row names the forms a reviewer
rejects. Looked for: the files mise, asdf, proto, pyenv, goenv, gvm, nvm and Volta read; the
package managers' manifests; the toolchains' setup actions; image names; and the toolchains' own
selection variables.
