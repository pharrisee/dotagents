---
name: gomponents
description: "Build, render, or edit HTML and UI in Go with gomponents (maragu.dev/gomponents): reusable Node components, HTML elements and attributes, HTML5 documents, conditional rendering, lists, and net/http integration. Use when a Go project already uses gomponents, imports maragu.dev/gomponents, or asks for pages, layouts, forms, tables, navbars, footers, lists, or components as Go functions returning Node; when converting HTML or templates to Go components; or when using gomponents helpers such as El, Attr, Text, Raw, Map, Group, If, Iff, Classes, JoinAttrs, HTML5, or http.Adapt. For html/template views or general Go HTTP handlers, use go-web."
license: MIT
---

# gomponents

gomponents is HTML components in pure Go. A component is a Go function that returns `Node`; a `Node` renders itself to an `io.Writer` as HTML5. There is no template language, code generation, or external dependency.

```sh
go get maragu.dev/gomponents@latest
```

## Mental model

Everything is a `Node`:

```go
type Node interface {
	Render(w io.Writer) error
}
```

Elements, attributes, and text share the same variadic element functions. Attributes go in the opening tag, other children go between the tags; by convention, pass attributes first.

```go
A(Href("/about"), Class("nav-link"), Text("About"))
// <a href="/about" class="nav-link">About</a>
```

Element and attribute names are rendered verbatim and must be trusted compile-time values. Attribute values and text from `Text`/`Textf` are escaped. Never build names from user input: `Data(userKey, v)` and `El(tagFromRequest)` are unsafe.

Prefer declarative composition, but components are ordinary Go functions and may use imperative code when clearer. gomponents does not validate HTML structure, just as hand-written HTML is not validated for you.

## Core helpers

| Helper | Purpose |
| --- | --- |
| `Text(s)` / `Textf(format, args...)` | HTML-escaped text; default for content and untrusted user data. |
| `Raw(s)` / `Rawf(format, args...)` | Unescaped markup for trusted strings; inline SVG and `<script>`/`<style>` bodies. Never use with unsanitized user content. |
| `Map(items, func(T) Node) Group` | Map a slice to a group of nodes. |
| `Group{...}` / `Group(nodes)` | A `[]Node` rendered as one node; use for multiple siblings or forwarding `children ...Node`. |
| `If(cond, node)` | `node` when true, otherwise `nil`; `nil` children are skipped. Evaluates `node` eagerly. |
| `Iff(cond, func() Node)` | Like `If`, but calls the function only when true. |
| `El(name, children...)` | Any element, including custom elements and SVG children. |
| `Attr(name)` / `Attr(name, value)` | Boolean or valued attribute for helpers missing from the `html` package. More than one value panics. |

## Common patterns and gotchas

- **`If` builds before checking.** `If(user != nil, Text(user.Name))` panics when `user` is nil. Use `Iff` when the node dereferences a pointer, indexes a slice, or does work worth skipping.
- **No `IfElse`.** Use two `If` calls with opposite conditions, or a `switch` inside a function for larger branches.
- **`Map` has no index.** Keep a counter in the closure, or use `maragu.dev/gomponents/x/slices` when you need index-aware `Map`/`Filter`. Packages under `x/` are experimental.
- **Building blocks forward children.** Define helpers as `func card(children ...Node) Node` and pass `Group(children)` to the root element. Caller attributes such as `ID` and `Name` then land on that root.
- **Merge classes with `JoinAttrs`.** Two `Class` calls produce two attributes and browsers keep only the first. Use `Classes` or join attributes.
- **Dynamic attributes work like dynamic elements:** `If(disabled, Disabled())`, `Classes{...}`, `Value(u.Email)`. `nil` attribute children are skipped.
- **Fragments are components.** Return the content without a layout; return a `Group` when there are several root elements.
- **Debug with `fmt.Println(node)`.** Built-in nodes implement `fmt.Stringer`.
- **`<script>` and `<style>` need `Raw`.** `Text` escapes `&&` and breaks code. Keep user data out of those bodies; pass it through `Data` attributes instead.
- **Void elements ignore non-attribute children.** `Img(Text("x"))` renders `<img>` without error.

## Imports and package layout

Dot-import the three main packages so components read like HTML. This is preferred unless the repository already uses another import style; stay consistent in every file that mentions `Node`, including handlers.

```go
import (
	. "maragu.dev/gomponents"
	. "maragu.dev/gomponents/components"
	. "maragu.dev/gomponents/html"
)
```

Put components in a package named `html` unless the project already uses another name. Export pages and fragments with descriptive names and props structs: `LoginPage(props LoginPageProps) Node`. Keep reusable building blocks unexported and lower-case: `button`, `input`, `card`, `navbar`. If a block must be exported, give it a specific name such as `SubmitButton` rather than colliding with dot-imported element names.

Alias the HTTP package to avoid clashing with `net/http`:

```go
import ghttp "maragu.dev/gomponents/http"
```

## The `html` package

Element functions take `...Node`. Attribute functions take one string, or no value for boolean attributes (`Required()`, `Disabled()`, `Checked()`). Convert numbers with `strconv.Itoa`.

