# C and C++ standard

How C and C++ are written in WisewareOrg, and the tools that enforce it. The
[rules for every language](README.md#rules-for-every-language) apply. Each rule names the
published source it comes from, or is marked as an organization decision.

A C or C++ file is a tracked file named with a suffix GCC's manual gives for C or C++: a source,
`.c`, `.cc`, `.cp`, `.cxx`, `.cpp`, `.CPP`, `.c++` or `.C`; or a header, `.h`, `.hh`, `.H`, `.hp`,
`.hxx`, `.hpp`, `.HPP`, `.h++` or `.tcc`.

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
  flight code. Flight code is code built on F´, the code that uses F´'s framework, that is neither
  test code (LANG-17) nor a language binding; test code and language bindings built on F´ follow
  the other three. A language binding is code that makes C or C++ callable from another language.
- **CXX-2, language version.** Each unit is compiled at a language version its build states, and
  code built on F´ at C++14.
- **CXX-3, format.** Code is formatted by the formatter, to one format: 4 spaces, wrapped at 120
  characters. It is never formatted by hand.
- **CXX-4, warnings.** Code compiles with the compiler's warnings on and with no warning.
- **CXX-5, doc comments.** Every declaration in a header has a documentation comment, an
  enumerator included.
- **CXX-6, analysis.** Code passes static analysis against the standards above (the plan's COD-2,
  COD-3 and SEC-2).
- **CXX-7, complexity.** The cyclomatic complexity of a function is at most 20.
- **CXX-8, tests, coverage.** Coverage is measured by line and by branch over the measured run,
  the unit, integration and contract tests; a run it does not hold is not counted, so product code
  only that run reaches fails. A test file is named `*_test` followed by its source extension, as
  `foo_test.cpp`.
- **CXX-10, pragmas.** No tracked C or C++ file holds a `#pragma` directive or a `_Pragma`
  operator, `#pragma once` included.

Source: the F´ C++ rules and style guide; GCC's manual, "Options Controlling the Kind of Output",
for the suffixes of C and C++ files; JPL D-60411, which requires compiling with all warnings
enabled and no warning, whose Rule 1 "prohibits the use of #pragma directives", so include guards
take `#pragma once`'s place, and whose Rule 2 gives "minimally" `-Wall -pedantic` and has code that
draws even an erroneous warning rewritten, and *The Power of Ten*, rule 10; JSF AV C++ AV 3, "All
functions shall have a cyclomatic complexity number of 20 or less"; ISO/IEC 14882 [dcl.enum], under
which an enumerator is declared. Organization decisions: the choice and order of the standards, and
the selection of AV and CERT rules; the F´ style guide made binding on flight code, where the guide
recommends it to projects; JPL Rule 17 read as covering integer types, as its examples and both
maintained queries read it; the limit of the F´ rules to flight code, and its definition; CXX-2,
whose stated version is read from every compile command, so every tool that reads the compile
commands sees it, with `gnu++14`, which F´'s own build sets, taken as C++14; CXX-3's format, which
is the one F´ publishes, applied to all C and C++; one compiler, GCC, the LANG-3 pin, whose warning
set the CXX-4 row states; CXX-5; CXX-7's figure of 20 in place of LANG-6's 15; that a compiler
warning has no record form (LANG-11), so it is fixed, which JPL Rule 2 requires; the departure from
JPL Rule 2 under which a CodeQL or clang-tidy finding may be recorded, since a range analysis's
false positive on a guard it cannot follow cannot always be rewritten away; CPP-1's "after
initialization" and CPP-3's "an external interface", read as the rows state; the CWE numbers
cppcheck's results are read for as JPL Rule 1's undefined behaviour; the sanitizer settings
`detect_leaks=0`, since a leak is not undefined behaviour and a host interpreter frees nothing at
exit, and `new_delete_type_mismatch=0`, since the preloaded runtime applies it to libraries the
repository does not build; the sanitizers' exemption of Monte Carlo, parity and like runs, which
narrows the sanitizers and not coverage, so LANG-5 has no departure here; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | Review | The compiler distribution at one exact version in the root mise file, one entry whose install provides both the C and the C++ compiler (`conda:gxx`). A second pin is rejected: a second compiler entry, `conda:gcc` beside `conda:gxx` included; a `FROM gcc:` line; a compiler variable or `toolchainFile` in a `CMakePresets.json` or `CMakeUserPresets.json`; a compiler package in an `environment.yml`; a `*.cmake` file or a `CMakeLists.txt` setting `CMAKE_<LANG>_COMPILER`; `CC`, `CXX` or `CMAKE_<LANG>_COMPILER` set in a mise `[env]`, a workflow `env:`, a Dockerfile `ENV`, or a recipe or step line; `-DCMAKE_<LANG>_COMPILER=`, `-DCMAKE_TOOLCHAIN_FILE=` or `--toolchain` on a recipe, step or `RUN` line; `CC` or `CXX` set in a Makefile or `*.mk`, a Meson file's `[binaries]`, a Conan profile's `compiler`, or a `.bazelrc`; an image named `gcc` or a `devcontainers/cpp` image in a compose `image:`, a workflow `container:` or a devcontainer `image`; an `aminya/setup-cpp` `compiler`, `gcc`, `llvm` or `clang`, or an `egor-tensin/setup-gcc` `version`, in any tracked GitHub Actions file. Every compiler a build's compile commands name is to report the pinned version |
| CXX-1 | Review | A unit is built on F´ when its compile includes, directly or through another header, a header under the directory that holds `cmake/FPrime.cmake` and `Fw/`; it is a language binding when its compile includes `Python.h` or a pybind11 header; a file is test code when it is named a test file (CXX-8) or its path names it test code (LANG-17), and what includes it does not change that |
| CXX-2 | Review | Each entry names a `-std=`; an entry built on F´ names `c++14` or `gnu++14` as its last |
| CXX-3 | clang-format | `clang-format --dry-run --Werror --style=file:clang-format.yml` over every tracked C and C++ file, the shipped file and not the repository's own; `BasedOnStyle: Chromium`, `IndentWidth: 4`, `ColumnLimit: 120`, `AccessModifierOffset: -2`, `InsertNewlineAtEOF: true` |
| LANG-7 | Review | A line longer than 120 characters is rejected, except as LANG-7 allows |
| CXX-4 | Review | `-Wall -Wextra -Wpedantic -Wconversion -Wfloat-equal -Wduplicated-cond -Wduplicated-branches -Wlogical-op -Wvla`, on each tracked unit, with no `-w` or `-Wno-` that turns one off, and with `-isystem` on a directory of tracked files read as `-I`; a tracked header no unit includes is compiled on its own; a warning located in a tracked file is rejected |
| CXX-10 | git grep | A tracked C or C++ file holding a `#pragma` directive at the start of a line, or a `_Pragma` operator anywhere, fails, and so does an error of `git grep` itself |
| CXX-6 | CodeQL | The C and C++ analysis, with build mode `none`, in every repository that holds C or C++; the default query suite, and no query pack named above |
| LANG-9 | Review | A test case whose source file is tracked and is not named `*_test` followed by a C or C++ source suffix is rejected |
| CXX-5 | Review | One pass: `EXTRACT_ALL = YES`, `EXTRACT_PRIVATE = YES`, `GENERATE_XML = YES`, `WARN_AS_ERROR = FAIL_ON_WARNINGS`; a declaration in a tracked header whose brief and detailed descriptions are both empty is rejected (Doxygen, which the shared checks do not run) |
| CXX-1, CXX-6 | Review | The JSF queries for AV 162, AV 180 and AV 202 (CodeQL, `codeql/cpp-queries`, which the shared checks do not run) |
| CXX-1, CXX-6 | Review | One query per rule, 42 in all: the 29 stock `JPL_C` queries F´ does not refine, and F´'s 13 refinements (`cpp/fprime/jpl-c/*` and `cpp/fprime/checking-parameter-values`) in place of the stock queries they refine. `cpp/jpl-c/heap-memory` (JPL Rule 5) holds CPP-1 for the `malloc` family, with initialization read from a function's name. The refinements hold CPP-3 for integer types other than a system typedef such as `size_t`, which `basic-int-types` exempts, CPP-29 (`use-of-assertions-side-effect`), CPP-32 (`checking-return-values`) and CPP-34 (`loop-bounds`). With the warnings and the CERT queries below they hold CPP-27, which adopts the JPL standard. *The Power of Ten*'s own queries do not run: each states a rule a `JPL_C` query states. F´'s other queries do not run: over all code they fail code CXX-1 permits, and none decides a rule CXX-9 leaves to review, each query's name read against CXX-9's F´ rules (CodeQL, `codeql/cpp-queries:JPL_C` with F´'s queries at the v4.4.2 commit `f22ce8f2f2943e641d454e9daa7f129e6c878d32`, which the shared checks do not run) |
| CXX-1, CXX-6 | Review | INT33-C and FLP32-C; INT32-C and INT30-C, for AV 203's integer expressions (CodeQL, `codeql/cert-c-coding-standards`, which the shared checks do not run) |
| CXX-1, CXX-6 | Review | AV 203 for floating-point expressions: a `float` or `double` `+`, `-`, `*` or `/` whose operands' ranges allow a result past the type's largest finite value is rejected, and so is a division by a range that holds 0. A range analysis's false positive on a guard it cannot follow is recorded by dismissing its alert |
| CXX-1, CXX-6 | Review | Over flight code, CPP-1 after initialization: a `new`, a `delete`, a `malloc`-family call or an allocation by the standard library, reachable from an override of a virtual function of an F´ `*ComponentBase` class other than `preamble`, a constructor or a destructor, is rejected. CPP-3 for a system typedef: a system typedef such as `size_t` is rejected away from an external interface, a function that overrides, or is passed to, a declaration outside the repository; an exact-width `<cstdint>` type passes. The style guide's member access: an instance member of the enclosing class used without `this->`, and a static member of the enclosing class used inside it without the class name, are rejected |
| CXX-7 | Review | The JSF AV Rule 3 query, at its limit of 20 (CodeQL, which the shared checks do not run) |
| CXX-6, CXX-7 | Review | That the analysis extracts every C or C++ file, test code and a file in no compile command included, and that an open alert, at any severity, located in a tracked file is fixed or dismissed with its reason; the query packs above are not run |
| CXX-1 | Review | CPP-6 `modernize-use-nullptr`; CPP-8 `cppcoreguidelines-macro-usage`; CPP-10 `cppcoreguidelines-pro-type-reinterpret-cast`; CPP-14 `fuchsia-multiple-inheritance`; CPP-16 `cppcoreguidelines-pro-type-const-cast`; CPP-18 `google-explicit-constructor`; CPP-19 `cppcoreguidelines-init-variables`; CPP-20 `cppcoreguidelines-virtual-class-destructor`; CPP-3 for floating types, a declaration or return type that is `float`, `double` or `long double` other than through `F32` or `F64` is rejected; the F´ style guide's naming, `readability-identifier-naming` with `MacroDefinitionCase`, `EnumConstantCase`, `ScopedEnumConstantCase`, `GlobalConstantCase`, `ClassConstantCase` and `StaticConstantCase` `UPPER_CASE`, `VariableCase`, `GlobalVariableCase`, `LocalVariableCase`, `LocalConstantCase`, `ParameterCase`, `ConstantParameterCase`, `MemberCase`, `ClassMemberCase`, `FunctionCase` and `MethodCase` `camelBack`, `MemberPrefix` and `ClassMemberPrefix` `m_`, and `ClassCase`, `StructCase`, `UnionCase`, `EnumCase`, `NamespaceCase`, `TypedefCase` and `TypeAliasCase` `CamelCase`, a constant being a `const` or `constexpr` variable of static storage duration; the guide's static members, `readability-static-accessed-through-instance`. A `NOLINT` naming no check or `*`, one with no reason, any `NOLINTBEGIN` or `NOLINTEND`, and a `NOLINT` or `NOLINTNEXTLINE` that suppresses no finding of a check it names are rejected (clang-tidy, over flight code, which the shared checks do not run) |
| CXX-1 | Review | CPP-9 `-Wold-style-cast`; CPP-15 `-Wsuggest-override`; CPP-20 `-Wnon-virtual-dtor`; CPP-25, and CPP-1 for exception machinery, `-fno-exceptions -fno-rtti` (GCC, over flight code, which the shared checks do not run) |
| CXX-1 | Review | CPP-5: a flight entry compiles as C++14 with the pinned compiler and no warning |
| CXX-1 | Review | The style guide's Pascal case: every segment of a component's, port's or type's qualified name, and every module segment of a topology's, matches `[A-Z][A-Za-z0-9]*`. Its module directory layout: a port's file sits in `<package>/Ports/<Name>/`, a type's in `<package>/Types/<Name>/`, a component's in `<package>/<Name>/` and a topology's in a directory named `Top`, `<package>` being the first segment of the name and `<Name>` the last; a type a component defines lives with it. Constants and instances are not judged (fprime-fpp 3.4.0, `fpp-locate-defs`, over every tracked `.fpp` file that is not test code (LANG-17), which the shared checks do not run) |
| CXX-6 | osv-scanner | `scan source -r --allow-no-lockfiles --no-ignore --include-git-root --x-no-default-plugins --x-plugins vcs/gitrepo --x-plugins filesystem/vendored .` over the tree as checked out: a known vulnerability in a dependency checked out as a git clone, or copied under a directory osv-scanner's vendored list names, fails; `--allow-no-lockfiles` lets a tree holding no package source pass |
| CXX-1, CXX-6, CXX-8 | Review | JPL Rule 1's undefined behaviour on every path a measured test executes: the unit, integration and contract tests the measured run holds build with `-g --coverage -fsanitize=address,undefined -fno-sanitize-recover=all` and run with the sanitizer runtimes preloaded, `detect_leaks=0` and `new_delete_type_mismatch=0`; a sanitizer report, and an executed unit of product code compiled without these flags, are rejected. A Monte Carlo run, a parity run and a run like them (CXX-9) are exempt from these sanitizers, whatever tier they are written in. The measured run is the unit, integration and contract tests; a run it does not hold is left out of it. A line or branch of product code that only a left-out run reaches is rejected at the coverage read (CXX-8, LANG-5) (GCC's AddressSanitizer and UndefinedBehaviorSanitizer, which the shared checks do not run) |
| CXX-8, LANG-5 | Review | The unit, integration and contract tests build with `--coverage` and the sanitizer flags above; `gcovr --no-markers --exclude-throw-branches --exclude-unreachable-branches`; a line or branch of product code no measured test reaches is rejected, read from gcovr's report, with no threshold. Each tracked header of product code is also compiled on its own with `--coverage`, so inline code no measured unit reaches is rejected (gcov with gcovr, which the shared checks do not run) |
| LANG-5 | Review | `--enable=unusedFunction` over every compile command: a template in a tracked file of product code that no unit instantiates is rejected. A suppression comment suppresses nothing (cppcheck, which the shared checks do not run) |
| CXX-1, CXX-6 | Review | JPL Rule 1's undefined behaviour on paths no test runs: `--enable=warning` over every compile command, a suppression comment suppressing nothing; a result of severity `error` or `warning`, located in a tracked file, whose CWE is 119, 125, 128, 131, 190, 191, 369, 415, 416, 457, 476, 562, 590, 664, 758, 762, 786, 787, 788 or 908 is rejected (cppcheck, which the shared checks do not run) |

- **CXX-9.** No tool decides these, and review holds them: the F´ rules CPP-2, 4, 7, 11, 13, 17, 21
  to 24, 28, 31, 33 and 35 to 37; CPP-12, whose clang-tidy check flags every using-directive
  and not only one at file scope; CPP-25's ban on the standard library; CPP-30, which asks whether
  an earlier named constant exists; JPL Rules 6 and 8, on task ownership, and Rule 10, which is a
  property of the platform's configuration; FLP32-C on an unconstrained `sqrt`, `log` or `pow`,
  which its query under-approximates by design; AV 203 for floating-point underflow; a known
  vulnerability in a dependency copied without its git history under a directory name
  osv-scanner's vendored list does not hold; whether a system test built without `--coverage` runs
  product code; whether a run left out of the measured run is a Monte Carlo run, a parity run or one
  whose verdict is a statistic or an agreement over many results and not an expected result for
  each input, since no property of a test file tells such a run from a unit test, and no check
  reads which runs are left out, that set being the difference between the measured run and
  the repository's full test recipe; and, for a
  test a plain CTest `add_test` runs, whether its source carries the test postfix, since CTest's
  report names no source. Looked for: `codeql/cpp-queries` 1.10.2; the
  coding-standards packs at 2.63.0; F´'s 32 queries; clang-tidy 23.1.8's checks; GCC 16.2.0's
  options; cppcheck 2.23.0; ESBMC 8.9.0, and CBMC's and ESBMC's documented checks; CBMC 6.11.0,
  whose options check floating-point overflow, NaN and division by zero and none underflow, and
  whose C++ front end stops at C++11; CodeQL's range analysis, which bounds a magnitude from above
  only; a process-wide floating-point trap, which kills CPython and NumPy at results they define;
  gcovr 8.9's options; CTest's JUnit fields and the compile database; and, for an exempt run as for
  a test's tier (LANG-14), a marker or convention in the tree and the test runners' selection
  options, which say what runs and not what kind of run it is.

Source: the documentation of each tool.
