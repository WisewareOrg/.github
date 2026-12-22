# TypeScript standard

How TypeScript and Svelte components are written in WisewareOrg, and the tools that enforce it.
The [rules for every language](README.md#rules-for-every-language) apply. Each rule names the
published source it comes from, or is marked as an organization decision.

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

- **TS-1, style.** Code follows the Google TypeScript Style Guide. Where a tool's default
  contradicts the guide, the tool is set to follow the guide.
- **TS-2, format.** Code is formatted by the formatter, and never by hand.
- **TS-3, types.** Code passes the compiler with `strict` and with every type check `strict`
  leaves off: `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitReturns`,
  `noFallthroughCasesInSwitch`, `noImplicitOverride`, `noPropertyAccessFromIndexSignature`,
  `noUnusedLocals` and `noUnusedParameters`, with `allowUnreachableCode` and `allowUnusedLabels`
  set to `false`.
- **TS-4, lint.** Code passes the lint rule sets named above, which use type information.
- **TS-5, doc comments.** Every exported name in a TypeScript file has a JSDoc comment. The
  comment gives no types: the signature holds them. A Svelte component has a `@component` comment.
- **TS-6, security.** Untrusted text is never written into the page unsanitized, and a dependency
  with a known vulnerability fails (the plan's SEC-2).
- **TS-7, dependencies.** Every dependency is an exact version in a committed lock file, and every
  install uses the lock as committed.
- **TS-8, tests.** Tests are run by Vitest, and coverage is measured by line and by branch.
- **TS-9, compiler versions.** Types are checked with the latest stable TypeScript. The linter and
  the Svelte checker run on the latest TypeScript they support. Both versions are pinned.

Source: the Google TypeScript Style Guide, which says that type annotations in JSDoc are redundant
in TypeScript source; the TypeScript configuration reference, which says `strict` is on by default
since TypeScript 6.0 and lists the checks in TS-3 as off by default; typescript-eslint, which says
its rule sets enable no formatting rules. Organization decisions: a line of 120 characters, where
the guide's column limit is 80; the checks in TS-3 beyond `strict`; TS-5's requirement on every
exported name; the scope of TS-6; TS-7; TS-9; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| TS-1, TS-4 | ESLint with typescript-eslint | `strict-type-checked` and `stylistic-type-checked`; `@typescript-eslint/array-type` set to `array-simple`, as the guide writes arrays |
| TS-1, TS-4 | eslint-plugin-svelte | `recommended` |
| TS-4 | svelte-check | Defaults |
| TS-2, LANG-7 | Prettier with prettier-plugin-svelte | `prettier --check`; `printWidth: 120`, `singleQuote: true`, `semi: true` |
| TS-3 | The TypeScript compiler | `tsc --noEmit`, with the checks TS-3 names |
| TS-5 | eslint-plugin-jsdoc | `jsdoc/require-jsdoc` with `publicOnly: true`; `jsdoc/no-types` |
| TS-6 | eslint-plugin-no-unsanitized | `no-unsanitized/method` and `no-unsanitized/property` |
| TS-6 | eslint-plugin-svelte | `svelte/no-at-html-tags` |
| TS-6 | CodeQL | The JavaScript and TypeScript analysis, in every repository that holds either |
| TS-6 | `npm audit` | Any vulnerability fails |
| LANG-6 | ESLint | `complexity` with `max: 15` |
| TS-7 | npm | A committed `package-lock.json`; installs use `npm ci`; `save-exact=true` |
| TS-8, LANG-5 | Vitest | `coverage.provider: 'istanbul'`; `coverage.include` naming the repository's own source; `coverage.thresholds: { 100: true }` |
| TS-8, LANG-5 | vite-plugin-istanbul | Instruments the build a browser test runs; its coverage is merged with Vitest's before the thresholds apply |

- **TS-10.** No tool decides these, and review holds them: the parts of the guide no lint rule
  covers; the `@component` comment; a line longer than 120 characters, since Prettier wraps toward
  its width and fails nothing; and that no coverage-ignore comment is used.

Source: the documentation of each tool.
