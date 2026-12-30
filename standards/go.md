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
| LANG-3 | mise | `go` at one exact `X.Y.Z` in the root mise file. A second pin fails: a `toolchain` line in any `go.mod` or `go.work`; a `.go-version`; a `.tool-versions` or second mise file naming go; a `FROM golang:` line, or an image named `golang` in a `COPY --from=`, a compose `image:`, a workflow `container:` or a devcontainer `image`; a devcontainer `go` feature; a `setup-go` `go-version` or `go-version-file` in any tracked GitHub Actions file; `GOTOOLCHAIN` set to anything but `local`, or `GOROOT` set, in a mise `[env]`, a workflow `env:`, or a recipe or step line; a `golang.org/dl` command (`go1.X.Y download`) on a recipe, step or `RUN` line. The `go` line in `go.mod` is the module's language version and minimum, and passes. Every Go command runs with `GOTOOLCHAIN=local`, so no `go` line downloads another toolchain. Not run by the shared checks: the forms that fail. |
| GO-1, GO-4 | golangci-lint | `linters.default: standard` (errcheck, govet, ineffassign, staticcheck, unused); `run.tests: true`; generated files judged (`exclusions.generated: disable`); no issue cap (`max-issues-per-linter: 0`, `max-same-issues: 0`, `uniq-by-line: false`). The shared checks run it from the directory of each tracked `go.mod`; a tracked `.go` file under no `go.mod` is not judged, which fails their run. |
| GO-1 | golangci-lint | `godot`; `containedctx`; `recvcheck`; `errcheck.check-blank: true`; staticcheck `ST1003` and `ST1016` added to its defaults; revive with only `context-as-argument`, `blank-imports`, `indent-error-flow`, `var-naming` and `exported`; the `gci` formatter, default sections |
| GO-2 | golangci-lint | `formatters.enable: [gofmt]` |
| GO-3 | godoclint, in golangci-lint | `pkg-doc`, `start-with-name`, `require-pkg-doc`, and `require-doc` for exported names; test files left out |
| GO-5 | gosec, in golangci-lint | Every rule, test files included; a suppression is `#nosec <rule> -- <reason>` (`nosec-require-rules`, `nosec-require-justification`); a `#nosec` that suppresses no finding of a rule it names fails, which neither gosec nor nolintlint reports, so the check's own predicate reruns gosec with every `#nosec` ignored. Not run by the shared checks: the rerun for a `#nosec` that suppresses no finding. |
| GO-5 | govulncheck | `-scan symbol`; any vulnerability it reports fails, at module, package or symbol level. The shared checks run it at each level: `-scan symbol`, `-scan package` and `-scan module`. It reads no `wise-ci.toml` record, so a vulnerability a record names still fails. |
| GO-5 | CodeQL | The Go analysis, in every repository that holds Go. It builds each module with cgo off. The shared checks run it with build mode `autobuild`. Not run by the shared checks: the build with cgo off. |
| COD-3 | nolintlint, in golangci-lint | `require-explanation: true`, `require-specific: true`, `allow-unused: false`: a `//nolint:<linter> // <reason>` names its linter, gives its reason and suppresses a finding |
| LANG-6 | gocyclo, in golangci-lint | A function of 15 passes and one of 16 fails: `min-complexity: 15` |
| GO-6 | `go test` | `-race ./...` |
| GO-7 | `go` | `GOFLAGS=-mod=readonly`; a module that requires anything has a committed `go.sum`, and `go mod tidy -diff` shows no change |
| LANG-9 | `go test` | Runs only `_test.go` files as tests: a test in a file named otherwise never runs, and it and the code it tests read unreached. The shared checks run a proxy and not `go test`: golangci-lint's `depguard` denies an import of the `testing` package, or of a package under it, in a file whose name does not end `_test.go`; a helper that imports it fails too. Not run by the shared checks: a test in a file named otherwise that does not import `testing` itself. |
| GO-8, LANG-5 | `go test` | `go test -covermode=atomic -coverpkg=./...` over every package outside the stated system-test locations; a statement of product code with a count of zero fails. The shared checks run `go test -race` with those options and hold the profile with go-test-coverage to 100% of statements per file, package and in total, leaving out a file whose path names test code (LANG-17) by its `exclude.paths` patterns, and read no `[tests] product-code` (README.md's LANG-17 row, with its departures). They read no system-test location, so a test of any tier that `go test` runs counts toward the measure. `go test ./...` with no `-tags` leaves out a `_test.go` file whose build constraint needs a tag, such as `//go:build integration`, and every package under a directory named `testdata` or whose name begins with `.` or `_`, so their tests run nowhere in the shared checks, which departs from the plan's TST-7: a release can be cut from a revision on which they have not passed. Not run by the shared checks: the exclusion of the stated system-test locations. |
| LANG-5 | Review | That the measured run holds no system-tier test (the plan's TST-14), since no tool reads a test's tier |

- **GO-9.** No tool decides these sections of *Go Code Review Comments*, and review holds them:
  copying, declaring empty slices, examples, goroutine lifetimes, in-band errors, interfaces,
  pass values, synchronous functions, useful test failures, a custom Context type, meaningless
  package names, when to rename an import, when to name result parameters, a receiver's type by
  size, and short names for narrow scope; also "don't panic", which `forbidigo` decides only by
  forbidding every `panic`, and naked returns, which are fine "in short functions" for a length
  the text does not give. Looked for: golangci-lint 2.16.0 with every linter on and every revive,
  gocritic, staticcheck and govet rule enabled.

Source: the documentation of each tool.
