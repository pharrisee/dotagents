---
name: templ
description: "Build, render, or edit HTML and UI in Go with templ (github.com/a-h/templ): .templ components, Go expressions, control flow, attributes, composition, children, CSS, scripts, fragments, HTTP handlers, and testing. Use when a Go project already uses templ, imports github.com/a-h/templ, has *.templ files, or asks for pages, layouts, forms, tables, navbars, footers, lists, or components using templ syntax; when running templ generate or templ fmt; or when using templ.Component, templ.Handler, templ.KV, templ.Raw, templ.JSFuncCall, templ.OnceHandle, templ.Fragment, templ.WithNonce, or templ.Flush. For gomponents, use gomponents; for html/template or general Go HTTP handlers, use go-web."
license: MIT
---

# templ

templ builds HTML with Go. Components live in `*.templ` files and compile into Go functions returning `templ.Component`. There is no runtime template parsing, no template language to learn, and no required client-side JavaScript.

```sh
go install github.com/a-h/templ/cmd/templ@latest
# Or as a Go tool (Go 1.24+):
go get -tool github.com/a-h/templ/cmd/templ@latest
```

Add the module to the project with `go get github.com/a-h/templ`. Pin the CLI and module versions together; a version mismatch can make generated code fail to compile.

## Core workflow

1. Write components in `*.templ`.
2. Run `templ generate` to create `*_templ.go`.
3. Run `go build`, `go test`, or `go run .` with the generated files.

- `templ generate` recurses through the tree; `templ generate -f header.templ` handles one file.
- `templ generate -watch` watches and regenerates during development; generated code is not production-optimised.
- `templ fmt .` formats templates; `templ fmt -fail .` fails CI when formatting is needed.
- `templ lsp` powers editor support; normally started by an IDE extension.
- Never hand-edit `*_templ.go`; regenerate after every `.templ` change and before build or test.
- A `.templ` file starts with a Go package and imports, and may contain ordinary Go declarations alongside components.

## Components

A `templ` block becomes a Go function returning `templ.Component`:

```templ
package main

templ Hello(name string) {
	<div>Hello, { name }</div>
}
```

```go
func Hello(name string) templ.Component
```

`templ.Component` has `Render(ctx context.Context, w io.Writer) error`. Components follow Go export rules: an uppercase component name is importable from other packages, a lowercase name is package-private. Components can be methods on types: `templ (d Data) Method() { ... }`.

A component may write partial output before returning an error. Buffer first if the caller needs complete output or nothing; `templ.Handler` buffers by default.

Code-only components implement `templ.ComponentFunc(func(ctx context.Context, w io.Writer) error)`. They bypass template escaping, so escape untrusted content yourself with `templ.EscapeString`.

## Syntax

- Elements must be closed. Void elements such as `<hr/>` render as `<hr>` without a closing tag.
- Output HTML is automatically minified; tests should not depend on whitespace or pretty formatting.
- `{ expression }` interpolates Go strings, numbers, booleans, defined types, and functions returning a value or `(value, error)`. Values are escaped with context-aware HTML rules; a returned error fails `Render` with location context.
- `if`, `switch`, and `for` work inside components as Go control flow.
- Inside text, a line starting with `if`, `switch`, or `for` is parsed as control flow. To render those words literally, use a string expression such as `{ "for a day" }` or capitalise the first letter.
- Use `@Component()` to render another component, or `@component` for a component value. `@` after whitespace is a component call; email addresses such as `user@example.com` stay text. Wrap literal `@` in a string expression.
- Components can take `templ.Component` parameters and are rendered with `@component`. Use `templ.Join(a(), b())` to combine components.
- Pass children with `@wrap() { ... }` and render them in the child with `{ children... }`. Code components use `templ.WithChildren`, `templ.GetChildren`, and `templ.ClearChildren`.
- `@templ.Raw(html)` renders trusted unescaped HTML. Escape untrusted values with `html.EscapeString` before combining, or use a normal `{ value }` expression.
- `<!DOCTYPE html>` can be written directly in a component.

