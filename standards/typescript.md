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
| Lint rules | ESLint's `recommended`; typescript-eslint's `strict-type-checked` and `stylistic-type-checked` rule sets; eslint-plugin-svelte's `recommended` rule set |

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
- **TS-8, tests.** Tests are run by Vitest, and coverage is measured by line and by branch; a
  browser test, of the system tier, is run by Playwright. A test file is named `*.test.ts`, a test
  Vitest runs, or `*.spec.ts`, a browser test Playwright runs. A `vitest.config.*` or
  `playwright.config.*` file, which its runner loads for tests alone, is the test framework's
  file (LANG-17).
- **TS-9, compiler versions.** Types are checked with the latest stable TypeScript. The linter and
  the Svelte checker run on the latest TypeScript they support. Both versions are pinned.
- **TS-11, exported types.** An exported declaration carries the explicit type annotations the
  guide's "Exported API" and "Return types" require.

Source: the Google TypeScript Style Guide, which says that type annotations in JSDoc are redundant
in TypeScript source; under "Exports", "Do not use default exports"; under "Export visibility", "A
type that appears in the exported API counts as used outside of the module and should itself be
exported"; and under "Exported API", that a module's exported API "must have the explicit type
annotations that TypeScript's `isolatedDeclarations` compiler option requires, whether or not the
option is enabled"; the TypeScript configuration reference, which says `strict` is on by default
since TypeScript 6.0 and lists the checks in TS-3 as off by default; typescript-eslint, which says
its rule sets enable no formatting rules. Organization decisions: a line of 120 characters, where
the guide's column limit is 80; the checks in TS-3 beyond `strict`; TS-5's requirement on every
exported name; the scope of TS-6; TS-7; TS-8's two postfixes, one for each runner, and its naming
of each runner's configuration file, and Playwright for the system tier's browser tests; TS-9; the
default export of a tool's configuration file, which the tool loads by that export; and the choice
of each tool below.

## Tools

