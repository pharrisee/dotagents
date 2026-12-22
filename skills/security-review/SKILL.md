---
name: security-review
description: "Deep exploitability audit of a codebase, service, infrastructure change, or data flow — trace attacker-controlled input to a sink, prove reachability, convict or kill each candidate. Use when asked to find vulnerabilities, trace injection or SSRF or traversal, hunt authz bypass, review a trust boundary, or verify a suspected flaw. For a fast pre-launch checklist of an AI-built web app, use vibe-security; for Go scanners and CVE tracing, use go-audit."
license: MIT
---

# Security review

Find reachable flaws from trust boundaries. Separate scanner or review candidates from verified findings; never report unreachable or theoretical behavior as a flaw.

## Grug mindset

- Prefer direct, bounded controls over speculative security frameworks.
- Fix the reachable trust-boundary failure first; do not add abstractions or policy layers without a concrete need.
- Preserve existing security fences until their purpose and failure mode are understood.

## Map

1. Identify entrypoints, exposed APIs, CLI inputs, configuration, data stores, outbound calls, and third-party dependencies.
2. Mark trust boundaries and attacker-influenced inputs.
3. Trace each candidate input to sensitive operations or secrets.
4. Inspect authentication, authorization, session, validation, and error-handling boundaries.

## Sweep

- Injection: shell, SQL, template, log, XPath, LDAP, and deserialization sinks.
- Access: missing authentication, IDOR, privilege or tenant confusion, and fail-open checks.
- Secrets: hardcoded credentials, leakage in logs or errors, unsafe storage, and overly broad permissions.
- Web: session and cookie flags, CSRF, CORS, redirect handling, request-size limits, and security headers.
- Supply chain: dependency risk, unpinned tooling, unsafe build or CI configuration, and generated secrets.
- Files and processes: traversal, symlink or archive extraction, untrusted executable input, and unsafe permissions.
- Data and concurrency: unsafe deserialization, race or TOCTOU behavior, denial of service, and resource exhaustion.

## Reporting

For each finding state:

- `file:symbol` or `file:line`
- reachable path from a trust boundary
- attacker-controlled input
- impact
- concrete fix
- verification state: verified or unverified

Rank by reachability times impact. End with checks performed and coverage gaps. Read-only by default; change code only when requested.