## Attributes

```templ
<a href="/about" class="nav-link" data-id={ item.ID }>About</a>
<input type="email" name="email" required/>
<input type="checkbox" checked?={ isChecked }/>
<div
	if highlight {
		class="highlight"
	}
>
	{ content }
</div>
<div { attrs... }>Spreads templ.Attributes</div>
```

- Constant attributes use quotes; dynamic values use `{ expr }` and are HTML-attribute escaped.
- Boolean attributes support presence syntax (`required`) and expression syntax with `?`: `disabled?={ !enabled }`.
- Put `if` inside an open tag for conditional attributes.
- Spread attributes with `{ attrs... }`, where `attrs` is `templ.Attributes` (`map[string]any`); spread values are sanitized by key and value type.
- Attribute key expressions such as `{ "data-" + key }="value"` are sanitized at render time. Unsafe names become `data-templ-failed-sanitization`.
- `srcdoc`: a string is escaped as text; pass a component to render HTML inside the attribute.
- `templ.JSONString(v)` serialises a value for JSON-bearing attributes such as `x-data` or `hx-vals`.

### URLs and event handlers

- URL attributes such as `href`, `src`, `action`, and `formaction` are sanitized against dangerous schemes; failures become `about:invalid#TemplFailedSanitizationURL`.
- `data:` and `blob:` URLs fail sanitization, including in `img src`. Wrap a trusted value in `templ.SafeURL(...)` to bypass it.
- Use `templ.URL(value)` for custom URL attributes such as htmx `hx-get`.
- Sanitization checks schemes only: never put untrusted input in `<script src={ url }>`.
- `on*` and htmx `hx-on*` attributes expect a `templ.ComponentScript`, such as a `script` template or `templ.JSFuncCall(...)`.
- `templ.JSFuncCall` arguments are JSON-encoded, so they are safe for server data. `templ.JSExpression` and `templ.JSUnsafeFuncCall` emit raw JavaScript: use only with compile-time constants or trusted values.
- templ does not understand executable attributes from Alpine.js (`x-*`), Datastar (`data-on-*`), or htmx attributes such as `hx-vals` containing `js:` / `javascript:`. Never put untrusted input in them.

## CSS and scripts

- Use `class={ "button", templ.KV("is-primary", primary) }` for static and conditional class names; maps of class name to bool also work. Class names are sanitized; `templ.SafeClass` bypasses sanitization for trusted values.
- `style` accepts strings, maps, `templ.KV`, `templ.SafeCSS`, and `templ.SafeCSSProperty`. Dynamic CSS is sanitized to prevent CSS injection; the `Safe*` types bypass sanitization only for trusted values.
- `css name() { ... }` defines scoped CSS components. They generate unique class names, emit `<style>` once per request, and accept arguments. Dynamic property values are sanitized; use `templ.SafeCSSProperty` only for trusted values. Use the CSS middleware to serve a shared `/styles/templ.css` stylesheet.
- Standard `<style>` elements are output without changes. Do not interpolate untrusted data into them.
- Prefer standard `<script>` tags and imported/bundled JavaScript over templ's legacy `script` templates. `script name(args...) { ... }` definitions are still useful for event handlers via `templ.ComponentScript`.
- Send data to the client with `data-*` attributes plus `templ.JSONString`, or a JSON script element with `@templ.JSONScript("id", data)`. Inside `<script>`, documented `{{ value }}` interpolation is escaped for the JavaScript context, but keep complex or untrusted data in JSON data blocks rather than generating code.
- Add a global script or stylesheet once per response with a handle created at package scope: `var h = templ.NewOnceHandle()` and `@h.Once() { ... }`. Do not create a new handle inline at the use site.
- For CSP, generate a cryptographically random nonce per request, set the CSP header, and pass the value through `templ.WithNonce(r.Context(), nonce)`.

## Context and view models