LANG-3's toolchain is Node, which runs the compiler, the bundler, the tests and every tool; the
compiler is not the toolchain, because TS-9 sets two versions of it.

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | Review | `node` at one exact `X.Y.Z` in the root mise file. A second pin is rejected: a `.nvmrc`; a `.node-version`; a `.tool-versions` or second mise file naming node; a `FROM node:` line, or an image named `node` in a `COPY --from=`, a compose `image:`, a workflow `container:` or a devcontainer `image`; a devcontainer `node` feature; a `volta.node` or `volta.extends` in any `package.json`; a `.prototools` naming node; a `setup-node` `node-version` or `node-version-file` in any tracked GitHub Actions file. `package.json`'s `engines` and `devEngines` constrain and do not select, and pass |
| TS-1, TS-4 | ESLint with typescript-eslint | over every tracked `*.ts`, `*.mts`, `*.cts` and `*.svelte` file with the shipped `eslint.config.mjs`, and not the repository's own; `recommended`, `strict-type-checked` and `stylistic-type-checked`; `@typescript-eslint/array-type` set to `array-simple`, as the guide writes arrays; `--max-warnings 0` |
| TS-1, TS-4 | eslint-plugin-svelte | `recommended` |
| TS-1 | ESLint | `no-restricted-exports` with `restrictDefaultExports` all `true` on `*.ts`, `*.mts` and `*.cts`, except `*.config.ts`, `*.config.mts` and `*.config.cts` |
| TS-1 | ESLint | `no-restricted-syntax` failing a mutable export (`export let`, `export var`), a `#private` member and a `const enum`; `no-var`, `prefer-const`, `one-var: never`, `no-object-constructor`, `guard-for-in`, `func-style: declaration` with arrow functions allowed, `no-invalid-this`, `prefer-rest-params`, `prefer-spread`, `no-multi-str`, `no-implicit-coercion`, `eqeqeq`, `default-case`, `default-case-last`, `no-fallthrough`, `no-empty`, `no-new-wrappers`, `no-debugger`, `no-eval`, `no-new-func`, `no-with`, `no-extend-native`, `curly: multi-line`, `radix`, `prefer-arrow-callback` |
| TS-1 | typescript-eslint | `naming-convention` with the options below; `no-array-constructor`, `only-throw-error`, `explicit-member-accessibility` with `no-public`, `parameter-properties` with `class-property`, `no-extraneous-class`, `no-namespace`, `no-useless-constructor`, `consistent-type-definitions: interface`, `no-inferrable-types`, `no-explicit-any`, `consistent-type-assertions` with object-literal assertions `never`, `ban-ts-comment` for `@ts-ignore`, `@ts-expect-error` and `@ts-nocheck`, `no-unnecessary-type-parameters` |
| TS-1 | eslint-plugin-unicorn | `no-array-callback-reference`, `number-literal-case` |
| TS-1 | eslint-plugin-jsdoc | `check-tag-names` with `@implements`, `@enum`, `@private`, `@protected`, `@public` and `@override` refused; `no-restricted-syntax` failing a `@public`, `@beta` or `@alias` tag, which knip never reports |
| TS-1 | Review | A type named in an exported declaration's signature, declared in the same file and not exported, is rejected (the guide's "Export visibility") |
| TS-1 | knip | `--config knip.json`, which holds only its schema line, and `--include exports,nsExports,types,nsTypes`, so its framework plugins read each project's entry points; run when a `package-lock.json` is tracked, after `npm ci --ignore-scripts` installs the repository's dependencies; an export or type in a tracked file that no other module uses fails |
| TS-4 | svelte-check | `--fail-on-warnings`, run when a `.svelte` file is tracked, after `npm ci --ignore-scripts` |
| TS-2 | Prettier with prettier-plugin-svelte | `prettier --check` over the tracked files, with the plugin loaded by path; `printWidth: 120`, `singleQuote: true`, `semi: true`, `useTabs: false`, `tabWidth: 2`, `endOfLine: 'lf'`; no `.editorconfig` or ignore file read |
| LANG-7 | Review | A line longer than 120 characters is rejected, except as LANG-7 allows; Prettier's `printWidth` of 120 wraps code and not a comment or a string, and no count of lines holds the rule |
| TS-3 | The TypeScript compiler | `tsc --project <tsconfig.json> --noEmit` for each tracked `tsconfig.json`, with the checks TS-3 names and each member of `strict` set as command-line options, which override the repository's `tsconfig.json`, and that file supplies the paths and libraries; a TypeScript file under no tracked `tsconfig.json` is not judged |
| TS-3 | Review | The checks TS-3 names, on a Svelte component's script: svelte-check reads the repository's `tsconfig.json`, so the command-line options do not reach it |
| TS-11 | Review | An exported declaration carries the explicit type annotations that `isolatedDeclarations` requires, a `*.config.ts`, `*.config.mts` or `*.config.cts` file's default export excepted, as TS-1 excepts it; the compiler's `declaration` and `isolatedDeclarations` are not run by the shared checks |
| TS-5 | eslint-plugin-jsdoc | `jsdoc/require-jsdoc` with `publicOnly: true`, `require` for function declarations, arrow functions, function expressions and classes, and `contexts` for interfaces, type aliases, enums, exported variables and `declare function`; `jsdoc/no-types` |
| TS-5 | Review | A name exported only through an export list (`export { v }`) has a JSDoc comment, which `jsdoc/require-jsdoc` does not read |
| TS-5 | ESLint | `no-restricted-syntax` on `*.svelte`: a component without a `<!-- @component` comment fails |
| TS-6 | eslint-plugin-no-unsanitized | `no-unsanitized/method` and `no-unsanitized/property` |
| TS-6 | eslint-plugin-svelte | `svelte/no-at-html-tags` |
| TS-6 | CodeQL | The JavaScript and TypeScript analysis, in every repository that holds either |
| TS-6 | `npm audit` | `npm audit --package-lock-only` for each tracked `package-lock.json`; any vulnerability fails |
| COD-3 | @eslint-community/eslint-plugin-eslint-comments | `require-description` and `no-unlimited-disable`: a disable names its rule and carries `-- <reason>` |
| COD-3 | ESLint | `linterOptions.reportUnusedDisableDirectives: 'error'`: a disable that suppresses no finding fails |
| LANG-6 | ESLint | `complexity` with `max: 15` |
| TS-7 | npm | `npm ci --ignore-scripts` in the directory of each tracked `package-lock.json`: a lock that disagrees with its `package.json` files fails |
| TS-7 | Review | A committed `package-lock.json` at each npm workspace root, and no other package manager's lock. No tracked recipe, workflow step, Dockerfile `RUN` line or script installs by any command but `npm ci` (`npm install`, `npm i`, `npm add`, and every `yarn`, `pnpm` or `bun` install are rejected) |
| LANG-9 | Review | A test file is named `*.test.ts`, or `*.spec.ts` for a browser test; Vitest collects only the files its configuration includes, and a test file named with neither postfix is product code, so it and the code it tests read unreached |
| TS-8, LANG-5 | Vitest | `vitest run` with `--coverage.enabled`, `--coverage.provider=istanbul`, `--coverage.thresholds.lines=100` and `--coverage.thresholds.branches=100`, in each directory that tracks a `vitest.config.*` or `vite.config.*`; the files measured are those the directory's Vitest configuration includes; a directory where `vitest` is not installed is not judged |
| TS-8, LANG-5 | Review | That every tier but the system tier is in the measured run, over the repository's own tracked product code outside the stated system-test locations (LANG-17), and that a browser test, of the system tier, is run by Playwright: no shared check classifies a file, selects a tier or runs Playwright |
| LANG-5 | ESLint | `no-warning-comments` with the terms `istanbul ignore`, `v8 ignore` and `c8 ignore` at the comment's start: a coverage-ignore comment fails, since istanbul has no switch to turn its markers off |

