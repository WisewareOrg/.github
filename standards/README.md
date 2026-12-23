# Language standards

The organization's standard for each language it accepts, as the
[software development plan](../PROCESS.md) requires (COD-1). Each names the published coding
standard for the language and the tools and settings that enforce it. The tools run in the shared
checks of [wise-ci](https://github.com/WisewareOrg/wise-ci): a repository runs them all through
one entry and states what they need to know about it in one file, `wise-ci.toml`.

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
  unchanged apart from the names of its own paths. A repository adds no rule, turns no rule off
  and exempts no file. A single finding may still be recorded where it occurs, with its reason
  (the plan's COD-3 and SEC-2), in a form LANG-11 states.
- **LANG-3, toolchain.** A repository pins one exact version of the language's toolchain, and the
  automated dependency update keeps it at the latest stable release. The toolchain is what
  compiles or runs the language's code; a tool that checks, formats, tests or installs code is
  pinned under LANG-4. The pin is one tracked place, and the checks and the measured tests run the
  version it names. Any other tracked file that names the toolchain, at a version or at none, in a
  form a version manager, a build or a container build reads, is a second pin and fails, even at
  an equal value. A declaration of the versions the code supports selects nothing and is not a
  pin. Each language standard's LANG-3 row names the pin and the forms that fail.
- **LANG-4, pins.** Every tool a standard names is pinned to an exact version (the plan's COD-4).
- **LANG-5, coverage.** Coverage counts the unit, integration and contract tests; the system
  tier tests the product as built for release and is not measured (the plan's TST-14). Every
  other line of code, tests included, that no measured test reaches fails, with no percentage to
  meet (TST-15, TST-16). A comment that excludes code from coverage is not used, and the tool's
  support for one is turned off where it can be.
- **LANG-6, complexity.** The cyclomatic complexity of a function is at most 15, except where a
  language standard says otherwise.
- **LANG-7, line length.** A line is at most 120 characters, counted as Unicode code points
  without its line terminator, except where a language standard sets no limit. A longer line is
  allowed only when it ends in one item that holds no space or tab, and what comes before that
  item is at most 120 characters.
- **LANG-8, proof.** A setting stated in a standard is relied on once the check that applies it
  has been seen to fail and to pass (the plan's CHK-2).
- **LANG-9, where tests are.** A test file is named with a test postfix its language's standard
  names, and a unit test sits beside the unit it tests. A repository states
  where its system tests are, in its `wise-ci.toml`; no rule sets any other location.
- **LANG-10, encoding.** Every tracked file in an accepted language is UTF-8.
- **LANG-11, records.** A finding is recorded in one of these forms, each naming the one finding
  and giving its reason:
  - inline, on the line of the finding: the tool's own documented form where it has one
    (`#nosec <rule> -- <reason>`, `// eslint-disable-next-line <rule> -- <reason>`,
    `# shellcheck disable=<code> # <reason>`), and otherwise the record followed by
    ` -- <reason>` (`# noqa: <code> -- <reason>`, `// NOLINT(<check>) -- <reason>`,
    `# zizmor: ignore[<audit>] -- <reason>`, `# gitleaks:allow -- <reason>`). A
    `.gitleaksignore` entry has its reason on a `#` line directly above it;
  - for a CodeQL alert, its dismissal with a comment giving the reason. A security alert is
    dismissed as a false positive, used in tests or mitigated, with the reason it cannot be
    exploited, and never as won't fix;
  - for a known vulnerability in a dependency, an entry in the repository's `wise-ci.toml` naming
    the advisory, the package and the reason it cannot be exploited. An entry that matches no
    finding fails.

Source: NPR 7150.2D §3.7.5 (SWE-220), which requires safety-critical components to "have a
cyclomatic complexity value of 15 or lower"; the Go specification, "Source code is Unicode text
encoded in UTF-8", and PEP 3120, which makes UTF-8 Python's source encoding; the plan's SEC-2,
which admits two outcomes for a security finding, fixed or shown not exploitable, so won't fix
records neither. Organization decisions: LANG-2; LANG-3; LANG-6's application of that figure to
all code; LANG-7, whose exception is for an item that cannot be split, such as a URL; LANG-9;
LANG-10's application to every accepted language; LANG-11's forms; and the list of accepted
languages.

No tool decides these, and review holds them: whether a record's reason is true, and whether a
security dismissal's comment shows why the flaw cannot be exploited (a check decides that the
reason is there); that a unit test sits beside its own unit, since a check cannot tell a unit test
from an integration test, which has no single unit; and which tier a test belongs to (the plan's
TST-3). That a pin is the latest stable release is the automated update's duty, and no check
compares it with the newest release.
