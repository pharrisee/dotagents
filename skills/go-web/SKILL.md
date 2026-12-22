---
name: go-web
description: "Build and maintain Go web applications with net/http, HTML templates, static CSS and JavaScript assets, Server-Sent Events, WebSockets, middleware, sessions, databases, and browser/server integration. Use for HTTP handlers, routing, templating, SSE streams, WebSocket upgrades, authentication, CORS, CSRF, graceful shutdown, or integration tests. For templ components and pages, use templ. For gomponents components and pages, use gomponents."
license: MIT
---

# Go web development

Prefer the standard library unless a framework or library is already established in the repository. Use [Effective Go](https://go.dev/doc/effective_go) as the baseline for language idiom; this skill covers the web-specific rules.

## Grug mindset

- Prefer the smallest server implementation that handles the real flow. Do not introduce frameworks, queues, or state machines without measured need.
- Keep each handler's behavior close to the route and render the data it owns. Add packages or middleware only when a cut point becomes stable.
- Prototype a real request/response, SSE stream, or WebSocket exchange before designing protocols around it.
- Prefer integration tests with real `net/http` handlers and a small end-to-end suite over mock-heavy unit tests.

## Language and API idioms

- Accept interfaces such as `http.Handler`, `io.Reader`, and `io.Writer`; return concrete types. Middleware is `func(http.Handler) http.Handler`.
- Return errors with context; map them to status codes at one boundary. Keep panics out of request handling.
- `defer r.Body.Close()` after acquiring the body; check write and flush errors where the protocol depends on them.
- Pass `context.Context` first; every background goroutine needs an owner, a stop path, and cleanup on disconnect.

## HTTP and routing

- Put `net/http` routing, handler, middleware, and server lifecycle code behind small, testable interfaces.
- Register routes explicitly; keep path and method validation at the boundary.
- Use `http.Server` read, write, and idle timeouts; configure graceful shutdown with signal cancellation and a bounded drain period.
- Limit request bodies and multipart uploads before decoding.
- Put CORS policy and CSRF protection at the application boundary; do not assume browser JavaScript is trusted.
- Use secure cookies and appropriate `Secure`, `HttpOnly`, and `SameSite` settings.

## Templates and browser assets

- Use `html/template` for untrusted data; escape at rendering, not by assembling HTML strings.
- Serve CSS and JavaScript with appropriate cache, content type, and static-asset policies.
- Keep templates, partials, and page data co-located where the repository already follows that pattern.
- Test rendered HTML for XSS escaping and for user-visible page state, not only template execution.

## gomponents

When the repository uses gomponents (`maragu.dev/gomponents`) or wants pure-Go HTML components, follow the [gomponents](../gomponents/SKILL.md) skill. Keep the HTTP boundary, escaping, static-asset, and integration-test rules in this skill.

## templ

When the repository uses templ (`github.com/a-h/templ`, `*.templ` files), follow the [templ](../templ/SKILL.md) skill. Run `templ generate` before build or test, and keep the HTTP boundary, escaping, static-asset, and integration-test rules in this skill.

## SSE

- Set the content type to `text/event-stream`, disable buffering/proxy buffering when needed, and send keep-alives so intermediaries do not idle the stream.
- Tie stream lifetime to `r.Context()` and remove all subscribers or goroutines on disconnect.
- Bound reconnection, subscriber count, and fan-out; size event payloads before broadcast.
- Preserve event IDs and send deterministic retry values when clients must resume.

## WebSockets

- Upgrade only after authentication and authorization have completed.
- Validate WebSocket origin against an explicit application policy.
- One goroutine should own writes; use a serial write channel or mutex rather than concurrent `WriteMessage` calls.
- Apply read limits and deadlines, handle close frames, and implement bounded ping/pong health checks.
- Enforce maximum message size and fan-out rate; close abusive connections.
- Replace direct use of user-supplied topics or rooms with allowlisted server-side routing.

## Data and sessions

- Keep database access behind narrow repository or service boundaries.
- Use parameterized `database/sql` queries and transactions for atomic multi-step writes.
- Scope sessions and authenticated identities to the server-side user or tenant; do not trust browser state for authorization.
- Add a timeout and cancellation policy to database operations and outbound HTTP calls.

## Testing

- Test handlers with `httptest.NewServer` or `httptest.NewRecorder` and real request bodies.
- Test middleware chains from the outside, including auth failures and context propagation.
- Exercise SSE disconnect and reconnect behavior; test fan-out and cleanup.
- Test WebSocket handshake, origin policy, close handling, message limits, and concurrent writes.
- Run `go test -race ./...` for concurrent HTTP, SSE, and WebSocket paths.
- For browser behavior, add focused end-to-end tests without replacing HTTP integration coverage.