Names follow HTML with Go casing: `ColSpan`, `TabIndex`, `MaxLength`, `FieldSet`, `FigCaption`, `SrcSet`, `AutoComplete`, and upper-case initialisms such as `ID`, `HTML`, `SVG`, `IFrame`, `THead`, `TBody`, `TFoot`, `HGroup`.

Name clashes get an `El` or `Attr` suffix:

| HTML name | Element | Attribute |
| --- | --- | --- |
| `cite` | `Cite` | `CiteAttr` |
| `data` | `DataEl` | `Data(name, value)` renders `data-<name>` |
| `form` | `Form` | `FormAttr` |
| `label` | `Label` | `LabelAttr` |
| `slot` | `SlotEl` | `SlotAttr` |
| `style` | `StyleEl` | `Style` |
| `title` | `TitleEl` | `Title` |

`Data("id", v)` renders `data-id="..."`; `Aria("label", v)` renders `aria-label="..."`. Deprecated aliases such as `CiteEl`, `DataAttr`, `FormEl`, `LabelEl`, `StyleAttr`, and `TitleAttr` still compile; do not use them in new code.

When unsure whether a helper exists or how it is cased, check:

```sh
go doc maragu.dev/gomponents/html | grep -i colspan
```

If no helper exists, `El` and `Attr` produce the same output.

## The `components` package

- **`HTML5`** renders a complete document: doctype, `<html>`, `<head>` with charset, viewport, title, optional description, and `<body>`. Attribute nodes in `Head` or `Body` land on those elements.

```go
func page(title, description string, body ...Node) Node {
	return HTML5(HTML5Props{
		Title:       title + " - MyApp",
		Description: description,
		Language:    "en",
		HTMLAttrs:   Group{Class("h-full")},
		Head: Group{
			Link(Rel("stylesheet"), Href("/static/app.css")),
			Script(Src("/static/app.js"), Defer()),
		},
		Body: Group{Class("min-h-full bg-gray-50"),
			navbar(),
			Main(Group(body)),
			footer(),
		},
	})
}
```

- **`Classes`** is a `map[string]bool` that renders true keys as one sorted `class` attribute. Use it for conditional classes.

```go
Button(Classes{"btn": true, "btn-primary": primary, "opacity-50": disabled}, Text(label))
```

- **`JoinAttrs`** merges attributes with the same name across direct children, including through groups at any depth, but not inside nested child elements. Use it so reusable blocks can add classes without duplicates.

```go
func button(children ...Node) Node {
	return Button(JoinAttrs("class", Group(children), Class("btn")))
}

func primaryButton(children ...Node) Node {
	return button(Class("btn-primary"), Group(children))
}

func example() Node {
	// <button class="btn-primary mt-4 btn">Save</button>
	return primaryButton(Class("mt-4"), Text("Save"))
}
```

## The `http` package

`http.Adapt` converts a handler returning `(Node, error)` into an `http.HandlerFunc`:

```go
type notFoundError struct{}

func (notFoundError) Error() string   { return "not found" }
func (notFoundError) StatusCode() int { return http.StatusNotFound }

mux.Handle("GET /users/{id}", ghttp.Adapt(func(w http.ResponseWriter, r *http.Request) (Node, error) {
	u, err := users.Get(r.Context(), r.PathValue("id"))
	if errors.Is(err, ErrNotFound) {
		return html.NotFoundPage(), notFoundError{}
	}
	if err != nil {
		return html.ErrorPage(), err
	}
	return html.UserPage(u), nil
}))
```

- The node is rendered even when an error is returned. Return an error page alongside errors for 403/404/500 responses; return `nil, err` for fragments where only a status is needed.
- If the error implements `StatusCode() int`, that status is sent; otherwise the status is 500.
- A `nil` node writes nothing. Return `nil, nil` after writing the response yourself, such as a redirect.
- Keep handler tests on `httptest.NewRecorder`; assert status and key body markers.

## Testing

Test exported pages and components with one test per component and subtests for happy, error, and edge cases. Assert the branch-specific behavior: a link that appears for one user type, a value that must be escaped, or a conditional attribute. Avoid whole-page exact-string assertions; reserve them for small fragments.

```go
func TestNavbar(t *testing.T) {
	t.Run("links to profile only when authenticated", func(t *testing.T) {
		if got := render(t, Navbar(false, "/")); strings.Contains(got, `href="/profile"`) {
			t.Fatalf("unauthenticated navbar has profile link: %s", got)
		}
		if got := render(t, Navbar(true, "/")); !strings.Contains(got, `<a href="/profile"`) {
			t.Fatalf("authenticated navbar missing profile link: %s", got)
		}
	})
}

func render(t *testing.T, n Node) string {
	t.Helper()
	var b strings.Builder
	if err := n.Render(&b); err != nil {
		t.Fatal(err)
	}
	return b.String()
}
```

Rendering exported components also catches construction panics such as `Attr` with two values. Run `go test -race ./...` when components or handlers are exercised concurrently.

## Further reading

- API docs: https://pkg.go.dev/maragu.dev/gomponents (also `/html`, `/components`, `/http`)
- Starter kit: https://github.com/maragudk/gomponents-starter-kit
- Official introduction: https://www.gomponents.com
