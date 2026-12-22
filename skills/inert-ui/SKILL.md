---
name: inert-ui
description: "Build server-rendered interactive UI with inert-ui (inertui.dev) in React 19/Next.js, Solid 2, Astro 7, Svelte 5/SvelteKit, plain HTML, web components, htmx, or server-driven UI. Use when a project imports inert-ui/react, inert-ui/solid, inert-ui/astro, inert-ui/svelte, inert-ui/shadow, or inert-ui/commands; uses inert-ui components or CSS variables; or asks for dialogs, popovers, menus, selects, tabs, toasts, tables, forms, fields, or HTML-first interactive components without client-side state. Covers in* props, triggers, callbacks, styling, commands, debug.css, and framework differences."
license: MIT
---

# inert-ui

inert-ui is an HTML-first interactive UI library for server-rendered apps. Components are native HTML elements with classes; the browser owns open, closed, checked, and submitted state. There is no component state to hydrate, zero dependencies, 64 components, 40 CSS variables, and no client JavaScript by default.

Use it for mostly server-rendered apps built on forms and web standards. It is a poor fit for heavy client-side apps whose UX depends on `document`, `window`, or `localStorage`.

```sh
npm install inert-ui
```

Framework imports also load the styles for the components imported, with no stylesheet or config step:

```tsx
import { Button, Dialog } from "inert-ui/react";
import { Button, Dialog } from "inert-ui/solid";
import { Button, Dialog } from "inert-ui/astro";
import { Button, Dialog } from "inert-ui/svelte";
```

## The rules

1. **Native HTML names stay native.** `name`, `required`, `disabled`, `commandfor`, `onChange`, `value`, `checked`, `open`, and other HTML attributes pass through unchanged.
2. **`in` is the library prefix.** Classes are `in-button`, variables `--in-*`, props `inVariant`, `inTrigger`, `inOpen`, and callbacks `onInValueChange`, `onInCheckedChange`, `onInOpenChange`. In plain HTML, variants and sizes are `data-variant` and `data-size`.
3. **Components hold no state.** The browser opens dialogs and popovers, ticks boxes, moves tabs, and submits forms. Nothing needs `"use client"` unless it passes a callback or `inOpen` in React/Next.js.
4. **A component wires what it holds.** Give a Dialog its trigger and a Field its control; the component writes ids and ARIA. In plain HTML, write `id`, `for`, `commandfor`, `aria-labelledby`, and `closedby` yourself.
5. **Style with variables.** Set the 40 CSS variables; everything else derives from them. Do not restyle components one by one, and never use `!important`: your CSS already wins.

## Core patterns

```tsx
import { Button, Dialog } from "inert-ui/react";

<Dialog inTrigger={<Button inVariant="danger">Delete project</Button>}>
  <h2>Delete this project?</h2>
  <p>This can't be undone.</p>
  <form method="dialog">
    <Button type="submit">Cancel</Button>
  </form>
</Dialog>
```

- `Button` renders `<button type="button">`. A submit button needs `type="submit"`; inside a Dialog's `<form method="dialog">`, React, Solid, and Astro wire the closing button automatically when written directly in the Dialog.
- `Dialog`, `Drawer`, `ConfirmDialog`, `Popover`, and `Menu` take `inTrigger` (an element in React/Solid), `inOpen`, and `onInOpenChange`. `ConfirmDialog` requires `inTitle` and `inConfirmLabel`; pass `action` to submit a form/server action or `onInConfirm` for browser handling.
- `Field` wraps one control and takes `inLabel`, `inHint`, `inError`, and `inInvalid`; it writes the ids and ARIA that connect them. Use `Fieldset` with a `<legend>` for groups, `Choice` around a `Checkbox`, `Radio`, or `Switch` with text, and `inLabel` for simple controls.
- `Select` uses `Option` children (or `inOptions`). `inMultiple` produces a multi-select and requires `inLabel`.
- `Table` accepts `inHead` and `inBody`, or plain `<tr>`/`<th>`/`<td>` children. Variants include `inVariant="zebra"`, `inSize="sm"`, and `inMobile="cards"`.
- `Tabs` holds `Tab` items and `TabPanel`s; browsers keep the checked tab, and forms submit it.
- Other families: layout (`Stack`, `Grid`, `Container`, `AspectRatio`), navigation (`Navbar`, `Sidebar`, `Breadcrumb`, `Pagination`, `BottomNav`, `SkipLink`), feedback (`Alert`, `Toast`/`Toaster`, `Progress`, `Spinner`, `Skeleton`, `Empty`, `Meter`), content (`Card`, `Accordion`/`Details`, `Calendar`, `Carousel`, `Timeline`, `Tree`, `Tooltip`, `HoverCard`, `Icon`, `Prose`), and forms (`Input`, `Textarea`, `NumberField`, `FileInput`, `OTPField`, `Checkbox`, `Radio`, `Switch`, `Toggle`, `Slider`, `Segmented`, `Rating`, `DatePicker`).

