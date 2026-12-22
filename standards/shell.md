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
  available is written in POSIX `sh`.
- **SH-3, when to use shell.** Shell is for small utilities and simple wrappers. A script of more
  than 100 lines, or with control flow that is not straightforward, is rewritten in another
  language.
- **SH-4, format.** Scripts are formatted by the formatter, with 2 spaces of indentation, and
  never by hand.
- **SH-5, error handling.** A bash script sets `set -euo pipefail`. A POSIX `sh` script sets
  `set -eu`. A workflow step that runs shell declares `shell: bash`, which runs it with `-e` and
  `pipefail`.
- **SH-6, lint.** Scripts pass the linter (the plan's COD-3).
- **SH-7, where shell lives.** A `just` recipe or a workflow step holds plain commands, one to a
  line, and may chain them with `&&`. Anything with a variable, a pipe, a condition, a loop or an
  error branch is a script file.
- **SH-8, tests.** Scripts are tested with bats-core. A script is tested under the shell it runs
  in. Coverage is measured by line, under bash, which is what the coverage tool traces.
- **SH-9, test files.** A bats test file follows the framework's form. SH-3 and SH-5 do not apply
  to it; the framework sets `-e` for every test.

Source: the Google Shell Style Guide §1.1, "Bash is the only shell scripting language permitted
for executables"; §1.2, "If you are writing a script that is more than 100 lines long, or that uses
non-straightforward control flow logic, you should rewrite it in a more structured language *now*"
and "Shell should only be used for small utilities or simple wrapper scripts"; §5.1, "Indent 2
spaces. No tabs."; §5.7, "Always quote strings containing variables, command substitutions, spaces
or shell meta characters"; §6.6, "`eval` should be avoided". The Bash Reference Manual and the
POSIX Shell Command Language, for what `-e`, `-u` and `pipefail` do. Organization decisions: POSIX
`sh` in SH-2, where the guide permits bash only; a line of 120 characters, where the guide says
80; SH-3 as a requirement, where the guide says "should"; SH-5, which the guide does not require;
SH-7; SH-9; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| SH-4 | shfmt | `shfmt -d -i 2 -ci -bn`, which its manual says closely resembles the Google style |
| SH-1, SH-6 | ShellCheck | `shellcheck -x`, every default check, over every tracked script; a disable is `# shellcheck disable=<code>` with its reason |
| SH-6 | actionlint | Runs ShellCheck over workflow steps |
| SH-3 | A line count | A script of more than 100 lines fails |
| SH-5 | A text search | A script without its `set` line fails; a workflow step that runs shell without `shell: bash` fails |
| LANG-7 | A line-length count | A line longer than 120 characters fails |
| SH-8 | bats-core | The test runner |
| SH-8, LANG-5 | kcov | Line coverage, with each script run under bash |

- **SH-10.** No tool decides these, and review holds them: the parts of the guide ShellCheck does
  not cover; SH-2; SH-7; and whether a script's control flow is straightforward. No maintained tool
  measures cyclomatic complexity in shell, so LANG-6 is not measured; SH-3 holds a script's size.

Source: the documentation of each tool.
