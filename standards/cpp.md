# C and C++ standard

How C and C++ are written in WisewareOrg, and the tools that enforce it. The
[rules for every language](README.md#rules-for-every-language) apply. Each rule names the
published source it comes from, or is marked as an organization decision.

## Published standards

In order of precedence: where two disagree, the earlier one governs.

| Order | Standard | Applies to |
|---|---|---|
| 1 | The F´ C++ rules, CPP-1 to CPP-37, and the F´ style guide, as of F´ v4.4.2 | Flight code built on F´ |
| 2 | The JPL *Institutional Coding Standard for the C Programming Language* (D-60411), levels 1 to 4, with Holzmann's *The Power of Ten* | All C and C++ |
| 3 | The *Joint Strike Fighter Air Vehicle C++ Coding Standards*: AV 3, AV 162, AV 180, AV 202 and AV 203 | All C and C++ |
| 4 | The *SEI CERT C Coding Standard*: INT33-C and FLP32-C | All C and C++ |

## Rules

- **CXX-1, standards.** Code follows the standards above, in that order. The F´ rules govern
  flight code. Test code and language bindings built on F´ follow the other three.
- **CXX-2, language version.** Code is written to the language version its framework requires,
  which is C++14 on F´. Code built on no framework states its language version in its build.
- **CXX-3, format.** Code is formatted by the formatter, to one format: 4 spaces, wrapped at 120
  characters. It is never formatted by hand.
- **CXX-4, warnings.** Code compiles with the compiler's warnings on and with no warning.
- **CXX-5, doc comments.** Every declaration in a header has a documentation comment.
- **CXX-6, analysis.** Code passes static analysis against the standards above (the plan's COD-2,
  COD-3 and SEC-2).
- **CXX-7, complexity.** The cyclomatic complexity of a function is at most 20.
- **CXX-8, coverage.** Coverage is measured by line and by branch.

Source: the F´ C++ rules and style guide; JPL D-60411, which requires compiling with all warnings
enabled and no warning, and *The Power of Ten*, rule 10; JSF AV C++ AV 3, "All functions shall
have a cyclomatic complexity number of 20 or less". Organization decisions: the choice and order
of the standards, and the selection of AV and CERT rules; the limit of the F´ rules to flight
code; CXX-3's format, which is the one F´
publishes, applied to all C and C++; CXX-5; CXX-7's figure of 20 in place of LANG-6's 15; and the
choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| CXX-3 | clang-format | `clang-format --dry-run --Werror`; `BasedOnStyle: Chromium`, `IndentWidth: 4`, `ColumnLimit: 120`, `AccessModifierOffset: -2`, `InsertNewlineAtEOF: true` |
| CXX-4 | The compiler | `-Wall -Wextra -Werror -Wconversion -Wfloat-equal -Wduplicated-cond -Wduplicated-branches -Wlogical-op -Wvla` |
| CXX-5 | Doxygen | `EXTRACT_ALL = NO`, `WARN_IF_UNDOCUMENTED = YES`, `WARN_AS_ERROR = YES` |
| CXX-1, CXX-6 | CodeQL | The queries for AV 162, AV 180, AV 202, AV 203, INT33-C and FLP32-C, and for each F´ rule that has a query |
| CXX-7 | CodeQL | The JSF AV Rule 3 query, at its limit of 20 |
| CXX-8, LANG-5 | gcov with gcovr | The unit, integration and contract tests build with `--coverage`; `gcovr --no-markers --fail-under-line 100 --fail-under-branch 100` |

- **CXX-9.** No tool decides these, and review holds them: the F´ rules that have no query; JPL
  D-60411 and *The Power of Ten* beyond what the compiler warnings catch; a line longer than 120
  characters, since clang-format wraps toward its limit and fails nothing; and a known
  vulnerability in a C or C++ dependency, which no tool named here reports.

Source: the documentation of each tool.