Before inventing a prop or markup, check the component page or `CHEATSHEET.md`. Every component page has copy-paste plain HTML and a list of its own props.

## State and callbacks

| State | Ask | Hear | Components |
| --- | --- | --- | --- |
| Open | `inOpen` | `onInOpenChange(open)` | `Dialog`, `Drawer`, `ConfirmDialog`, `Popover`, `Menu`; `Details`/`Toast` use native `open` plus the callback |
| Checked | native `checked`, `defaultChecked` | `onInCheckedChange(checked)` | `Checkbox`, `Switch`, `Toggle` |
| Value | native `value`, `defaultValue` | `onInValueChange(value)` | `Input`, `Textarea`, `Select`, `Slider`, `DatePicker`, `Calendar`, `Tabs`, `Segmented` |

- Callbacks receive the value (`string` or `boolean`), not the event. Native events still exist.
- No callback means no handler ships. A form submits the value instead.
- `inOpen` is a request; the browser still owns the real state. A user can close it, and `onInOpenChange` reports that.
- Native `value`, `checked`, and `open` keep their names and meanings. `inOpen` exists for modal dialogs and popovers, which have no native open attribute.

```tsx
<Select name="plan" onInValueChange={setPlan} />
<Popover inOpen={open} onInOpenChange={setOpen}>...</Popover>
```

## Framework notes

- **React 19 / Next.js:** all `inert-ui/react` components are Server Components. Add `"use client"` only to a file that passes a callback or `inOpen`. Use React attribute names (`className`, `htmlFor`, `tabIndex`, `defaultValue`) and server actions on forms, `MenuItem`, and `ConfirmDialog`. A Dialog inspects only elements written directly between its tags; nested custom buttons need `type="submit"` and a named dialog.
- **Solid 2:** same names and props, using `class`, `for`, `tabindex`; callbacks receive the value, so signal setters pass directly. A Dialog sees content created by nested components. Content streamed in later from the server is not auto-wired; set ids/submit types explicitly. In a Dialog's closing form, `type="button"` buttons also close it in Solid; keep non-closing buttons outside.
- **Astro 7:** components run on the server only, so there are no callbacks. A trigger is a child with `slot="trigger"`. `inOpen` is read once at page load. Use `class` and `for`.
- **Svelte 5.20+ / SvelteKit:** a trigger is `{#snippet inTrigger()}...{/snippet}`. Callbacks receive the value; native events are lowercase (`onchange`, `oninput`). Svelte cannot inspect component content: set `type="submit"` on a closing Button and name the Dialog with `inTitle` or `aria-labelledby`. A Field writes its control's id and replaces one you wrote. In multi-select, use the `Option` component.
- **Plain HTML:** load `https://unpkg.com/inert-ui` or `@import "inert-ui";`. Use `class="in-button"`, `data-variant`, `data-size`; state comes from pseudo-classes such as `:checked` and `:popover-open`. Write connections yourself: `<button class="in-button" type="button" commandfor="confirm" command="show-modal">` opens `<dialog class="in-dialog" id="confirm" ...>`. A `<form method="dialog">` button closes it; `closedby="any"` also allows clicking outside.
- **Web components:** there are no custom elements; write plain HTML inside a shadow root. Use `import { adopt } from "inert-ui/shadow"; adopt(this.shadowRoot);`. If the page does not load inert-ui, use `adopt(root, { tokens: true })`. In Lit use `static styles = [tokens, sheet]`, or `[sheet]` when the page already loads inert-ui. Keep triggers and targets in the same shadow root; ids are root-local. Dialogs in shadow roots do not block page scroll, and phone-width sheet behavior needs the page stylesheet. On the server, `sheet`/`tokens` are undefined; use `css`/`tokensCss` for declarative shadow DOM.
- **htmx:** markup is stateless plain HTML, so `hx-*` attributes work directly and swapped-in markup works as-is. The recipes target htmx 4. Avoid swapping an open modal in place: give each ConfirmDialog a unique id so the answer replaces it. Do not swap over a field the user is typing in unless you intentionally reset it.
- **Server-driven UI:** send JSON data, not markup or code; allowlist block types and action names, print all strings as text, and bound payloads/counts/depth. The server composes components and renders HTML; htmx carries updates.

