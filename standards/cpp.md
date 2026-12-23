# C and C++ standard

How C and C++ are written in WisewareOrg, and the tools that enforce it. The
[rules for every language](README.md#rules-for-every-language) apply. Each rule names the
published source it comes from, or is marked as an organization decision.

## Published standards

In order of precedence: where two disagree, the earlier one governs.

| Order | Standard | Applies to |
|---|---|---|
| 1 | The F´ C++ rules, CPP-1 to CPP-37, as of F´ v4.4.2, and the F´ style guide at `nasa/fprime.wiki` commit `91471c568601d6db36f229568559d8d6df139955`, the wiki as it stood at the v4.4.2 release | Flight code built on F´ |
| 2 | The JPL *Institutional Coding Standard for the C Programming Language* (D-60411), levels 1 to 4, with Holzmann's *The Power of Ten* | All C and C++ |
| 3 | The *Joint Strike Fighter Air Vehicle C++ Coding Standards*: AV 3, AV 162, AV 180, AV 202 and AV 203 | All C and C++ |
| 4 | The *SEI CERT C Coding Standard*: INT33-C and FLP32-C | All C and C++ |

## Rules

- **CXX-1, standards.** Code follows the standards above, in that order. The F´ rules govern
  flight code. Flight code is code built on F´ that is neither test code nor a language binding;
  test code and language bindings built on F´ follow the other three. Code is built on F´ when its
  compile includes, directly or through another header, a header under F´'s framework directory,
  the one holding `cmake/FPrime.cmake` and `Fw/`. Test code is a file named with the test postfix
  (CXX-8) and a header that at least one such file includes and no other file includes. A
  language binding is a unit whose compile includes `Python.h` or a pybind11 header.
- **CXX-2, language version.** Every compile command names its language version. Code built on F´
  names C++14, as `c++14` or as `gnu++14`, which F´'s own build sets.
- **CXX-3, format.** Code is formatted by the formatter, to one format: 4 spaces, wrapped at 120
  characters. It is never formatted by hand.
- **CXX-4, warnings.** Code compiles with GCC, with the compiler's warnings on and with no warning.
- **CXX-5, doc comments.** Every declaration in a header has a documentation comment, an
  enumerator included.
- **CXX-6, analysis.** Code passes static analysis against the standards above (the plan's COD-2,
  COD-3 and SEC-2).
- **CXX-7, complexity.** The cyclomatic complexity of a function is at most 20.
- **CXX-8, tests, coverage.** Coverage is measured by line and by branch. A test file is named
  `*_test` followed by its source extension, as `foo_test.cpp` (LANG-9).
- **CXX-10, records.** A compiler warning is fixed and never recorded: no tracked C or C++ file
  holds a `#pragma` or `_Pragma`, `#pragma once` included, and include guards stand in for it. A
  static-analysis finding may be recorded in a form LANG-11 states: a CodeQL alert by its
  dismissal, a clang-tidy finding by `// NOLINT(<check>) -- <reason>` or
  `// NOLINTNEXTLINE(<check>) -- <reason>`.

Source: the F´ C++ rules and style guide; JPL D-60411, which requires compiling with all warnings
enabled and no warning, whose Rule 1 "prohibits the use of #pragma directives" and whose Rule 2
has code that draws even an erroneous warning rewritten, and *The Power of Ten*, rule 10; JSF AV
C++ AV 3, "All functions shall have a cyclomatic complexity number of 20 or less"; ISO/IEC 14882
[dcl.enum], under which an enumerator is declared. Organization decisions: the choice and order of
the standards, and the selection of AV and CERT rules; the limit of the F´ rules to flight code,
and its definition; CXX-2's version on every compile command, so every tool that reads the
compile commands sees it, and `gnu++14` as C++14; CXX-3's format, which is the one F´ publishes,
applied to all C and C++; CXX-4's one compiler, GCC, whose warning set the row below states;
CXX-5; CXX-7's figure of 20 in place of LANG-6's 15; CXX-10's departure from JPL Rule 2 for an
analyser's alert, since a range analysis's false positive on a guard it cannot follow cannot
always be rewritten away; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | mise | The compiler distribution at one exact version in the root mise file, one entry whose install provides both the C and the C++ compiler (`conda:gxx`). A second pin fails: a second compiler entry, `conda:gcc` beside `conda:gxx` included; a `FROM gcc:` line; a compiler variable or `toolchainFile` in a `CMakePresets.json` or `CMakeUserPresets.json`; a compiler package in an `environment.yml`; a `*.cmake` file setting `CMAKE_<LANG>_COMPILER`. Every compiler a build's compile commands name reports the pinned version |
| CXX-2 | The compile commands | Each entry names a `-std=`; an entry built on F´ names `c++14` or `gnu++14` as its last |
| CXX-3 | clang-format | `clang-format --dry-run --Werror`; `BasedOnStyle: Chromium`, `IndentWidth: 4`, `ColumnLimit: 120`, `AccessModifierOffset: -2`, `InsertNewlineAtEOF: true` |
| LANG-7 | A line-length count | A line longer than 120 characters fails, except as LANG-7 allows |
| CXX-4 | GCC | `-Wall -Wextra -Wconversion -Wfloat-equal -Wduplicated-cond -Wduplicated-branches -Wlogical-op -Wvla`, added to each tracked unit's recorded compile command with no `-w` or `-Wno-` that turns one off, and with `-isystem` on a directory of tracked files read as `-I`; a tracked header no unit includes is compiled on its own; a warning located in a tracked file fails |
| CXX-10 | A text search | A `#pragma` or `_Pragma` in a tracked C or C++ file fails |
| CXX-5 | Doxygen | One pass: `EXTRACT_ALL = YES`, `EXTRACT_PRIVATE = YES`, `GENERATE_XML = YES`, `WARN_AS_ERROR = FAIL_ON_WARNINGS`; a declaration in a tracked header whose brief and detailed descriptions are both empty fails |
| CXX-1, CXX-6 | CodeQL, `codeql/cpp-queries` | The JSF queries for AV 162, AV 180 and AV 202 |
| CXX-1, CXX-6 | CodeQL, `codeql/cpp-queries:JPL_C` with F´'s queries at the v4.4.2 commit `f22ce8f2f2943e641d454e9daa7f129e6c878d32` | One query per rule, 42 in all: the 29 stock `JPL_C` queries F´ does not refine, and F´'s 13 refinements (`cpp/fprime/jpl-c/*` and `cpp/fprime/checking-parameter-values`) in place of the stock queries they refine. The refinements hold CPP-3 for integer types (`basic-int-types`), CPP-29 (`use-of-assertions-side-effect`), CPP-32 (`checking-return-values`) and CPP-34 (`loop-bounds`). *The Power of Ten*'s own queries do not run: each states a rule a `JPL_C` query states. F´'s other queries do not run, since over all code they fail code CXX-1 permits |
| CXX-1, CXX-6 | CodeQL, `codeql/cert-c-coding-standards` | INT33-C and FLP32-C; INT32-C and INT30-C, for AV 203's integer expressions |
| CXX-7 | CodeQL | The JSF AV Rule 3 query, at its limit of 20 |
| CXX-6, CXX-7 | CodeQL | The analysis reads the tree as the repository's prepare leaves it, so code typed through fetched headers is analysed; an open alert, at any severity, located in a tracked file fails |
| CXX-1 | clang-tidy, over flight code | CPP-6 `modernize-use-nullptr`; CPP-8 `cppcoreguidelines-macro-usage`; CPP-10 `cppcoreguidelines-pro-type-reinterpret-cast`; CPP-14 `fuchsia-multiple-inheritance`; CPP-16 `cppcoreguidelines-pro-type-const-cast`; CPP-18 `google-explicit-constructor`; CPP-19 `cppcoreguidelines-init-variables`; CPP-20 `cppcoreguidelines-virtual-class-destructor`; a repository's `.clang-tidy` is not read. A `NOLINT` naming no check or `*`, one with no reason, and any `NOLINTBEGIN` or `NOLINTEND` fail |
| CXX-1 | GCC, over flight code | CPP-9 `-Wold-style-cast`; CPP-15 `-Wsuggest-override`; CPP-20 `-Wnon-virtual-dtor`; CPP-25 `-fno-exceptions -fno-rtti` |
| CXX-6 | osv-scanner | `scan source -r --no-ignore --include-git-root --x-no-default-plugins --x-plugins vcs/gitrepo --x-plugins filesystem/vendored` over the tree as the prepare leaves it: a known vulnerability in a dependency checked out as a git clone, or copied under a directory osv-scanner's vendored list names, fails. A record names the clone's directory as its package, in the `GIT` ecosystem |
| CXX-8, LANG-5 | gcov with gcovr | The unit, integration and contract tests build with `--coverage`; `gcovr --no-markers --exclude-throw-branches --exclude-unreachable-branches`; a line or branch no measured test reaches fails, read from gcovr's report, with no threshold. Each tracked header is also compiled on its own with `--coverage`, so inline code no measured unit reaches fails |
| LANG-5 | cppcheck | `--enable=unusedFunction` over every compile command: a template in a tracked file that no unit instantiates fails |

- **CXX-9.** No tool decides these, and review holds them: the F´ rules CPP-2, 4, 7, 11, 13, 17, 21
  to 24, 26 to 28, 31, 33 and 35 to 37; CPP-12, whose clang-tidy check flags every using-directive
  and not only one at file scope; CPP-25's ban on the standard library; CPP-30, which asks whether
  an earlier named constant exists; JPL Rules 6 and 8, on task ownership, Rule 10, which is a
  property of the platform's configuration, and what Rule 1's undefined behaviour leaves after the
  queries and warnings above; FLP32-C on an unconstrained `sqrt`, `log` or `pow`, which its query
  under-approximates by design; AV 203 for floating-point expressions, which ESBMC 8.9.0 decides on
  a plain seed but cannot parse in Eigen code, where the floating-point code it would check is, and
  for which CBMC's `--float-overflow-check` is not measured; a known vulnerability in a dependency
  copied without its git history under a directory name osv-scanner's vendored list does not hold;
  and whether a system test built without `--coverage` runs product code. Looked for:
  `codeql/cpp-queries` 1.10.2, the coding-standards packs at 2.63.0, F´'s 32 queries, clang-tidy
  23.1.8's checks, GCC 16.2.0's options, cppcheck 2.23.0, ESBMC 8.9.0, CBMC's and ESBMC's documented
  checks, and gcovr 8.9's options.

Source: the documentation of each tool.
