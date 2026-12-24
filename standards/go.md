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
  standard-library vulnerability fails (the plan's SEC-2).
- **GO-6, races.** The tests pass under the race detector.
- **GO-7, dependencies.** Every build uses the dependencies `go.mod` and `go.sum` record as
  committed, and they record no more than the code requires.
- **GO-8, tests.** Tests are run by `go test`, and coverage is measured by statement, which is
  what the Go toolchain measures. A test file is named `*_test.go`, the toolchain's own form.

Source: *Go Code Review Comments*, "Run gofmt on your code to automatically fix the majority of
mechanical style issues" and "All top-level, exported names should have doc comments"; *Go Doc
Comments*, "Every package should have a package comment" and "Every exported (capitalized) name
should have a doc comment"; *Security Best Practices for Go Developers*, on scanning with
govulncheck, `go vet`, the race detector and fuzzing. Organization decisions: GO-3's exclusion of
test files, which the doc-comment linter's own documentation advises; every security rule on in
GO-5; GO-5's failing of every vulnerability govulncheck reports, called or not, which keeps one
policy with the other languages, so that "not called" is a reason written in the record; GO-7, whose
"no more than the code requires" is what `go mod tidy` leaves; and the choice of each tool below.

## Tools

| Rule | Tool | Setting |
|---|---|---|
| LANG-3 | Review | `go` at one exact `X.Y.Z` in the root mise file. A second pin is rejected: a `toolchain` line in any `go.mod` or `go.work`; a `.go-version`; a `.tool-versions` or second mise file naming go; a `FROM golang:` line, or an image named `golang` in a `COPY --from=`, a compose `image:`, a workflow `container:` or a devcontainer `image`; a devcontainer `go` feature; a `setup-go` `go-version` or `go-version-file` in any tracked GitHub Actions file; `GOTOOLCHAIN` set to anything but `local`, or `GOROOT` set, in a mise `[env]`, a workflow `env:`, or a recipe or step line; a `golang.org/dl` command (`go1.X.Y download`) on a recipe, step or `RUN` line. The `go` line in `go.mod` is the module's language version and minimum, and passes. The checks run every Go command with `GOTOOLCHAIN=local`, so no `go` line downloads another toolchain |
| GO-1, GO-4 | golangci-lint | run from the directory of each tracked `go.mod` with the shipped `golangci.yml`, and not the repository's own; `linters.default: standard` (errcheck, govet, ineffassign, staticcheck, unused); `run.tests: true`; generated files judged (`exclusions.generated: disable`); no issue cap (`max-issues-per-linter: 0`, `max-same-issues: 0`, `uniq-by-line: false`) |
| GO-1 | golangci-lint | `godot`; `containedctx`; `recvcheck`; `errcheck.check-blank: true`; staticcheck `checks` of `"all"` less `ST1000`, `ST1020`, `ST1021` and `ST1022`; revive with only `context-as-argument`, `blank-imports`, `indent-error-flow`, `var-naming` and `exported`; the `gci` formatter, default sections |
| GO-2 | golangci-lint | `formatters.enable: [gofmt]` |
| GO-3 | godoclint, in golangci-lint | `pkg-doc`, `start-with-name`, `require-pkg-doc`, and `require-doc` for exported names; test files left out |
| GO-5 | gosec, in golangci-lint | Every rule, test files included; a suppression is `#nosec <rule> -- <reason>` (`nosec-require-rules`, `nosec-require-justification`) |
| GO-5 | Review | A `#nosec` that suppresses no finding of a rule it names is rejected, which neither gosec nor nolintlint reports |
| GO-5 | govulncheck | `govulncheck -scan symbol ./...` in the directory of each tracked `go.mod`; a vulnerability that a called symbol reaches fails |
| GO-5 | Review | A vulnerability govulncheck reports at module or package level, which no called symbol reaches, is rejected, since its exit status does not count one |
| GO-5 | CodeQL | The Go analysis, in every repository that holds Go, with build mode `autobuild` |
| COD-3 | nolintlint, in golangci-lint | `require-explanation: true`, `require-specific: true`, `allow-unused: false`: a `//nolint:<linter> // <reason>` names its linter, gives its reason and suppresses a finding |
| LANG-6 | gocyclo, in golangci-lint | A function of 15 passes and one of 16 fails: `min-complexity: 15` |
| GO-6 | `go test` | `-race ./...` with `CGO_ENABLED=1`, in the directory of each tracked `go.mod`; a failing test or a reported race fails |
| GO-7 | `go` | `GOFLAGS=-mod=readonly`; a module that requires anything has a committed `go.sum`, and `go mod tidy -diff`, run in the directory of each tracked `go.mod`, shows no change |
| LANG-9 | Review | A test file is named `*_test.go`; `go test` runs only `_test.go` files as tests, so a test in a file named otherwise never runs, and it and the code it tests read unreached |
| GO-8, LANG-5 | Review | `go test -covermode=atomic -coverpkg=./...` over every package outside the stated system-test locations, read for a statement of product code with a count of zero; `go test` has no threshold flag, and the shared checks run no coverage |

- **GO-9.** No tool decides these sections of *Go Code Review Comments*, and review holds them:
  copying, declaring empty slices, examples, goroutine lifetimes, in-band errors, interfaces,
  pass values, synchronous functions, useful test failures, a custom Context type, meaningless
  package names, when to rename an import, when to name result parameters, a receiver's type by
  size, and short names for narrow scope; also "don't panic", which `forbidigo` decides only by
  forbidding every `panic`, and naked returns, which are fine "in short functions" for a length
  the text does not give. Looked for: golangci-lint 2.16.0 with every linter on and every revive,
  gocritic, staticcheck and govet rule enabled.

Source: the documentation of each tool.
