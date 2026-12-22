---
name: htmx
description: "Build hypermedia-driven web apps with htmx 4: hx- request attributes, triggers, targeting, swaps, forms, attribute inheritance, out-of-band swaps and hx-partials, boosting, browser history, request/response headers, streaming HTML (SSE, WebSocket, multipart), client-side scripting hooks, CSP and security hardening. Use when a project includes htmx or asks for hx-* attributes, partial HTML swaps, progressive enhancement without JSON APIs, or htmx config, events, or extensions. For the Go server side, use go-web."
license: MIT
---

# htmx (v4)

This skill targets **htmx 4.x** (documented against 4.0.2), not htmx 1.x or 2.x. Where 4.x changed behavior from 2.x it is called out inline: explicit attribute inheritance, `4xx`/`5xx` responses swapped by default, and server-request history instead of DOM snapshots. If a project pins htmx 2.x, check those sections and the migration notes at the end before applying anything here.

htmx generalizes HTML's hypermedia controls: any element can issue a request, any event can trigger it, and the response HTML can be placed anywhere in the DOM. The server returns HTML fragments, not JSON. Install a single JS file, no build step:

```html
<script src="https://cdn.jsdelivr.net/npm/htmx.org@4.0.2"></script>
<!-- or vendored/self-hosted: <script src="/js/htmx.min.js"></script> -->
```

Extensions load after core (`<script src=".../dist/ext/hx-sse.js"></script>`); `htmax.js` bundles the common ones.

## Requests

```html
<button hx-get="/info">Get</button>
<form hx-post="/save" hx-target="#result" hx-swap="outerHTML">...</form>
```

- Verbs: `hx-get`, `hx-post`, `hx-put`, `hx-patch`, `hx-delete`, `hx-query`. Or `hx-action="/url" hx-method="GET"`.
- Default trigger: `change` for `input`/`textarea`/`select`, `submit` for `form`, `click` otherwise.
- `hx-trigger="mouseenter"` overrides it. Modifiers: `once`, `changed`, `delay:500ms`, `throttle:1s`, `from:<selector>`, `target:<selector>`, `prevent`, `stop`/`consume`, `halt`, `capture`, `passive`. Multiple triggers comma-separated.
- Filters: `hx-trigger="keyup[key=='Enter']"` (resolved against the event, then global; `this` is the element). Uses `eval()`.
- Special events: `load`, `revealed`, `intersect` (with `root:`, `rootMargin:`, `threshold:` options).
- Polling: `hx-trigger="every 2s"`; load polling: `hx-trigger="load delay:1s"` + `hx-swap="outerHTML"`.

## Targeting and swapping

- `hx-target="#out"` takes extended selectors: plain CSS, `this`, `closest <sel>`, `find <sel>`, `next [<sel>]`, `previous [<sel>]`, `body`, `document`, `window`, `host` (shadow root host), `global <sel>` (escape shadow DOM). Default target is the requesting element.
- `hx-swap` styles: `innerHTML` (default), `outerHTML`, `outerSync`, `before`/`beforebegin`, `prepend`/`afterbegin`, `append`/`beforeend`, `after`/`afterend`, `delete`, `none`, `innerMorph`, `outerMorph`, `textContent`.
- Swap options after the style: `swap:100ms`, `settle:50ms`, `transition:true`, `ignoreTitle:true`, `strip:true`, `focusScroll:true`, `swapEmpty:true`, `scroll:top|bottom`, `show:top|bottom`, `target:<sel>`.
- `hx-select="#part"` extracts a subelement of the response; `hx-select-oob="#a,#b"` pulls extra out-of-band elements from it.
- `hx-preserve` (matched by stable `id`) keeps an element untouched across swaps. Morph swaps preserve focus, video state, and similar live state.

## Forms

- The request element includes its own `value`; a `form` includes all its inputs; any request with a body (not `GET`/`DELETE`) includes the associated form's inputs.
- `hx-include="<sel>"` adds other elements' values; `hx-vals='{"draft": true}'` adds computed values (`js:` prefix to evaluate at request time).
- File uploads: `hx-encoding="multipart/form-data"`.
- Forms validate via the HTML5 Validation API before requesting; set `hx-validate="true"` on non-form elements to validate them.

## Attribute inheritance (changed in htmx 4)

Inheritance is explicit by default. Hoist attributes with the `:inherited` modifier, and merge child values with `:append`:

```html
<body hx-headers:inherited='js:{"X-CSRF-Token": getCsrfToken()}'>
<div hx-confirm:inherited="Are you sure?">
  <button hx-delete="/account">Delete</button>
</div>
<div hx-vals:inherited="tenant:acme">
  <button hx-post="/save" hx-vals:append="source:save-btn">Save</button>
</div>
```

Verbs (`hx-get`, ...), `hx-action`, and `hx-trigger` are never inherited. `htmx.config.implicitInheritance = true` restores the htmx 2 behavior.

## Multiple targets from one response

- Out-of-band: in the response, `<div id="message" hx-swap-oob="true">...</div>` replaces `#message` on the page. Value may be a swap style (`beforeend`, ...).
- Partials (htmx 4): `<hx-partial hx-target="#messages" hx-swap="beforeend">...</hx-partial>` (or `id="messages"` as target shorthand; `<template hx type="partial">` for template engines that strip unknown tags).
- Responses containing only OOB/partial elements skip the main swap. Override globally with `allowEmptySwapAfterOOB:true` or per element with `swapEmpty:true`.

## Coordination and UX

