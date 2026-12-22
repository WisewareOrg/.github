# TypeScript standard

How TypeScript and Svelte components are written in WisewareOrg, and the tools that enforce it. It
applies to every tracked TypeScript and Svelte file in every repository, tests included. The
[software development plan](../PROCESS.md) requires it (COD-1). Each rule names the published
source it comes from, or is marked as an organization decision.

No standards body and neither language's authors publish a coding standard for TypeScript or
Svelte. The written standard is a company's published guide, and the rules a check decides come
from the published rule sets of the tools.

## Published standards

| Subject | Standard |
|---|---|
| Style | The Google TypeScript Style Guide |
| Types | The TypeScript configuration reference, for what each compiler check does |
| Lint rules | typescript-eslint's `strict-type-checked` and `stylistic-type-checked` rule sets; eslint-plugin-svelte's `recommended` rule set |

## Rules

- **TS-1, style.** Code follows the Google TypeScript Style Guide. Where a tool's default differs
  from the guide, the tool is set to match the guide.
- **TS-2, line length.** Lines are wrapped at 120 characters.
- **TS-3, format.** Code is formatted by the formatter, and never by hand.
- **TS-4, types.** Code passes the compiler with `strict` and with `noUncheckedIndexedAccess`,
  `exactOptionalPropertyTypes`, `noImplicitReturns`, `noFallthroughCasesInSwitch`,
  `noImplicitOverride`, `noUnusedLocals` and `noUnusedParameters`.
- **TS-5, lint.** Code passes the lint rule sets named above, which use type information.
- **TS-6, doc comments.** Every exported name has a JSDoc comment. The comment gives no types: the
  signature holds them. A Svelte component has a `@component` comment, which no tool checks.
- **TS-7, security.** Untrusted text is never written into the page unsanitized. A finding is
  fixed, or recorded at the line with the reason it cannot be exploited (the plan's SEC-2). A
  dependency with a known vulnerability fails.
- **TS-8, complexity.** The cyclomatic complexity of a function is at most 15.
- **TS-9, runtime.** A repository pins one exact Node version, and the automated dependency update
  keeps it at the latest stable release. Types are checked with the latest stable TypeScript; the
  linter runs on the latest TypeScript it supports.
- **TS-10, dependencies.** Every dependency is an exact version in a committed lock file, and
  every install uses the lock as committed.
- **TS-11, coverage.** Coverage is measured by line and by branch (the plan's TST-14).
- **TS-12, one configuration.** Every repository uses the settings below, unchanged. A repository
  adds no rule, ignores no rule and exempts no file.

Source: the Google TypeScript Style Guide, including "JSDoc type annotations are redundant in
TypeScript source code"; the TypeScript configuration reference, "Since TypeScript 6.0, `strict` is
enabled by default"; typescript-eslint, "None of the preset configs provided by typescript-eslint
enable formatting rules"; NPR 7150.2D SWE-220 for the complexity figure of 15. Organization
decisions: TS-2, where the guide's column limit is 80; the compiler checks in TS-4 beyond `strict`;
TS-6's requirement on every exported name; the scope of TS-7; TS-9; TS-12.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| TS-1, TS-5 | ESLint with typescript-eslint | `strict-type-checked` and `stylistic-type-checked` |
| TS-1, TS-5 | eslint-plugin-svelte; svelte-check | `recommended`; defaults |
| TS-2, TS-3 | Prettier with prettier-plugin-svelte | `printWidth: 120`, `singleQuote: true` |
| TS-4 | The TypeScript compiler | `--noEmit`, with the checks TS-4 names |
| TS-6 | eslint-plugin-jsdoc | `require-jsdoc` on exported names; no types in comments |
| TS-7 | eslint-plugin-no-unsanitized | Every rule |
| TS-7 | eslint-plugin-svelte | `svelte/no-at-html-tags` |
| TS-7 | CodeQL | The JavaScript and TypeScript analysis, in every repository that holds either |
| TS-7 | `npm audit` | Any vulnerability fails |
| TS-8 | ESLint | `complexity` with `max: 15` |
| TS-10 | npm | A committed `package-lock.json`; installs use `npm ci` |
| TS-11 | Vitest | Line and branch coverage |

- **TS-13.** Each tool is pinned to an exact version.

Source: the documentation of each tool. Prettier treats its width as a target and not a hard
limit. Organization decisions: the choice of each tool.