## Styling

Set the variables on `:root`, or on any element to theme its subtree:

```css
:root {
  --in-accent: #0b5fff;
  --in-radius: 0;
  --in-control: 2rem;
}
```

The 40 core variables: colour (`--in-bg`, `--in-surface`, `--in-fg`, `--in-fg-muted`, `--in-border`, `--in-fill`, `--in-accent`, `--in-accent-fg`, `--in-danger`, `--in-success`, `--in-warning`, `--in-ring`, `--in-backdrop`); type (`--in-font`, `--in-font-mono`, `--in-text-sm`, `--in-text`, `--in-text-lg`, `--in-leading`, `--in-weight-strong`); size (`--in-space`, `--in-control`, `--in-density`, `--in-icon`, `--in-measure`, `--in-hit`); shape (`--in-radius`, `--in-radius-lg`, `--in-border-width`, `--in-ring-width`, `--in-ring-offset`); depth (`--in-shadow-sm`, `--in-shadow`, `--in-shadow-lg`); motion (`--in-duration`, `--in-ease`, `--in-ease-spring`, `--in-distance`); state (`--in-disabled-opacity`, `--in-hover-mix`). Optional variables include `--in-overlay`, `--in-heading-font`, `--in-gap`, `--in-motion`, `--in-mobile`, and component-specific variables.

- Prefer a variable over custom CSS when one fits; themes are one `:root` block of variables. Built-in example: `@import "inert-ui/themes/ledger.css";` after the library.
- Dark mode uses `light-dark()` values. Set `color-scheme: light dark` on `:root` to follow the system, or `light`/`dark` to force it. When overriding a colour variable, supply both light and dark values.
- The library's rules live in a cascade layer with zero specificity, so your own CSS wins without `!important`. With Tailwind or other layered CSS, declare inert-ui's layer before utilities, e.g. `@layer inert, theme, base, components, utilities;`.
- To map a `DESIGN.md` or brand tokens, use the official `inert-ui-theme` skill or write one `:root` block.
- While developing, load `inert-ui/debug.css` (`@import "inert-ui/debug.css";` or `https://unpkg.com/inert-ui/dist/css/debug.css`). It outlines markup mistakes with codes `IN001`-`IN011`; a correct page shows nothing.

## Optional commands

HTML `commandfor`/`command` opens dialogs and popovers natively. For things HTML cannot do yet, `inert-ui/commands` answers `--` commands:

```ts
import { listen } from "inert-ui/commands";
listen();
```

On a no-build page: `<script type="module" src="https://unpkg.com/inert-ui/dist/commands/auto.js"></script>`. One listener covers the page, including htmx-swapped or late-mounted elements.

Built-in commands: `--in-copy`, `--in-reveal` (password), `--in-step-up`, `--in-step-down` (number/date/range), `--in-clear` (input/textarea), and `--in-show` (show a dialog non-modally, useful for Toasts). Add custom commands with `commands["--archive"] = (target, source) => { ... };` or listen for the native `command` event. Commands fire `input` and `change` like user edits. Without the script, these optional buttons do nothing; keep essential flows reachable another way.

## Reference

- Docs: https://inertui.dev/docs/
- Cheatsheet: https://inertui.dev/docs/cheatsheet/
- Plain HTML: https://inertui.dev/docs/html/
- Styling: https://inertui.dev/docs/styling/
- State and callbacks: https://inertui.dev/docs/state/
- Commands: https://inertui.dev/docs/commands/
- Full text for agents: start at https://inertui.dev/llms.txt, then search https://inertui.dev/llms-full.txt or the relevant docs page on demand. `llms-full.txt` is ~1 MB; never load it whole. `node_modules/inert-ui/CHEATSHEET.md` is the smaller local lookup for component props and plain HTML.
- Source: https://github.com/inert-ui/inert-ui
