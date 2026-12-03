# fast-markup (`fm`)

Tiny library for building web UI fast. You describe HTML as plain JS objects.
No JSX, no template engine, no virtual DOM. `fm` turns your object into a real DOM node.

- ~2.4 kB minified
- Zero runtime dependencies
- Works as a plain `<script>` and exposes one global: `fm`
- Written in TypeScript, built with Rollup

```js
fm.insert(fm({ "div.card": ["Hello ", { "b": "world" }] }));
```

## Table of contents

- [Install](#install)
  - [CDN (jsDelivr)](#cdn-jsdelivr)
  - [Dynamic import and where this library fits](#dynamic-import-and-where-this-library-fits)
- [Descriptor syntax](#descriptor-syntax)
- [API](#api)
  - [`fm(unit)` / `fm(selector)`](#fm)
  - [`fm.insert(element, container?, mode?)`](#fminsert)
  - [`fm.remove(element)`](#fmremove)
  - [`fm.on("selector@event", handler)`](#fmon)
  - [`fm.substitute(into, sources)`](#fmsubstitute)
  - [`fm.style(stylesheet)`](#fmstyle)
- [Full example](#full-example)
- [Gotchas](#gotchas)
- [Project structure](#project-structure)
- [Build](#build)
- [License](#license)

## Install

The library is distributed as an **IIFE (global) bundle**. That means you do not
need a bundler: include the script and `fm` becomes available on `window`.

```html
<script src="./dist/fm.global.min.js"></script>
<script>
  console.log(typeof fm); // "function"
</script>
```

Load the script **before** the code that uses `fm`. The bundle initializes itself
on load (`globalThis.fm()` is called at the end of `main.ts`), so `fm` is ready
immediately after the script tag.

### CDN (jsDelivr)

The bundle is served straight from this repository — no build step needed.
There are three ways to point at it:

```html
<!-- 1. default: the latest release -->
<script src="https://cdn.jsdelivr.net/gh/adlerzz/fast-markup/dist/fm.global.min.js"></script>

<!-- 2. explicit latest -->
<script src="https://cdn.jsdelivr.net/gh/adlerzz/fast-markup@latest/dist/fm.global.min.js"></script>

<!-- 3. a specific version -->
<script src="https://cdn.jsdelivr.net/gh/adlerzz/fast-markup@v0.0.3/dist/fm.global.min.js"></script>
```

Which one to use:

- **A specific version** — for anything you ship. The file never changes,
  so the browser caches it for good and your code cannot break overnight
  because of a new release.
- **Default or `@latest`** — for quick demos, codepens and experiments.
  These follow the newest tag, so they pick up fixes automatically, but the
  content can change under you.
- **A branch** — `@main` works too and is handy for trying unreleased
  changes. Never use it in production.

Unversioned and `@latest` URLs are refreshed within about 12 hours after a push.
Versioned URLs are cached indefinitely.

### Dynamic import and where this library fits

The bundle has no exports. Loading it is a **side effect**: it defines
`window.fm`. So `await import()` works, but the namespace stays empty:

```js
await import("https://cdn.jsdelivr.net/gh/adlerzz/fast-markup/dist/fm.global.min.js");

const el = window.fm({ "h1": "Hello" });
```

Use `window.fm` explicitly. A bare `fm(...)` often resolves too, through the
global object, but `window.fm` survives bundlers, minifiers and shadowing.

```js
const mod = await import(".../fm.global.min.js");
mod.fm;      // undefined - nothing is exported
window.fm;   // the function you want
```

#### What works well

`fm` shines where you need markup **right now, in a page that is already
running**, without a build step.

| Scenario | Fit | Why |
|---|---|---|
| Browser console | good | paste one line, build UI on the live page |
| Bookmarklet | excellent | a single `await import()` in a `javascript:` URL |
| Userscript (Tampermonkey and similar) | good | no bundler, no imports, one global |
| `<script>` on your own page | good | simplest and cache-friendly |
| Lazy loading in a bundled app | ok | `await import()` adds `window.fm` as a side effect |

#### What does not work

| Scenario | Fit | Why |
|---|---|---|
| Node.js / server-side | no | the code uses `document`; there is no DOM |
| `import { fm } from ...` | no | the bundle has no exports, only the global |
| ESM-only build pipeline | no | there is no `module` entry, and jsDelivr `+esm` returns 404 |

#### Bookmarklet

A bookmarklet is a `javascript:` URL, so loading the library is one dynamic
import - there is no reason to inline the bundle:

```js
javascript:(async () => {
  await import('https://cdn.jsdelivr.net/gh/adlerzz/fast-markup/dist/fm.global.min.js');
  fm.insert(fm({ 'div.hi': 'hi' }));
})()
```

Keep it on a single line when you paste it into the URL field:

```js
javascript:(async()=>{await import('https://cdn.jsdelivr.net/gh/adlerzz/fast-markup/dist/fm.global.min.js');fm.insert(fm({'div.hi':'hi'}))})()
```

Dynamic import obeys the page's `Content-Security-Policy`. If `script-src` does
not allow `cdn.jsdelivr.net`, the import is blocked - and so is any inline
workaround. On such pages a bookmarklet is simply not the right tool.

#### Console

DevTools evaluates `await` at the top level, so a single line is enough:

```js
await import('https://cdn.jsdelivr.net/gh/adlerzz/fast-markup/dist/fm.global.min.js');
fm.insert(fm({ 'div.hi': 'hi' }));
```

## Descriptor syntax

Every element is described by an object with **exactly one key**. The key is a
descriptor that looks like a CSS selector:

```
tag.class1.class2[prop=value][prop2=value2]#id
```

| Part | Meaning | Default |
|---|---|---|
| `tag` | HTML tag name | `div` |
| `.class` | one or more classes (`a.b.c`) | — |
| `[prop=value]` | DOM property. Value is parsed with `JSON.parse` | — |
| `#id` | element id | — |

The **value** of that key is either:

- a **string** → becomes the element's text, or
- an **array** → becomes the children. Items can be strings (text nodes) or nested
  descriptor objects.

```js
{
  "div.card.is-active#main": [
    "Plain text child",
    { "h2.title": "Heading" },
    { "ul.list": [ { "li": "one" }, { "li": "two" } ] }
  ]
}
```

> ⚠️ Property values go through `JSON.parse`. That is why the examples use
> `[type="text"]` and not `[type=text]`, and why non-string values work:
> `[value=5]`, `[hidden=true]`, `[tabindex=0]`.

## API

### `fm`

```js
fm(unit)        // create a DOM element from a descriptor object
fm(selector)    // return the first matching element (like querySelector)
fm("*selector") // return an ARRAY of all matching elements
```

```js
// create
const heading = fm({ "h1.hero": "Welcome" });

// find one
const app = fm("#app");

// find many — note the leading "*", returns a real Array
fm("*li.item").forEach(li => li.classList.add("loaded"));
```

`fm("*sel")` returns a plain array (not a NodeList), so `.map`, `.filter`, `.forEach`
all work.

### `fm.insert`

```js
fm.insert(element, container = document.body, mode = "lastChild");
```

Appends or prepends `element` inside `container`.

| `mode` | Result |
|---|---|
| `"lastChild"` (default) | appended as the last child |
| `"firstChild"` | inserted as the first child |

```js
fm.insert(fm({ "p": "last" }));                     // into <body>, at the end
fm.insert(fm({ "p": "first" }), app);               // into #app, at the end
fm.insert(fm({ "p": "top" }), app, "firstChild");   // into #app, at the start
```

### `fm.remove`

```js
fm.remove(element); // calls element.remove()
```

### `fm.on`

```js
const off = fm.on("selector@event", handler);
```

- `selector` — any CSS selector for `document.querySelector`
- `event` — event name (`click`, `input`, `submit`, ...)
- options — append them after a dot: `"selector@event.once"`, `"...capture.passive"`.
  Each flag becomes `true`.
- returns an **unsubscribe function**

```js
const off = fm.on("button.save@click", () => console.log("saved"));
off(); // remove the listener

fm.on("form.checkout@submit.once", onSubmit); // fires only once
```

`fm.on` throws if the selector matches nothing. Make sure the element exists in
the DOM before calling it.

### `fm.substitute`

```js
fm.substitute(into, { slotId: elementOrArray });
```

Finds every `<template id="slotId">` **inside `into`** and puts the given element
(or array of elements) right before the template, then removes the template.
Useful for slots and lists built later.

```js
const view = fm({
  "div.list": [
    { "template#items": "" }
  ]
});

fm.substitute(view, {
  items: [fm({ "li": "A" }), fm({ "li": "B" })]
});
// <li>A</li><li>B</li> are now inside div.list
```

Throws `Error: no template with id "..."` if a slot is missing.

### `fm.style`

```js
const cleanup = fm.style(stylesheet);
```

Takes a nested object, turns it into CSS text, appends a `<style>` element to
`<head>` and returns a function that removes it.

```js
fm.style({
  ".card": { padding: "12px", borderRadius: "8px" },
  ".card:hover": { background: "#eee" },                // write full selectors
  "@media (max-width: 600px)": { ".card": { padding: "6px" } }
});
```

- Keys are printed as-is, so a media query in a key works.
- Nested objects recurse into that block (that is how `@media` blocks work).

> ⚠️ There is **no `&` support**. `".card": { "&:hover": {...} }` will render the
> literal key `&:hover` and break. Write the full selector as a top-level key
> instead (as in the example above).

Remove the injected styles later:

```js
const cleanup = fm.style({ "body": { margin: "0" } });
cleanup(); // <style> element is removed
```

## Full example

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>fast-markup demo</title>
  <script src="./dist/fm.global.min.js"></script>
</head>
<body>
  <div id="app"></div>

  <script>
    fm.style({
      "body":     { "font-family": "system-ui, sans-serif", "padding": "24px" },
      ".counter": { "display": "flex", "gap": "12px", "align-items": "center" },
      "button":   { "cursor": "pointer" }
    });

    const counter = fm({
      "form.counter": [
        { "output#value": "0" },
        { "button#inc[type=\"button\"]": "+1" }
      ]
    });

    fm.insert(counter, fm("#app"));

    let n = 0;
    fm.on("#inc@click", () => {
      n += 1;
      fm("#value").textContent = String(n);
    });
  </script>
</body>
</html>
```

## Gotchas

These are the current behaviors of the code — read them before you build something big.

1. **Properties are JSON.** `[prop=value]` is parsed with `JSON.parse`.
   `[type=text]` **throws**; use `[type="text"]`. Numbers and booleans are fine:
   `[max=10]`, `[disabled=true]`.
2. **One key per object.** The descriptor object must contain exactly one key.
   Extra keys are ignored (only `Object.entries(unit)[0]` is used).
3. **`template` slots are scoped.** `fm.substitute` only searches inside the
   `into` element. Put templates inside the root you pass.
4. **`fm.on` needs an existing element.** It uses `document.querySelector`
   directly and throws when nothing matches.
5. **`fm.on` binds one element.** It binds to a single element, not a set.
6. **No `&` in `fm.style`.** Use full selectors as top-level keys.
7. **No reactivity.** `fm` creates DOM once. To update, change elements
   yourself (`el.textContent = ...`, `el.classList.toggle(...)`).
8. **Browser only.** `fm` is a global IIFE bundle; it uses `document`
   and `globalThis`.

## Project structure

```
fast-markup/
├── src/
│   ├── main.ts                    # entry: attaches the global `fm` and its methods
│   ├── utils.ts                   # helpers: descriptor parsing, unit -> node
│   ├── types/
│   │   └── models.ts              # Unit, Descriptor, Pointer, Node, Styles typing
│   ├── functions/
│   │   ├── fm.function.ts         # fm(unit|selector), render, insert, remove, substitute
│   │   ├── on.function.ts         # fm.on
│   │   └── style.function.ts      # fm.style
│   └── tsconfig.json
├── dist/
│   ├── fm.global.js               # readable IIFE build
│   └── fm.global.min.js           # minified IIFE build
├── rollup.config.js
├── package.json
└── tsconfig.json
```

## Build

```bash
npm install     # install dev tools (rollup, typescript, plugins)
npm run build   # build dist/fm.global.js and dist/fm.global.min.js
```

`rollup -c` produces two bundles from `src/main.ts`, both in IIFE format with the
name `fm`.

## License

MIT © Alex Stasiewicz — see [LICENSE](./LICENSE).
