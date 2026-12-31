# Language standards

The organization's standard for each language it accepts, as the
[software development plan](../PROCESS.md) requires (COD-1). Each names the published coding
standard for the language and the tools and settings that enforce it. The tools run in the shared
checks of [wise-ci](https://github.com/WisewareOrg/wise-ci): a repository runs them all through
one entry and states what they need to know about it in one file, `wise-ci.toml`. A tool the shared
checks run uses the configuration they ship and not the repository's own, except that a C or C++
build is the repository's own `[cpp] test` command and each TypeScript project's `tsconfig.json` is
extended by the shipped options. Its exit status is the verdict, except CodeQL: its job fails only
on an execution error, and a finding gates through the repository ruleset's code-scanning rule; and
cppcheck, whose results the shared checks hold to a severity and a list of CWEs, and, for an
uncalled function and an analysis that ended early, to a location in a tracked file. The shared checks
read these keys of `wise-ci.toml`: `[tests] product-code` and `[tests] test-code`, the statements of
product code and of code that is not product code that LANG-17's rows name; `[cpp] test`, which CXX-8
names; and `[cpp] compile-commands`, `[cpp] flight`, `[tests] system` and the `[[advisory]]` table,
which no rule names and which the rows that need them define; the two `[tests]` statements and
`[tests] system` are read by the Python and TypeScript checks alone, and the `[[advisory]]` table by
the Python check alone. A C or C++
repository whose `wise-ci.toml` states no `[cpp]` key a step needs is not judged, which fails its run, except that no `[cpp] flight` is a
repository with no flight code, which passes. A rule that names another key says in its row that
they do not read it. A C or C++ CodeQL leg is built by the `[cpp] test` command where `wise-ci.toml` states it,
and that command's failure fails that leg, which then uploads nothing for C and C++ on that commit; no rule names
that use of the key. The Tools rows describe wise-ci at commit
`<MERGE COMMIT OF THE wise-ci PULL REQUEST>`; a change to a check that a row describes moves that
commit and the row together, and the list below the Tools table says what holds that.

A row names the tool, with its settings, that decides its rule. A row whose tool the shared checks
run is held by that run. A row ending *Not run by the shared checks* names a tool, or a check's own
predicate, that decides the rule and that no step of the shared checks runs; after a colon, only the
part named is not run, and the rest of the row is run. A row whose tool cell reads Review is a
judgement of what code or text means, which no tool decides, and review holds it.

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
- **LANG-14, system tests.** A repository states where its system tests are, in its
  `wise-ci.toml`.
- **LANG-15, security dismissals.** A security alert is dismissed only as a false positive, used
  in tests or mitigated, with the reason it cannot be exploited.
- **LANG-16, stale dependency records.** A repository's `wise-ci.toml` holds no dependency entry
  that matches no finding.
- **LANG-17, test code.** Test code is the test files, a file its language's standard names as
  its test framework's, and a file whose path names it test code, a mock, a test helper or a
  fixture. Product code is the code the product ships, whatever imports or includes it; a
  repository's tooling in a language the product does not ship is not product code. A mock is
  named a mock. A repository states which of its files are product code whatever their name, such
  as a fixture that is the product, and which are not.

| Tool | Record | What holds its form and reason |
|---|---|---|
| ruff | `# noqa: <code> -- <reason>` | The check's own predicate; ruff `PGH004` and `RUF100` (python.md). The shared checks run `PGH004` and `RUF100`. Not run by the shared checks: the check's own predicate. |
| ty | `# ty: ignore[<rule>] -- <reason>` | The check's own predicate; ty's `unused-ignore-comment` and `blanket-ignore-comment` (python.md). The shared checks run those two rules. Not run by the shared checks: the check's own predicate. |
| golangci-lint | `//nolint:<linter> // <reason>` | nolintlint (go.md) |
| gosec | `#nosec <rule> -- <reason>` | gosec's `nosec-require-rules` and `nosec-require-justification` (go.md) |
| ESLint and its plugins | `// eslint-disable-next-line <rule> -- <reason>` | eslint-comments (typescript.md) |
| ShellCheck | `# shellcheck disable=<code> # <reason>` | The check's own predicate (shell.md). Not run by the shared checks. |
| clang-tidy | `// NOLINT(<check>) -- <reason>` or `// NOLINTNEXTLINE(<check>) -- <reason>` | The check's own predicate (cpp.md). Not run by the shared checks. |
| zizmor | `# zizmor: ignore[<audit>] -- <reason>` | The check's own predicate; an ignore that suppresses no finding fails. The shared checks run zizmor, which honours the comment. Not run by the shared checks: the check's own predicate. |
| gitleaks | `# gitleaks` joined without a space to `:allow -- <reason>`, or a `.gitleaksignore` entry with its reason on a `#` line directly above it | The check's own predicate; an allow comment or an entry that matches no finding fails. The shared checks run gitleaks, which honours the marker and the entry. Not run by the shared checks: the check's own predicate. |
| CodeQL | The alert's dismissal, with a comment giving the reason; an alert on code that departs from a rule stated as a "shall", where the organization has accepted the departure as a decision recorded in a decision record, an issue or a pull request, is dismissed as won't fix, its comment opening "Departure from \<rule>, a shall, accepted as", giving the reason and naming that record; a security alert is not (LANG-15) | The code-scanning check: a dismissed alert whose comment is empty fails. Not run by the shared checks. Review holds the rest of the form: that a won't-fix dismissal is of an alert that is not a security alert, that its comment opens as the form gives, and that the record it names accepts the departure. |
| pip-audit, govulncheck, `npm audit`, osv-scanner | An entry in the repository's `wise-ci.toml` naming the advisory, the package and the reason it cannot be exploited | Each language's audit check: a vulnerability no entry names, and an entry with no reason, fail. The Python check reads the entry as an `[[advisory]]` table of `wise-ci.toml` with the keys `advisory`, `package` and `reason`, each a non-blank string, and passes each `advisory` to pip-audit's ignore option; `package` and `reason` are read by no tool, and an entry that lacks a key fails the step. govulncheck, `npm audit` and osv-scanner read no entry: the shared checks run each as it is, and a vulnerability fails whether or not an entry names it. Not run by the shared checks: the honouring of an entry by govulncheck, `npm audit` and osv-scanner. |

zizmor and gitleaks run over every repository, whatever its languages, so their forms, and when a
record of theirs suppresses nothing, are stated here. gitleaks honours its allow marker anywhere on
a line, in any file, so a line holding the marker whole is a record wherever it sits, prose and
tests included; a tracked file that only names the marker writes it in parts, as the gitleaks row
does.

Source: NPR 7150.2D §3.7.5 (SWE-220), which requires safety-critical components to "have a
cyclomatic complexity value of 15 or lower"; the Go specification, "Source code is Unicode text
encoded in UTF-8", and PEP 3120, which makes UTF-8 Python's source encoding; the plan's SEC-2,
which admits two outcomes for a security finding, fixed or shown not exploitable, so won't fix
records neither for a security finding. Organization decisions: LANG-2; LANG-3, under which a declaration of the
versions the code supports selects nothing and passes; LANG-12; LANG-6's application of that
figure to all code; LANG-7, whose exception is for an item that cannot be split, such as a URL;
LANG-9; LANG-13, which sets no other location for a test, and LANG-14, which leaves where a
repository's system tests are to the repository; LANG-10's application to every accepted
language; LANG-11's forms; LANG-15; LANG-16; LANG-17, under which a file's name, and not what
imports it, makes it test code, so code between two layers is product code whoever imports it;
LANG-17's definition of product code as the code the product ships;
and the list of accepted languages.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | Each language's toolchain check | The pin and the forms that fail are each language standard's LANG-3 row. Not run by the shared checks. |
| LANG-12 | Renovate, with the organization's shared preset | Opens a pull request for each stable release of a pinned toolchain; the pin is current once that pull request merges, and no check fails a pin whose update is left unmerged |
| LANG-9 | Each language's test runner | Each language standard's LANG-9 row. The shared checks run Python's, which collects `*_test.py` files only, and shell's, which runs `.bats` files only. They run a proxy for Go's, golangci-lint's `depguard` denying an import of `testing` outside a `*_test.go` file, and a proxy for C and C++'s, a search for a GoogleTest test macro opening a line in a file not named `*_test.*`; each finds a test by its content and not by its being run. TypeScript's step names to Playwright the tracked `*.spec.ts`, `*.spec.mts` and `*.spec.cts` files alone. Not run by the shared checks: the rest of TypeScript's, and a test of Go or of C and C++ that the proxy does not find. |
| LANG-10 | A UTF-8 decode, in each language's static check | A tracked file of the language that does not decode as UTF-8 fails. The shared checks run the system's `iconv`, not pinned, in the static check of each of the five languages over the files its patterns select: `*.py`; `*.go`; `*.ts`, `*.mts`, `*.cts` and `*.svelte`; `*.sh`, `*.bash` and `*.bats`; and C and C++ by suffix. A host without `iconv` is not judged, which fails their run. Not run by the shared checks: a tracked file of the language that those patterns do not select, such as a script found by its interpreter line and not by its suffix. |
| LANG-14 | Each language's coverage check | A repository holding a language that has a coverage check, whose `wise-ci.toml` states no system-test locations, fails, and an empty list (`system = []`) states that it has none; a stated location that holds no tracked file fails; a test under a stated location is not measured. The Python and TypeScript checks read `[tests] system`, each from the `wise-ci.toml` LANG-17's row names for that check, a list of strings, each a tracked file or a directory by whole path segments: no key and `system = []` state none, and a value that is not a list of strings, or an entry that matches no tracked file of any kind, fails them. The Python check leaves each location out of the measured run and runs those that hold a `.py` file apart, unmeasured. The TypeScript check leaves the tracked files under each out of its Vitest and Playwright runs and out of the files it counts, and does not run them: running them is left to a job of the repository's own, and no shared check reads whether one does. The Go, and C and C++ checks read no `system` key. Not run by the shared checks: a repository that states no locations failing; a stated location that holds no tracked file failing, in the Go, and C and C++ checks; the exclusion in those two; and the TypeScript system tests. |
| LANG-15 | The code-scanning check | A security alert dismissed as won't fix fails. Not run by the shared checks. |
| LANG-16 | Each language's audit check | An entry in `wise-ci.toml` that matches no finding in any tracked lock or module fails. The Python check reads the `[[advisory]]` entries (python.md, PY-5) and passes each to pip-audit, which accepts an entry that matches no finding and passes; no other audit step reads an entry. Not run by the shared checks. |
| LANG-17 | Python's and TypeScript's coverage steps | A file's path names it test code when `mock`, `mocks`, `test`, `tests`, `testing`, `fixture` or `fixtures`, in any case, is a word of its tracked path, the path's words being split at `/`, `.`, `_` and `-` and before an upper-case letter that follows a lower-case one: `labgrid_mock.py`, `mock/actuator/Actuator.cpp`, `mocks/Card.svelte`, `Card.mock.svelte`, `read-mock.ts`, `MockClock.hpp`, `_testing/repo.py`, `fixtures.py`, `tests/helpers.py`. A file the repository states as product code is product code whatever its path. Each step reads that statement from `[tests] product-code` of `wise-ci.toml`: a list of strings, each a tracked file or a directory by whole path segments; a value that is not a list of strings, or an entry that matches no tracked file of any kind, fails it. Each step reads `[tests] test-code` too, a list of the same form: a file under an entry is test code whatever its path, with `product-code` read first, and a file under an entry of both lists fails it; it is the one statement of a file that is not product code the steps read, so tooling the product does not ship is stated there, and is then neither measured nor told from test code. No check reads what the product ships: each step reads every other tracked file of its language whose path names no test code as product code, except that TypeScript's leaves out `*.d.ts`, `*.config.ts` and `*.spec.ts` files, and their `.mts` and `.cts` forms, unless they are stated under `product-code`; this departs from LANG-17, and from PY-7, for tooling not stated under `test-code`, which is measured, and for a `*.config.ts` file the product ships and the repository does not state under `product-code`, as well as its `.mts` and `.cts` forms, which is not measured and which nothing reports; a file under both `system` and `product-code` is not counted in TypeScript. TypeScript's step reads both keys from the `wise-ci.toml` at the repository's root. Python's runs per tracked `uv.lock` and reads both keys from the `wise-ci.toml` in that lock's directory, so an entry of the repository's root `wise-ci.toml` does not reach a lock in another directory, which departs from LANG-17 there: a file the root states as product code whose path names test code is not measured. Review holds which code the product ships. |
| LANG-17 | Each other language's coverage check, and cpp.md's CXX-1 row | A file's path names it test code when `mock`, `mocks`, `test`, `tests`, `testing`, `fixture` or `fixtures`, in any case, is a word of its tracked path, the path's words being split at `/`, `.`, `_` and `-` and before an upper-case letter that follows a lower-case one: `labgrid_mock.py`, `mock/actuator/Actuator.cpp`, `mocks/Card.svelte`, `Card.mock.svelte`, `read-mock.ts`, `MockClock.hpp`, `_testing/repo.py`, `fixtures.py`, `tests/helpers.py`. A file the repository states as product code is product code whatever its path. The shared checks run the words in gcovr's `--exclude` patterns for C and C++ and in go-test-coverage's `exclude.paths` for Go, patterns written apart from this row and from each other, and read no `[tests] product-code` or `[tests] test-code` for either; TypeScript's is the row above. No check reads what the product ships: for C, C++ and Go a tracked file whose path names no test code is read as product code, and a repository cannot state otherwise, which departs from LANG-17 for C, C++ and Go: a file the repository states as product code whose path names test code is not measured, and tooling the product does not ship whose path names none is. Not run by the shared checks: that those patterns agree with this row, the exclusion in cpp.md's CXX-1 row, and the statement of product code, of test code and of code that is not product code for C, C++ and Go. Review holds which code the product ships. |

No tool decides these, and review holds them, since each is a judgement of what code or text
means: whether a record's reason is true, and whether a security dismissal's comment shows why the
flaw cannot be exploited (a check decides that the reason is there); that a unit test sits beside
its own unit (LANG-13), since an integration test has no single unit and no test runner records a
test's tier; which tier a test belongs to (the plan's TST-3), and so whether every system test is
under a stated location (LANG-14); which code the product ships, and so whether a file a
repository states under `[tests] test-code` is not product code (LANG-17); whether a change to a
check that a Tools row describes moves the wise-ci commit named above and the row together, which
review does not see in an automated dependency update, since the plan's REV-4 accepts one without
review; and that a mock is named a mock, that a file whose path names it test code is test code,
and that the repository states each product file so named (LANG-17).
Looked for: a marker or convention of a test's tier in the tree (none), the test runners'
selection options (they say what runs, not its tier), and import heuristics (unsound, since the
lower tiers start the product as a child process).

That no install command, `PATH` change or wrapper selects a second toolchain (LANG-3) is held by
review, since those forms are open; each language standard's LANG-3 row names every form a check
decides. Looked for: the files mise, asdf, proto, pyenv, goenv, gvm, nvm and Volta read; the
package managers' manifests; the toolchains' setup actions; image names; and the toolchains' own
selection variables.
