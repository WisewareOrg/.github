# C and C++ standard

How C and C++ are written in WisewareOrg, and the tools that enforce it. It applies to every
tracked C and C++ file in every repository, tests included. The
[software development plan](../PROCESS.md) requires it (COD-1). Each rule names the published
source it comes from, or is marked as an organization decision.

## Published standards

In order of precedence: where two disagree, the earlier one governs.

| Order | Standard | Applies to |
|---|---|---|
| 1 | The F´ C++ rules, CPP-1 to CPP-37, and the F´ style guide | Code built on F´ |
| 2 | The JPL *Institutional Coding Standard for the C Programming Language* (D-60411), levels 1 to 4, with Holzmann's *The Power of Ten* | All C and C++ |
| 3 | The *Joint Strike Fighter Air Vehicle C++ Coding Standards*: AV 3, AV 162, AV 180, AV 202 and AV 203 | All C and C++ |
| 4 | The *SEI CERT C Coding Standard*: INT33-C and FLP32-C | All C and C++ |

## Rules

- **CPP-STD-1, standards.** Code follows the standards above, in that order.
- **CPP-STD-2, language version.** Code is written to the language version its framework
  requires, which is C++14 on F´.
- **CPP-STD-3, format.** Code is formatted by the formatter, to the F´ format: 4 spaces, and lines
  of at most 120 characters. It is never formatted by hand.
- **CPP-STD-4, warnings.** Code compiles with the compiler's warnings on and with no warning.
- **CPP-STD-5, doc comments.** Every declaration in a header has a documentation comment.
- **CPP-STD-6, analysis.** Code passes static analysis against the standards above. A finding is
  fixed, or recorded with the reason it is not a defect (the plan's COD-3 and SEC-2).
- **CPP-STD-7, complexity.** The cyclomatic complexity of a function is at most 20.
- **CPP-STD-8, toolchain.** A repository pins one exact compiler version, and the automated
  dependency update keeps it at the latest stable release.
- **CPP-STD-9, coverage.** Coverage is measured by line and by branch (the plan's TST-14).
- **CPP-STD-10, one configuration.** Every repository uses the settings below, unchanged. A
  repository adds no rule, ignores no rule and exempts no file.

Source: the F´ C++ rules and style guide, with F´'s own `.clang-format` for CPP-STD-3; JPL D-60411,
which requires compiling with all warnings enabled and no warning, and *The Power of Ten*, rule 10;
JSF AV C++ AV 3, "All functions shall have a cyclomatic complexity number of 20 or less".
Organization decisions: the choice and order of the standards, and the selection of AV and CERT
rules; CPP-STD-5; CPP-STD-7's figure of 20 where the other languages hold 15 from NPR 7150.2D
SWE-220; CPP-STD-8; CPP-STD-10.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| CPP-STD-3 | clang-format | F´'s `.clang-format`: `BasedOnStyle: Chromium`, `IndentWidth: 4`, `ColumnLimit: 120` |
| CPP-STD-4 | The compiler | `-Wall -Wextra -Werror`, with `-Wfloat-equal`, `-Wduplicated-cond`, `-Wduplicated-branches`, `-Wlogical-op` and `-Wvla` |
| CPP-STD-5 | Doxygen | `EXTRACT_ALL = NO`, `WARN_IF_UNDOCUMENTED = YES`, `WARN_AS_ERROR = YES` |
| CPP-STD-1, CPP-STD-6 | CodeQL | The queries for the F´, JSF AV and CERT rules named above |
| CPP-STD-7 | CodeQL | The JSF AV 3 query |
| CPP-STD-9 | gcov | Line and branch coverage |

- **CPP-STD-11.** Each tool is pinned to an exact version.

Source: the documentation of each tool. Organization decisions: the choice of each tool.
