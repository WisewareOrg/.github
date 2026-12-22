# Go standard

How Go is written in WisewareOrg, and the tools that enforce it. The
[rules for every language](README.md#rules-for-every-language) apply. Each rule names the
published source it comes from, or is marked as an organization decision.

## Published standards

| Subject | Standard |
|---|---|
| Style | *Go Code Review Comments*, the Go project |
| Format | `gofmt`, which *Go Code Review Comments* requires |
| Doc comments | *Go Doc Comments*, the Go project |
| Security | *Security Best Practices for Go Developers*, the Go project |

No Go source sets a line length, and this standard sets none.

## Rules

- **GO-1, style.** Code follows *Go Code Review Comments*.
- **GO-2, format.** Code is formatted by `gofmt`, and never by hand.
- **GO-3, doc comments.** Every package has a package comment, and every exported name outside a
  test file has a doc comment that is a complete sentence beginning with the name.
- **GO-4, static analysis.** Code passes `go vet` and the static analysis below.
- **GO-5, security.** Code passes the security linter with every rule on, and a dependency or
  standard-library vulnerability the code calls fails (the plan's SEC-2).
- **GO-6, races.** The tests pass under the race detector.
- **GO-7, dependencies.** `go.mod` and `go.sum` are committed, and builds use them as committed.
- **GO-8, tests.** Tests are run by `go test`, and coverage is measured by statement, which is
  what the Go toolchain measures.

Source: *Go Code Review Comments*, "Run gofmt on your code to automatically fix the majority of
mechanical style issues" and "All top-level, exported names should have doc comments"; *Go Doc
Comments*, "Every package should have a package comment" and "Every exported (capitalized) name
should have a doc comment"; *Security Best Practices for Go Developers*, on scanning with
govulncheck, `go vet`, the race detector and fuzzing. Organization decisions: GO-3's exclusion of
test files, which the doc-comment linter's own documentation advises; every security rule on in
GO-5; GO-7; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| GO-1, GO-4 | golangci-lint | `linters.default: standard` (errcheck, govet, ineffassign, staticcheck, unused); `run.tests: true` |
| GO-2 | golangci-lint | `formatters.enable: [gofmt]` |
| GO-3 | godoc-lint | `pkg-doc`, `start-with-name`, `require-pkg-doc`, and `require-doc` for exported names; test files left out, which is its default |
| GO-5 | gosec | Every rule, test files included; a suppression is `#nosec <rule> -- <reason>` |
| GO-5 | govulncheck | Any vulnerability the code calls fails |
| GO-5 | CodeQL | The Go analysis, in every repository that holds Go |
| LANG-6 | gocyclo | A function of 15 passes and one of 16 fails: `gocyclo -over 15` |
| GO-6 | `go test` | `-race ./...` |
| GO-7 | `go` | `GOFLAGS=-mod=readonly` |
| GO-8, LANG-5 | `go test`, `go build`, `go tool covdata` | `go test -covermode=atomic -coverpkg=./...`; a binary a test runs is built with `go build -cover` and writes to `GOCOVERDIR`; the profiles are merged, and a statement with a count of zero fails |

- **GO-9.** *Go Code Review Comments* is a list of common mistakes, and no linter checks all of
  it. What the linters above do not decide, review holds.

Source: the documentation of each tool.
