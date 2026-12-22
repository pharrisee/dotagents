---
name: go-dev
description: "Go development workflow: project layout, idioms, commands, diagnostics, generics, concurrency, testing, and token-efficient habits for agents. Use when working in a Go codebase — building, testing, navigating modules, formatting, naming, handling errors, profiling, or reviewing goroutines. Complements go-audit (security)."
license: MIT
---

# Go development workflow

Practical habits for working in a Go codebase efficiently. Use [Effective Go](https://go.dev/doc/effective_go) as the baseline for language-level style; this skill adds modules, generics, tooling, and current practice. For security see go-audit.

## Grug mindset

- Complexity is the default risk. Prefer a small, direct implementation over an abstraction until a stable cut point emerges.
- Reach for 80/20 solutions that deliver the required behavior without speculative hooks or future-proofing.
- Prototype to understand the shape of the system before factoring it across packages or interfaces.
- Keep behavior near the code that uses it. Understand why a fence exists before removing or reshaping it.
- Add the smallest test that reproduces a bug, and prefer integration tests at stable boundaries over large unit-test or mock layers.
- Invest in the debugger and other tools that make the state of a running program obvious.

## Project layout

- One module can contain a package, a command, or both. Put `go.mod` at the module root and match the module path to the import/repository path.
- Initialize dependency tracking with `go mod init <module-path>`; if a module might be published, use the repository location as its module path.
- Keep `go.mod` and `go.sum` in the repository. Let `go` commands manage them; `go.sum` should not be edited by hand.
- Start a basic package at the module root. Start a simple command at the module root with `main.go`; split large commands across files in the same package.
- Use `internal/` for supporting packages that must not be imported outside the module. Keep importable library packages in directories that match their API names; a shared package's location and public API depend on design, not a conventional `pkg/` directory.
- Use `cmd/<name>/` for each command in repositories with multiple commands or both commands and importable packages. Use separate modules when packages are meant to be released independently.
- Server binaries can live in `cmd/`, with self-contained implementation packages in `internal/`; put supporting non-Go assets and tooling outside the Go package tree.
- Don't over-structure early: a flat package is fine until a second concern appears. Resist `utils`, `helpers`, `common`.
- Generated files: mark with `// Code generated ... DO NOT EDIT.` and commit them; never hand-edit.

## Idioms

- Run `gofmt`/`goimports` on every touched file. Use `MixedCaps`, no underscores; use lowercase one-word package names and drop package-name stutter (`bufio.Reader`, `ring.New`, `once.Do`).
- Use `if`/`switch` initializers to scope errors and temporaries; write multiway branches as `switch`; use labeled `break`/`continue` when nesting requires it.
- Return multiple values instead of out-parameters. Name results only when they clarify the signature or a short function uses a bare `return`.
- Use `new` for zeroed values and `make` only for slices, maps, and channels; prefer composite literals (`&T{...}`) over allocate-then-assign.
- Use comma-ok for map lookups and type assertions; use the blank identifier for intentional discards; compose with embedding rather than forwarding boilerplate.
- Getters drop `Get`: `obj.Owner()`, `obj.SetOwner(user)`. One-method interfaces use `-er` names (`Reader`, `Writer`, `Formatter`).
- Every exported name and package needs a doc comment. Begin package comments with `Package name`; begin command package comments with the command name. Begin exported declarations with the declared name.
- Keep comments complete and helpful; explain behavior, results, and side effects rather than restating implementation.
- Aim for useful zero values. Document what a zero value provides and whether a type is safe for concurrent use.
- Use guard clauses instead of `else` after a return. Wrap returned errors with origin context: `fmt.Errorf("parse config %s: %w", path, err)`. Error strings stay lowercase and omit trailing punctuation.
- Defer cleanup immediately after successful acquisition: `defer f.Close()`, `defer mu.Unlock()`. Deferred arguments evaluate when `defer` runs and calls run LIFO; keep defer out of long loops. Use panic only for impossible states or init failures the process cannot survive.
- Use pointer receivers for mutation or large types; keep receiver style consistent within a type.

## Generics

- Use type parameters only when shared operations justify the abstraction. The constraint must support every operation in the generic body.
- Use predeclared constraints such as `comparable` for map keys and `~int` or interface unions only when the actual set of types is intentional.
- Prefer an ordinary interface or the standard library when dynamic dispatch expresses the behavior more clearly than compile-time type parameters.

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

- Format: `gofmt -w <files>` or `go fmt ./...`; `go fmt` formats packages and is the package-level standard command.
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
- Fuzz: `go test -fuzz=FuzzParse -fuzztime=30s ./...`
- Bench: `go test -bench=. -benchmem ./...`
- Unit coverage: `go test -coverprofile=coverage.out ./... && go tool cover -func=coverage.out`
- Modules: `go mod tidy`, `go mod verify`, `go mod download`, `go get example.com/pkg@v1.2.3`
- Integration coverage: `go build -cover -o app .`, run with `GOCOVERDIR=<dir>`, then `go tool covdata percent -i=<dir>`
- CPU/heap profile: collect a profile during tests or from `net/http/pprof`, then inspect it with `go tool pprof`
- For HTTP handlers, templates, SSE, WebSockets, browser assets, or database-backed web flows, use go-web.

Prefer the task runner if the repo has one (Makefile/justfile/Taskfile) — check it first; CI is ground truth for the canonical invocation.

## Testing habits

- Table-driven tests with `t.Run` subtests; name cases so `-run` filters work.
- Use `t.Helper()`, `t.Parallel()` where safe, `t.Cleanup` for teardown.
- Golden files: compare against `testdata/` fixtures; update with a flag, not by hand.
- Fuzz targets for parsers/decoders; they find panics cheaply.
- Don't mock what you don't own; stand-ins at cut points only.

## Dependencies

- Add with `go get`, then `go mod tidy`. Use a minimum required version in `go.mod`; use `replace` only for a deliberate local or forked-module workflow.
- Check `go mod verify` and `go list -m -u all` before shipping.
- Vendoring is optional; if present, keep `vendor/` in sync with `go.mod`.

## Token-efficient habits for agents

- Read the smallest unit that answers the question: `go doc` for API, one file for implementation, never the whole module.
- Grep before read; read before edit. Don't re-read files already in context.
- Run a single targeted test rather than the whole suite when iterating; full suite only at the end.
- Use `-run` to isolate; use `-short` to skip slow tests during iteration.
- Don't paste scanner output verbatim; read it and report findings.
- Avoid `cat`-ing `go.sum`, `vendor/`, or generated files.

## Official references

- [Effective Go](https://go.dev/doc/effective_go)
- [Go Doc Comments](https://go.dev/doc/comment)
- [Organizing a Go module](https://go.dev/doc/modules/layout)
- [Managing dependencies](https://go.dev/doc/modules/managing-dependencies)
- [Diagnostics](https://go.dev/doc/diagnostics)
