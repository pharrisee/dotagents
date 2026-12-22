---
name: go-audit
description: "Security audit of a Go project — finds exploitable flaws, not style or general code quality. Use when asked to security-review or audit a Go repo/service/CLI, hunt vulnerabilities, run govulncheck/gosec/staticcheck, check dependencies for CVEs, review auth, crypto, sessions or HTTP hardening, trace injection, SSRF, path traversal, secrets, races, or answer \"is this safe to ship\" for Go. For non-Go or whole-project review, use security-review or review."
license: MIT
---

# go-audit

Audit the Go code as it ships, plus its dependency graph. Scanners nominate; tracing convicts. Every finding names *file:symbol*, the reachable path from a trust boundary, the impact, and a concrete fix — never a finding from plausibility alone. Never report a flaw the code makes unreachable.

Read-only by default: audit, report, and only patch when asked. Redact secret values in output; never send exploits at anything but localhost.

## Grug mindset

- Chasing every theoretical flaw creates complexity and noise. Trace only reachable paths from trust boundaries.
- Verify a candidate before recommending an architectural fix or new security layer.
- Preserve existing security fences until their purpose and failure mode are understood.

## Phase 0 — Map

Cheap, and it aims every later step:

1. **Module**: `go.mod` (Go version — old stdlib means known CVEs), `replace` directives, `go.sum` presence, vendored tree.
2. **Entrypoints**: `cmd/*/main.go`, `main.go`, HTTP/gRPC route registration, exported API, CLI flag parsing.
3. **Trust boundaries**: where attacker-influenced bytes enter — request body/query/header, path params, uploaded files, CLI args, queue messages, third-party responses — and what they can reach: SQL, shell, filesystem, outbound HTTP, templates, `unsafe`.
4. **Secrets and config**: env/file loading, defaults, anything baked in at build time.

Completion: one paragraph — what it does, what it exposes, where untrusted data enters and what it can touch, with file references.

## Phase 1 — Scanner sweep

Run what is installed; note a missing tool as a coverage gap rather than skipping silently. Read the output, don't paste it.

| Run | Finds | Blind spot |
| --- | --- | --- |
| `govulncheck ./...` (`-mode=binary` for a built artifact) | reachable CVEs in stdlib and deps | reflection and dynamic calls hide edges |
| `gosec -quiet -fmt=json -out=/tmp/gosec.json ./...` | obvious sinks, crypto, perms | shallow, mostly intraprocedural taint |
| `staticcheck ./...` | real bugs (SA*), dead code | says nothing about authz |
| `go vet ./...` | printf, lock copying, lost cancel | shallow |
| `go test -race -count=1 ./...` | data races on exercised paths | only what tests reach |
| `go test -fuzz=Fuzz -fuzztime=60s ./...` | parser/decoder panics | only where fuzz targets exist |
| `gitleaks detect --no-banner -v` or `trufflehog filesystem . --only-verified` | committed secrets | entropy-only misses |
| `go mod verify`, `go mod tidy -diff`, `go list -m -u all` | tampering, drift, stale deps | no CVE data — that's govulncheck |

Optional when the stack warrants: `semgrep --config=p/golang`, `golangci-lint run` with `gosec` + `errcheck`, `go build -gcflags=all=-d=checkptr=2` for `unsafe` misuse.

## Phase 2 — Manual sweep

Scanners miss authz logic, taint across packages, and design-level flaws. Work these classes against the mapped boundaries; grep first, then read the call path.

