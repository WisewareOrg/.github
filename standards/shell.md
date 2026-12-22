# Shell standard

How shell is written in WisewareOrg, and the tools that enforce it. It applies to every tracked
shell script in every repository, tests included, and to the shell in `just` recipes and workflow
steps. The [software development plan](../PROCESS.md) requires it (COD-1). Each rule names the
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
  never by hand. A line is at most 120 characters.
- **SH-5, error handling.** A bash script sets `set -euo pipefail`. A POSIX `sh` script sets
  `set -eu`. A workflow step that runs shell declares `shell: bash`, which sets the same.
- **SH-6, lint.** Scripts pass the linter. A finding is fixed, or disabled at the line with the
  reason (the plan's COD-3).
- **SH-7, where shell lives.** A `just` recipe or a workflow step holds plain commands, one to a
  line, and may chain them with `&&`. Anything with a variable, a pipe, a condition, a loop or an
  error branch is a script file.
- **SH-8, tests and coverage.** Scripts are tested, and coverage is measured by line (the plan's
  TST-14). No maintained tool measures branches or cyclomatic complexity in shell; SH-3 holds a
  script's size instead.
- **SH-9, one configuration.** Every repository uses the settings below, unchanged. A repository
  adds no rule, ignores no rule and exempts no file.

Source: the Google Shell Style Guide §1.1, "Bash is the only shell scripting language permitted
for executables"; §1.2, "If you are writing a script that is more than 100 lines long, or that uses
non-straightforward control flow logic, you should rewrite it in a more structured language *now*"
and "Shell should only be used for small utilities or simple wrapper scripts"; §5.1, "Indent 2
spaces. No tabs."; §5.7, "Always quote strings containing variables, command substitutions, spaces
or shell meta characters"; §6.6, "`eval` should be avoided". The Bash Reference Manual and the
POSIX Shell Command Language, for what `-e`, `-u` and `pipefail` do. Organization decisions: POSIX
`sh` in SH-2, where the guide permits bash only; 120 characters in SH-4, where the guide says 80;
SH-5, which the guide does not require; SH-7; SH-9.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| SH-4 | shfmt | `-i 2 -ci -bn`, which its manual says closely resembles the Google style |
| SH-1, SH-6 | ShellCheck | Every default check, following sourced files; a disable is `# shellcheck disable=<code>` with its reason |
| SH-5, SH-6 | actionlint | Runs ShellCheck over workflow steps |
| SH-8 | bats-core | The test framework |
| SH-8 | kcov | Line coverage of bash |

- **SH-10.** Each tool is pinned to an exact version.
- **SH-11.** No tool checks SH-3, SH-7 or the line length in SH-4. Review holds them.

Source: the documentation of each tool. Organization decisions: the choice of each tool.
