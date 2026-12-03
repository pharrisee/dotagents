---
name: go-dev
description: "Go development workflow: project layout, idioms, commands, concurrency, testing, and token-efficient habits for agents. Use when working in a Go codebase — building, testing, navigating modules, formatting, naming, handling errors, or reviewing goroutines. Complements go-audit (security)."
license: MIT
---

# Go development workflow

Practical habits for working in a Go codebase efficiently. For security see go-audit.

## Project layout

- One module per repo unless there's a real reason. `go.mod` at root; module path matches the import path.
- `cmd/<name>/main.go` for binaries, `internal/` for packages not meant to be imported, top-level packages for reusable libraries. Don't create `pkg/` unless you're publishing a library.
- Don't over-structure early: a flat package is fine until a second concern appears. Resist `utils`, `helpers`, `common`.
- Generated files: mark with `// Code generated ... DO NOT EDIT.` and commit them; never hand-edit.

## Idioms

- Run `gofmt`/`goimports` on every touched file. Use `MixedCaps`, no underscores; use lowercase one-word package names and drop package-name stutter (`bufio.Reader`, `ring.New`, `once.Do`).
- Getters drop `Get`: `obj.Owner()`, `obj.SetOwner(user)`. One-method interfaces use `-er` names (`Reader`, `Writer`, `Formatter`).
- Exported symbols need full-sentence doc comments whose first sentence starts with the declared name. Other comments explain why, not what.
- Use guard clauses instead of `else` after a return. Wrap returned errors with origin context: `fmt.Errorf("parse config %s: %w", path, err)`. Error strings stay lowercase and omit trailing punctuation.
- Defer cleanup immediately after successful acquisition: `defer f.Close()`, `defer mu.Unlock()`. Use panic only for impossible states or init failures the process cannot survive.
- Use pointer receivers for mutation or large types; keep receiver style consistent within a type.

## Concurrency

- Share memory by communicating where ownership moves; use a mutex for genuinely shared state. Prefer independent handlers or job queues over complex shared state.
- Every goroutine has an owner and an exit. Name who starts it and how context cancellation or a done channel stops it. A goroutine that outlives its purpose is a leak.
- Pass `context.Context` as the first parameter across cancellation, deadline, or request-value boundaries.

## Finding things (cheap first)

- `go doc <pkg>` / `go doc <pkg>.<Symbol>` / `go doc -all <pkg>` — read the API before reading source. This is the single biggest token saver.
- `go list ./...` to see packages; `go list -m all` for the dependency graph; `go list -json` for machine-readable module info.
- `grep`/`rg` for a symbol before opening files; read the one file that defines it, not the whole package.
- Skip `vendor/`, `*_test.go` unless testing, and generated files unless the question is about generation.

## Commands

- Format: `gofmt -w .` or `goimports -w .` (goimports fixes imports). Run on every touched file; formatting is not a debate.
- Generate: `go generate ./...` (run before build when the repo uses codegen; never hand-edit generated files)
- Build: `go build ./...`
- Vet: `go vet ./...`
- Lint: `golangci-lint run` (if the repo configures it; CI is ground truth for the canonical invocation)
- Install: `go install ./...` for local binaries, `go install example.com/cmd/foo@v1.2.3` for a pinned tool
- Test all: `go test ./...`
- Single package: `go test ./internal/foo`
- Single test: `go test -run '^TestFoo$' ./internal/foo`
- Single subtest: `go test -run 'TestFoo/case_name' ./...`
- With race detector: `go test -race -count=1 ./...`
- Fuzz: `go test -fuzz=FuzzParse -fuzztime=30s ./pkg`
- Bench: `go test -bench=. -benchmem ./...`
- Coverage: `go test -coverprofile=c.out ./... && go tool cover -func=c.out`
- Modules: `go mod tidy`, `go mod verify`, `go mod download`, `go get example.com/pkg@v1.2.3`

Prefer the task runner if the repo has one (Makefile/justfile/Taskfile) — check it first; CI is ground truth for the canonical invocation.

## Testing habits

- Table-driven tests with `t.Run` subtests; name cases so `-run` filters work.
- Use `t.Helper()`, `t.Parallel()` where safe, `t.Cleanup` for teardown.
- Golden files: compare against `testdata/` fixtures; update with a flag, not by hand.
- Fuzz targets for parsers/decoders; they find panics cheaply.
- Don't mock what you don't own; stand-ins at cut points only.

## Dependencies

- Add with `go get`, then `go mod tidy`. Pin versions; avoid `replace` to forks unless necessary.
- Check `go mod verify` and `go list -m -u all` before shipping.
- Vendoring is optional; if present, keep `vendor/` in sync with `go.mod`.

## Token-efficient habits for agents

- Read the smallest unit that answers the question: `go doc` for API, one file for implementation, never the whole module.
- Grep before read; read before edit. Don't re-read files already in context.
- Run a single targeted test rather than the whole suite when iterating; full suite only at the end.
- Use `-run` to isolate; use `-short` to skip slow tests during iteration.
- Don't paste scanner output verbatim; read it and report findings.
- Avoid `cat`-ing `go.sum`, `vendor/`, or generated files.