- `hx-sync="closest form"` on an input plus `hx-sync="this:replace"` on the form aborts superseded requests. Send the `htmx:abort` event to cancel an in-flight request.
- Indicators: htmx toggles the `htmx-request` class on the requesting element; a child with class `htmx-indicator` fades in. `hx-indicator="<sel>"` puts the class elsewhere.
- `hx-disable="<sel>"` sets `disabled` while the request is in flight.
- `hx-confirm="Are you sure?"` prompts first; `js:fn()` may return a promise resolved with `true` to continue.

## Boosting and history

- `hx-boost:inherited="true"` turns anchors/forms into fetch requests targeting `body` by default, keeping the JS environment and enabling progressive enhancement (plain links still work without JS). Degrades gracefully; requires care not to redefine globals.
- `hx-push-url="true"` / `hx-replace-url="true"` update history. Pushed URLs must render a full page on direct navigation.
- htmx 4 history navigations issue a real server request instead of restoring a DOM snapshot. `hx-history-elt` limits restoration to one element. `htmx.config.history`: `true` (default), `"reload"`, `false`. `hx-history-cache` extension restores the htmx 2 snapshot behavior from `sessionStorage`.

## Headers and response codes

Request headers: `HX-Request: true`, `HX-Boosted`, `HX-Current-URL`, `HX-Request-Type` (`partial`/`full`), `HX-Source`, `HX-Target` (both `tag#id`), `HX-History-Restore-Request`. Add your own with `hx-headers` or the `htmx:config:request` event.

Response headers: `HX-Location`, `HX-Push-Url`, `HX-Redirect`, `HX-Refresh`, `HX-Replace-Url`, `HX-Reswap`, `HX-Retarget`, `HX-Reselect`, `HX-Trigger` (fires client events).

By default htmx swaps all responses except `204` and `304` (htmx 4 swaps `4xx`/`5xx` too; htmx 2 did not). Per status code:

```html
<form hx-post="/submit"
      hx-status:422="target:#validation-errors"
      hx-status:5xx="target:#server-error"
      hx-status:503="swap:none">
```

Exact code wins over `50x`, which wins over `5xx`. Globally: `htmx.config.noSwap` (e.g. `[204, 304, "4xx", "5xx"]` for htmx 2 behavior). `hx-config="timeout:5s"` sets per-request fetch options (`timeout`, `credentials`, `cache`, `redirect`, `referrer`, `integrity`, `validate`); `mode` is deliberately not settable there.

## Streaming HTML

- SSE (`hx-sse` extension), recommended default: server streams `text/event-stream`; event content is swapped as it arrives.
- WebSockets (`hx-ws`): `hx-ws:connect="/chat"` opens on load, `hx-ws:send` on a form sends values as JSON; bidirectional.
- Multipart (`hx-multipart`): `multipart/mixed` parts swapped as they arrive; best HTTP semantics, least server-framework support.

## Caching

Standard HTTP caching applies. Use `Vary: HX-Request` when the same URL serves full pages and fragments. `hx-ptag` extension skips unchanged polls.

## Client-side scripting

- Listen to events: `document.body.addEventListener('htmx:after:init', e => ...)`. `htmx.config.logAll = true` logs every event.
- `htmx` API: `ajax`, `find`, `findAll`, `process`, `swap`, `initialize`, `on`, `onLoad`, `trigger`, `registerExtension`, `parseInterval`, `timeout`.
- `hx-on:click="..."` inline handlers: `this`, `event`, event detail fields, and htmx methods are in scope. Requires `eval()`.
- Alpine.js works out of the box; `hx-alpine-compat` smooths corner cases. `hx-live` is htmx's own DOM-reactive scripting (`q()` selector, `:text="..."` bindings).
- Web components: call `htmx.process(shadowRoot)` in `connectedCallback()`; htmx does not initialize them automatically.

## Security

- Escape all untrusted content. If injecting raw HTML, scrub it and whitelist allowed tags/attributes; htmx attributes (`hx-*`, `data-hx-*`) in injected content are an XSS amplifier.
- Wrap untrusted raw content in an element with `hx-ignore`; it cannot be re-enabled by injected descendants.
- CSP: htmx's eval features (event filters, `hx-on`, `js:`/`javascript:` values) need `unsafe-eval` unless the `hx-csp` extension runs with `safeEval:true`. `hx-csp` also gates attribute processing behind a nonce and sets up Trusted Types.
- Requests default to `mode: "same-origin"`; injected markup cannot widen it. For legitimate CORS, set `htmx.config.mode = "cors"` globally and constrain origins with CSP `connect-src`.
- CSRF: typically server-side; send tokens with `hx-headers:inherited` on `html` or `body`.

## Animation

CSS transitions apply automatically to swapped content with stable ids. View transitions: `htmx.config.transitions = true`, `hx-swap="... transition:true"`, or `hx-boost="transition:true"`; override the 250ms cross-fade default.

## Configuration and debugging

```html
<meta name="htmx-config" content='{"defaultSwap":"innerHTML"}'>
```

Common options: `logAll`, `prefix` (`data-hx-`), `transitions`, `history`, `mode`, `defaultSwap`, `indicatorClass`, `requestClass`, `defaultTimeout` (60s), `noSwap`, `allowEmptySwapAfterOOB`, `implicitInheritance`, `morphIgnore`, `morphSkip`, `morphSkipChildren`, `metaCharacter`. `prefix`, `extensions`, and `metaCharacter` must be set via meta tag before initialization.

Debugging: console errors/warnings are automatic; `monitorEvents(htmx.find("#el"))` in the console shows what events fire; use the unminified build for breakpoints.

## Migrating from htmx 2

Three behavioral changes: explicit inheritance by default, `4xx`/`5xx` responses swapped by default, server-request history instead of snapshots. Run the checker:

```sh
npx htmx.org@4.0.2 upgrade-check -- ./path/to/project
```
