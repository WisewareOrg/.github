# Shell standard

How shell is written in WisewareOrg, and the tools that enforce it. It covers shell scripts and
the shell in `just` recipes and workflow steps. The
[rules for every language](README.md#rules-for-every-language) apply. Each rule names the
published source it comes from, or is marked as an organization decision.

No standards body publishes a coding standard for shell. The written standard is a company's
published guide, and the rules a check decides come from the linter's published rules.

## Published standards

| Subject | Standard |
|---|---|
| Style | The Google Shell Style Guide |
| Lint rules | The ShellCheck rules |
| The languages | The Bash Reference Manual; the POSIX Shell Command Language |

## Rules

- **SH-1, style.** Scripts follow the Google Shell Style Guide.
- **SH-2, which shell.** A script is written in bash. A script that must run where bash is not
  available is written in POSIX `sh`, and its first line names `sh`; a script whose first line
  names any other interpreter, `dash` and `ash` included, fails.
- **SH-3, when to use shell.** Shell is for small utilities and simple wrappers. A script of more
  than 100 lines, or with control flow that is not straightforward, is rewritten in another
  language.
- **SH-4, format.** Scripts are formatted by the formatter, with 2 spaces of indentation, and
  never by hand.
- **SH-5, error handling.** A bash script's first command is `set -euo pipefail`, and a POSIX
  `sh` script's first command is `set -eu`. A library, a `.sh` file that is not executable and is
  only sourced, is exempt.
- **SH-6, lint.** Scripts pass the linter (the plan's COD-3).
- **SH-7, where shell lives.** A `just` recipe or a workflow step holds plain commands, one to a
  line, and may chain them with `&&`. A line is a logical line: a physical line joined with the
  next while it ends in a backslash. A redirection to a literal path leaves a command plain.
  Anything with a variable, a pipe, a condition, a loop or an error branch is a script file. A
  variable is any of the shell's own expansions or assignments: a parameter expansion, a command,
  arithmetic or process substitution, or an assignment. A `just` `{{…}}` or an Actions `${{ … }}`
  expression is substituted before the shell runs and is not one. A `just` recipe with a shebang
  line is a script, and fails. A step whose `shell` is not a shell is outside this rule.
- **SH-8, tests.** Scripts are tested with bats-core. A script is tested under the shell it runs
  in. A test file is a `.bats` file.
- **SH-9, test files.** A bats test file follows the framework's form. SH-3 and SH-5 do not apply
  to it; the framework sets `-e` for every test.
- **SH-11, interpreter line.** An executable bash script's first line is `#!/usr/bin/env bash`.
- **SH-12, workflow steps.** A workflow step that runs shell runs under `shell: bash`, declared on
  the step or as its job's or workflow's default.

Source: the Google Shell Style Guide §1.1, "Bash is the only shell scripting language permitted for
executables", "Executables must start with `#!/bin/bash` and minimal flags" and "Use set to set
shell options"; §1.2, "If you are writing a script that is more than 100 lines long, or that uses
non-straightforward control flow logic, you should rewrite it in a more structured language *now*"
and "Shell should only be used for small utilities or simple wrapper scripts"; §2.1, "Libraries must
have a .sh extension and should not be executable", so a library runs under the options of the
script that sources it; §4.4, "TODOs should include the string TODO in all caps"; §8.3, "Constants
and anything exported to the environment should be capitalized, separated with underscores, and
declared at the top of the file"; §8.6, "Put all functions together in the file just below
constants. Don't hide executable code between functions"; §5.1, "Indent 2 spaces. No tabs."; §5.7,
"Always quote strings containing variables, command substitutions, spaces or shell meta characters";
§6.6, "`eval` should be avoided". The Bash Reference Manual and the POSIX Shell Command Language,
for what `-e`, `-u` and `pipefail` do. Organization decisions: POSIX `sh` in SH-2, where the guide
permits bash only; a line of 120 characters, where the guide says 80; SH-3 as a requirement, where
the guide says "should"; SH-5, which the guide does not require, and its place as the first command,
since a command before it runs without the options; SH-7; SH-9; SH-11, which departs from §1.1's
`#!/bin/bash` so that the bash first on the `PATH`, and not the host's, runs a script a test starts;
SH-12, under which a step runs with `-e` and `pipefail`; LANG-3's reach, bash only, since no route
pins a POSIX `sh`; LANG-3's reach to a repository that tracks a shell file; LANG-5 for shell, a
departure stated below;
LANG-6's count, which is McCabe's, applied to shell's constructs, since no standard defines how to
count shell's complexity; for §8.6, an `if`, `case`, `&&` or `||` command before the first function
is not examined, because the guide's own §8.3 example needs one; for §8.3, a constant set at runtime
is made readonly anywhere at the top level, where the guide says immediately; for §4.4, the
identifier after `TODO` is any non-empty token, a username or a tracker reference, where the guide
names the person with the best context, since no file carries an owner's name; a bats `@test` is a
declaration, not executable code; a lowercase name another program reads from the environment is a
recorded finding; §8.3's preference for `readonly` or `export` over `declare` is not held; and the
choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | mise | `bash` at one exact `X.Y.Z` in the root mise file; a `.tool-versions` or second mise file naming bash fails, and so do an image named `bash` in a `FROM`, a compose `image:`, a workflow `container:` or a devcontainer `image`, and a `just` `set shell` that names bash by a path. The checks and the tests run under the pinned bash, and a script whose first line SH-11 states runs under it too; a POSIX `sh` script's tests run it under the host's `sh`. The pin is required of a repository that tracks a shell file; one whose shell lives only in `just` recipes and workflow steps need not pin bash. Not run by the shared checks: the forms that fail. |
| SH-4 | shfmt | `shfmt -d -i 2 -ci -bn`, which its manual says closely resembles the Google style; the root `.editorconfig` states the same for every shell file, so an editor's shfmt writes that format |
| SH-1, SH-6 | ShellCheck | `shellcheck -x`, every default check, and the optional `require-double-brackets` (SC2292, bash only), `check-extra-masked-returns` (SC2312) and `check-set-e-suppressed` (SC2310, SC2311), over every tracked script. A disable is `# shellcheck disable=<code> # <reason>`; `disable=all` fails; a disable that suppresses no finding of a code it names, in the scope it covers, fails, which ShellCheck does not report, so the check's own predicate runs ShellCheck with the directive removed. The shared checks run `shellcheck --norc -x`, so no `.shellcheckrc` is read, with those checks over every tracked `*.sh` and `*.bash` file. Not run by the shared checks: a script found by its interpreter line and not by its suffix, `disable=all`, and a disable that suppresses no finding. |
| SH-1 | The check's own predicates, over shfmt's syntax tree | Each of these fails: a function name outside `^[a-z][a-z0-9_]*(::[a-z][a-z0-9_]*)*$` (§8.1); a script that defines a function other than `main` and does not define `main` last and call it as `main "$@"` on its last line that is not a comment (§8.7); a call of `eval` (§6.6) or `alias` (§7); a file with no comment before its first command (§4.1); a shell file whose name does not end in `.sh`, unless it is executable and has no extension (§2.1); a constant (`readonly`, `declare -r`) or an exported variable (`export`, `declare -x`) whose name does not match `^[A-Z][A-Z0-9_]*$`, and a constant declared below the first function (§8.3); an uppercase variable assigned outside a function and never made `readonly` or exported (§8.3); a statement between two functions, and, before the first function, a simple command other than an assignment, `set`, `source`, `.`, `shopt`, `readonly`, `export` or `unset`, or a `for`, `while` or `until` loop (§8.6); a comment that holds `TODO` and not `TODO(<identifier>):`, or `todo` in any other case followed by `(` or `:` (§4.4). Not run by the shared checks. |
| SH-6 | actionlint | Runs ShellCheck over workflow steps |
| SH-2 | The check's own predicate | A script whose first line names an interpreter other than `bash` or `sh` fails. Not run by the shared checks. |
| SH-11 | The check's own predicate | A tracked file git records as executable (`100755`) whose interpreter is bash and whose first line is not `#!/usr/bin/env bash` fails. Not run by the shared checks. |
| SH-3 | A line count | A script of more than 100 lines fails, every line counted: code, comments and blank lines. The shared checks run `grep -c ''` over every tracked `*.sh` and `*.bash` file, which counts an unterminated last line and leading blank lines, and fail a script of more than 100 lines. |
| SH-5 | The check's own predicate | A script whose first command, read from shfmt's syntax tree, is not its `set` line fails, a library excepted; a non-executable `.sh` file that a tracked recipe, step or script runs as the argument of `bash` or `sh`, or as `./`, is not a library. Not run by the shared checks. |
| SH-12 | The check's own predicate | A workflow step that runs shell under anything but `shell: bash` fails. The shared workflows declare `defaults: run: shell: bash` once, and no shared check reads the declaration. Not run by the shared checks. |
| SH-7 | The check's own predicate, over shfmt's syntax tree | A recipe or step line holding a variable, a pipe, a condition, a loop, an operator other than `&&` (a redirection to a literal path is not one), or a second command fails. Not run by the shared checks. |
| LANG-6 | The check's own count, over shfmt's syntax tree | Per function: 1, plus each `if` and `elif`, `for`, `while` and `until`, each `case` item, and each `&&` and `||`; 15 passes and 16 fails. Not run by the shared checks. |
| LANG-7 | A line-length count | A line longer than 120 characters fails, except as LANG-7 allows. The shared checks run one search expression over every tracked `*.sh`, `*.bash` and `*.bats` file, which fails a line of more than 120 code points that does not end in one item holding no space or tab with at most 120 characters before it. Not run by the shared checks: a line over the limit that a NUL byte splits into two lines each within it. |
| SH-8 | bats-core | The test runner; each test runs under the shell its script names. The shared checks run `bats` over every tracked `.bats` file. Not run by the shared checks: that each test runs under the shell its script names. |
| LANG-9 | bats-core | Runs only `.bats` files: a test in a file named otherwise never runs. The shared checks run `bats` over every tracked `.bats` file. Not run by the shared checks: a test in a file named otherwise, which never runs and which no check reports, since shell is not measured for coverage; the shared checks then pass a revision on which it has not run, which departs from the plan's TST-7. |

- **SH-10.** No tool decides these, and review holds them: that an error message goes to STDERR
  (§3.1); whether a comment says enough; whether a name is descriptive; an external command used
  where a builtin exists, beyond what ShellCheck's checks decide (§9.2); whether a script's control
  flow is straightforward beyond LANG-6's count (SH-3); that a script written for POSIX `sh` needs
  it because it runs where bash is not available, which nothing in the repository records (SH-2);
  and that a non-executable `.sh` file is not run by anything outside the tracked files (SH-5).
  Looked for: ShellCheck 0.12.0 with every default and all twelve optional checks, shfmt 3.15.0,
  bashate 2.1.1 and lizard 1.26.2.
- **LANG-5 for shell.** Shell code is not measured for coverage, a departure from LANG-5.

Source: the documentation of each tool.
