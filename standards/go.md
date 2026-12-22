# Go standard

How Go is written in WisewareOrg, and the tools that enforce it. It applies to every tracked Go
file in every repository, tests included. The [software development plan](../PROCESS.md) requires
it (COD-1). Each rule names the published source it comes from, or is marked as an organization
decision.

## Published standards

| Subject | Standard |
|---|---|
| Style | *Go Code Review Comments*, the Go project |
| Format | `gofmt`, which *Go Code Review Comments* requires |
| Doc comments | *Go Doc Comments*, the Go project |
| Security | *Security Best Practices for Go Developers*, the Go project |

## Rules

- **GO-1, style.** Code follows *Go Code Review Comments*.
- **GO-2, format.** Code is formatted by `gofmt`, and never by hand.
- **GO-3, doc comments.** Every package has a package comment, and every exported name has a doc
  comment that is a complete sentence beginning with the name.
- **GO-4, static analysis.** Code passes `go vet` and the static analysis below.
- **GO-5, security.** Code passes the security linter with every rule on. A finding is fixed, or
  recorded at the line with the rule and the reason it cannot be exploited (the plan's SEC-2). A
  dependency or standard-library vulnerability the code calls fails.
- **GO-6, complexity.** The cyclomatic complexity of a function is at most 15.
- **GO-7, races.** The tests pass under the race detector.
- **GO-8, toolchain.** A repository pins one exact Go version, and the automated dependency update
  keeps it at the latest stable release.
- **GO-9, dependencies.** `go.mod` and `go.sum` are committed, and builds use them as committed.
- **GO-10, coverage.** Coverage is measured by statement, over every package (the plan's TST-14).
  The Go toolchain measures no branches.
- **GO-11, one configuration.** Every repository uses the settings below, unchanged. A repository
  adds no rule, ignores no rule and exempts no file.

Source: *Go Code Review Comments*, "Run gofmt on your code to automatically fix the majority of
mechanical style issues" and "All top-level, exported names should have doc comments"; *Go Doc
Comments*, "Every package should have a package comment" and "Every exported (capitalized) name
should have a doc comment"; *Security Best Practices for Go Developers*, on scanning with
govulncheck, `go vet`, the race detector and fuzzing; NPR 7150.2D SWE-220 for the complexity figure
of 15. Organization decisions: every security rule on, GO-8, GO-11, and no line-length limit, which
no Go source sets.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| GO-1, GO-4 | golangci-lint | Its `standard` linters: errcheck, govet, ineffassign, staticcheck, unused |
| GO-2 | golangci-lint, formatter `gofmt` | Defaults |
| GO-3 | godoc-lint | `pkg-doc`, `start-with-name`, `require-pkg-doc`, and `require-doc` for exported names |
| GO-5 | gosec | Every rule; a suppression is `#nosec <rule> -- <reason>` |
| GO-5 | govulncheck | Any vulnerability the code calls fails |
| GO-5 | CodeQL | The Go analysis, in every repository that holds Go |
| GO-6 | gocyclo | A function over 15 fails |
| GO-7 | `go test -race` | Every package |
| GO-10 | `go test -covermode=atomic -coverpkg=./...` | Every statement no test reaches is reported |

- **GO-12.** Each tool is pinned to an exact version.

Source: the documentation of each tool. Organization decisions: the choice of each tool.
