# Language standards

The organization's standard for each language it accepts, as the
[software development plan](../PROCESS.md) requires (COD-1). Each names the published coding
standard for the language and the tools and settings that enforce it.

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
  (the plan's COD-3 and SEC-2).
- **LANG-3, toolchain.** A repository pins one exact version of the language's toolchain, and the
  automated dependency update keeps it at the latest stable release.
- **LANG-4, pins.** Every tool a standard names is pinned to an exact version (the plan's COD-4).
- **LANG-5, coverage.** Coverage counts the unit, integration and contract tests; the system
  tier tests the product as built for release and is not measured (the plan's TST-14). Code no
  measured test reaches fails, with no percentage to meet (TST-15, TST-16). A comment that
  excludes code from coverage is not used, and the tool's support for one is turned off where it
  can be.
- **LANG-6, complexity.** The cyclomatic complexity of a function is at most 15, except where a
  language standard says otherwise.
- **LANG-7, line length.** A line is at most 120 characters, in every language whose standard
  sets a line length.
- **LANG-8, proof.** A setting stated in a standard is relied on once the check that applies it
  has been seen to fail and to pass (the plan's CHK-2).

Source: NPR 7150.2D §3.7.5 (SWE-220), which requires safety-critical components to "have a
cyclomatic complexity value of 15 or lower". Organization decisions: LANG-2; LANG-3; LANG-6's
application of that figure to all code; LANG-7; and the list of accepted languages.