- **Injection**: string-built SQL (`db.Query(fmt.Sprintf(...))`, `+` into queries), `text/template` rendering user data (fix: `html/template`), `exec.Command("sh", "-c", ...)` or `cmd.exe /c` (fix: pass an arg slice), LDAP/XPath, log forging via raw input.
- **Paths and files**: `filepath.Join(root, userInput)` does not stop `..` — clean, then verify the result stays under root; `http.Dir`/`ServeFile` traversal; zip/tar extraction writing `../` (zip slip); symlink following; `os.OpenFile` with `0666`/`0644` for secrets (want `0600`); predictable temp names (`os.CreateTemp` fixes).
- **Outbound requests (SSRF)**: user-controlled URL into `http.Client` without scheme/host allowlist; redirects followed to internal ranges; cloud metadata `169.254.169.254`; missing timeouts on the client.
- **AuthN/AuthZ**: middleware actually registered on every route (mux ordering bites); IDOR — object loaded by id with no owner/tenant check; JWT `alg:none` or key confusion, missing `exp`/`aud`/issuer validation, HMAC secret from config with a weak default; cookie flags (`Secure`, `HttpOnly`, `SameSite`); CSRF on cookie-auth state changes; login timing and user enumeration.
- **Crypto and randomness**: `math/rand` for tokens, IDs, or nonces (fix: `crypto/rand`); MD5/SHA-1 for passwords (fix: bcrypt/argon2id); ECB or reused GCM nonce/static IV; `==` on MACs/secrets (fix: `subtle.ConstantTimeCompare`); hardcoded keys; `InsecureSkipVerify: true` or `MinVersion` below TLS 1.2; custom `VerifyPeerCertificate` that always passes.
- **Secrets and leakage**: credentials in source, committed `.env`, secrets in URLs, tokens or config structs logged (`%+v`), stack traces or SQL errors returned to clients.
- **HTTP hardening**: missing `ReadHeaderTimeout`/`ReadTimeout`/`WriteTimeout`/`IdleTimeout` (Slowloris), no `http.MaxBytesReader` on bodies, unbounded `io.ReadAll`, CORS `*` with credentials, missing `X-Content-Type-Options`/HSTS/CSP where a browser is the client, open redirects from `?next=`, directory listing.
- **Concurrency and lifecycle**: unsynchronized shared maps/structs (confirm with `-race`), goroutine leaks (send on a channel nobody reads, missing `ctx` cancel), ignored `context.Context`, `time.After` in loops, `sync.WaitGroup` misuse, copying a mutex, `panic` reachable from request input (DoS even with `net/http`'s recover).
- **Resource limits**: unbounded goroutines or fan-out per request, decompression bombs, regexp compiled from user input, missing server timeouts, quadratic parsing of large payloads.
- **`unsafe`, `cgo`, reflection**: `unsafe.Pointer` arithmetic, `//go:linkname`, cgo buffers and lifetime, `reflect` driven by untrusted type/field names, `encoding/gob` or YAML decoding of untrusted input into rich types.
- **Supply chain**: `replace` to forks, unpinned `go install` in CI, missing `go.sum` entries, `GOPROXY`/`GOFLAGS` overrides, vendored code drifting from `go.mod`, build tags that change what ships.
- **Fail-open logic**: ignored errors on security paths (`_ =` on permission checks, writes, `Close` after write), defaults that allow rather than deny, TOCTOU between check and use, integer truncation in length/ID checks, auth comparisons with `<=` where `<` was meant.

## Effective Go baseline

[Effective Go](https://go.dev/doc/effective_go) is the baseline for language idiom. Style alone is not a finding; escalate an idiom failure only when it makes a reachable security path fail.

- `err` shadowed by `:=` on a security path, or an ignored error that leaves a check or write half-done.
- `recover` swallowing a failure and continuing; `panic` reachable from input.
- Type assertion without comma-ok, or a write to a nil map reachable from input.
- `defer` in a long loop retaining files or locks; copied `sync.Mutex`/`WaitGroup`.
- Goroutine closure over a loop variable on modules below Go 1.22.

## Phase 3 — Verify and triage

For each candidate, answer three questions in order: is it reachable from a boundary; is the input attacker-controlled; what does the attacker get? Trace the real call path. Cheap proof (a `_test.go`, a localhost `curl`) upgrades a finding to `[verified]`; otherwise mark `[unverified]` and say what blocked it.

Kill these before reporting: `_test.go`-only code, `// Code generated` files, `vendor/`, examples, gosec rules whose preconditions the code violates, and paths the code cannot produce.

Severity by reachability × impact:

- **Critical** — pre-auth RCE, injection, auth bypass, or secret exposure on an internet-facing surface.
- **High** — post-auth RCE/IDOR on sensitive data, credential or key leakage, TLS verification disabled in production paths.
- **Medium** — authenticated DoS, information disclosure, missing hardening with a plausible path.
- **Low** — defense-in-depth, hygiene with security relevance.

Deduplicate: one root cause, one finding, even when several tools flag it.

## Phase 4 — Report

```
## Verdict
Ship / ship after fixes / do not ship — counts by severity.

## Findings            (worst first)
[SEV] class — file:symbol
  Path:    entrypoint → ... → sink        (verified | unverified)
  Why:     one sentence of impact.
  Fix:     the concrete change — function, parameter, config key.

## Checked clean
Scanners run and their result; classes walked with nothing found.
Absence of findings is evidence only when listed here.

## Coverage gaps
Tools missing, build tags not built, dynamic/infra/third-party surface not tested.
```

The "Checked clean" section is mandatory: it separates "nothing there" from "didn't look". Close with residual risk in one or two lines — what a follow-up dynamic test or infra review should target.