- Components receive the render context as the implicit `ctx` variable. Access it with `ctx.Value(key)` or pass `ctx` to helpers.
- Context is untyped and missing or wrongly typed values panic at runtime. Use explicit parameters for most data; reserve context for cross-cutting request data such as auth, locale, theme, or nonce.
- Define private key types and type-safe accessor functions so templates do not assert types directly. Middleware can place request values into `r.Context()` before rendering.
- Pass display-focused view-model structs into templates instead of database models or service clients. Keep data loading, authorization, and error handling in handlers; components should be idempotent and render only their inputs.

## HTTP and fragments

- `templ.Handler(component, opts...)` returns an `http.Handler`. Options include `templ.WithStatus`, `templ.WithContentType`, `templ.WithErrorHandler`, `templ.WithFragments`, and `templ.WithStreaming`.
- `templ.Handler` buffers the rendered component by default so rendering errors can still produce a proper status and no partial response is sent. For manual handlers, call `component.Render(r.Context(), w)`.
- `templ.WithStreaming()` plus `@templ.Flush() { ... }` streams output as parts become available. Once the first bytes are sent, status and headers cannot be changed.
- Fragments use `@templ.Fragment("name") { ... }` in a page. Render a fragment with `templ.Handler(Page(), templ.WithFragments("name"))` or `templ.RenderFragments(ctx, w, page, "name")`.
- The whole template still executes when rendering a fragment; only matching fragment output is written. Nested fragments render with their parent. Fragments are useful for htmx partial swaps.
- Static rendering uses `component.Render(ctx, writer)` to a file, buffer, or response body.

## Forms

templ is not a form framework. Use normal HTML forms and server handlers:

1. Define a view model with field values, errors, and validation methods.
2. Render inputs with `value={ model.Name }`, `templ.KV("has-error", model.NameHasError())`, and validation messages.
3. Protect cookie-authenticated POST forms with CSRF tokens, such as `gorilla/csrf`, included as a hidden field.
4. Parse with `r.ParseForm()`, decode with `net/http` or `gorilla/schema`, validate, then either re-render the form with errors or perform the write and redirect.

## Testing

Render components into a buffer or pipe, then assert with `strings.Contains` for small blocks or `goquery` for DOM structure and text. Add `data-testid` attributes to make selectors stable. Test branch-specific behavior: validation errors, conditional attributes, escaping, and user-specific links.

```go
func TestHello(t *testing.T) {
	var b strings.Builder
	if err := Hello("<script>").Render(context.Background(), &b); err != nil {
		t.Fatal(err)
	}
	if strings.Contains(b.String(), "<script>") {
		t.Fatalf("untrusted text was not escaped: %s", b.String())
	}
}
```

Test handlers through `httptest.NewRecorder` or `httptest.NewServer` and assert status, headers, and key body markers. Test components at the component level and handlers at the HTTP level rather than repeating every detail in whole-page snapshots. Snapshot diffs are available through `templ/generator/htmldiff` and require `prettier` on `PATH`.

## Security checklist

- Treat `{ value }`, `templ.URL`, attribute escaping, and URL sanitization as active XSS protection; do not bypass them with `templ.Raw`, `templ.SafeURL`, `templ.SafeCSS`, `templ.SafeCSSProperty`, `templ.SafeClass`, `templ.JSUnsafeFuncCall`, or `templ.JSExpression` on untrusted input.
- Never bypass templ escaping in `<script>`, `<style>`, event handlers, framework executable attributes, or `<script src>`. Prefer JSON data blocks for untrusted data and keep executable code constant.
- Keep authorization and CSRF checks on the server; hidden fields and client-side checks are not security boundaries.
- Use `templ.WithNonce` and a strict CSP when generated inline scripts must run.
- Escaping only covers templ's known contexts; third-party JavaScript libraries and custom attributes need their own output handling.

## Further reading

- Guide: https://templ.guide
- Source and examples: https://github.com/a-h/templ
- API reference: https://pkg.go.dev/github.com/a-h/templ