- **TS-1's naming options.** `@typescript-eslint/naming-convention`, as shipped:

  ```js
  const ascii = { regex: '^[A-Za-z0-9_$]*$', match: true };

  '@typescript-eslint/naming-convention': [
    'error',
    { selector: 'default', format: ['strictCamelCase'], leadingUnderscore: 'forbid', trailingUnderscore: 'forbid', custom: ascii },
    { selector: 'variable', modifiers: ['const', 'global'], format: ['strictCamelCase', 'UPPER_CASE'], custom: ascii },
    { selector: 'variable', modifiers: ['destructured'], format: null, custom: ascii },
    { selector: 'variable', modifiers: ['destructured', 'const', 'global'], format: null, custom: ascii },
    { selector: 'parameter', modifiers: ['unused'], format: ['strictCamelCase'], leadingUnderscore: 'allow', custom: ascii },
    { selector: 'parameter', modifiers: ['destructured'], format: null, custom: ascii },
    { selector: ['property', 'method', 'accessor'], modifiers: ['requiresQuotes'], format: null },
    { selector: ['classMethod', 'classProperty', 'accessor'], modifiers: ['override'], format: null, custom: ascii },
    { selector: 'classProperty', modifiers: ['static', 'readonly'], format: ['strictCamelCase', 'UPPER_CASE'], custom: ascii },
    { selector: 'enumMember', format: ['UPPER_CASE'], custom: ascii },
    { selector: ['objectLiteralProperty', 'typeProperty'], format: ['strictCamelCase', 'snake_case'], leadingUnderscore: 'forbid', trailingUnderscore: 'forbid', custom: ascii },
    { selector: ['class', 'typeAlias', 'enum'], format: ['StrictPascalCase'], leadingUnderscore: 'forbid', trailingUnderscore: 'forbid', custom: ascii },
    { selector: 'typeParameter', format: ['PascalCase'], leadingUnderscore: 'forbid', trailingUnderscore: 'forbid', custom: ascii },
    { selector: 'interface', format: ['StrictPascalCase'], leadingUnderscore: 'forbid', trailingUnderscore: 'forbid',
      custom: { regex: '^I[A-Z][a-z0-9]|[^A-Za-z0-9_$]', match: false } },
    { selector: ['objectLiteralProperty', 'typeProperty'], modifiers: ['requiresQuotes'], format: null },
    { selector: 'import', format: null, custom: ascii },
    { selector: 'import', modifiers: ['namespace'], format: ['strictCamelCase'], custom: ascii,
      filter: { regex: '^(\\$|THREE)$', match: false } },
  ]
  ```

  Each row follows a rule under the guide's "Naming": `lowerCamelCase` and `UpperCamelCase` by
  identifier type, acronyms as whole words, ASCII only, no `_` affix but on an unused parameter,
  `CONSTANT_CASE` only for module-level constants, static readonly fields and enum values, no `I`
  prefix on an interface, and an alias, an override or a quoted name keeping the name it was given.
  A property key of an object literal or a type may also be `snake_case`: the guide has casing apply
  at a member's original declaration, "unless an external contract requires otherwise", and a key
  of a configuration schema the backend serves is such a contract. The guide does not state this
  for a key written out in a literal or a type of one's own, and no option can tell a key that
  names a schema field from any other property without a per-repository list, so this is a
  departure from the guide: every object-literal and type property key may be `snake_case`, and
  `strictCamelCase` still applies to every other name.
- **TS-10.** No tool decides these parts of the guide, and review holds them: names that carry
  meaning (descriptive, unabbreviated, `$` only by a framework's convention); a value created more
  than once at runtime named in `lowerCamelCase`; a test's name, which is a string; namespace
  against named imports, when to rename an import, and how far a relative import climbs;
  destructuring, spread and computed property styles; arrow functions as properties and
  event-handler idioms; parameter initializers free of side effects; focused `try` blocks; which
  decorators are allowed; tuples, mapped and conditional types, and index signatures against `Map`
  and `Set`; `nullable` type aliases; JSDoc against `//` for implementation notes, Markdown in
  JSDoc, and whether a comment adds information; parameter-name comments. They are judgements, or
  rest on a value the guide does not give. Looked for: every rule of typescript-eslint 8.77.0,
  ESLint 10 core, eslint-plugin-unicorn 81.0.2 and eslint-plugin-jsdoc 65.9.3.

Source: the documentation of each tool.
