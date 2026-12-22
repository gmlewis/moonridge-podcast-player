---
name: hypeapps
description: Write HAM (Hypermedia Application Markup) for HypeApps — native mobile apps driven by server-side markup. Use when the user asks to build a HypeApps screen or app, write or review HAM, or share a HAM snippet to the HypeApps playground.
---

# Writing HAM for HypeApps

HypeApps renders HTML-like markup (HAM) as a **real native mobile app** — real native
Material widgets, not a WebView. Your job when this skill is
active: write valid HAM using only the closed vocabulary below, and optionally
publish it as a shareable snippet.

## The three hard rules

1. **Closed vocabulary — never invent tags or attributes.** Every tag and
   attribute must exist in the reference. If unsure, fetch the full reference:
   `https://hypeapps.dev/llms.txt` (tags, styles, controls, reactivity, config).
2. **No scripting.** There is no JavaScript, no `<script>`, no eval. Logic is
   the bounded expression language only: `$var = $var + 1`, `!$flag`, chaining
   with `;`. No loops, no functions, no I/O.
3. **The server drives the app.** Interactivity beyond local state is
   htmx-style: `action` fetches HAM from a URL, `target`/`swap` place it.

## A complete minimal app

```html
<app>
  <config primary_color="indigo" dark-mode="dark"/>
  <screen>
    <app-bar title="My App"/>
    <main>
      <box style="bg-indigo-500 p-20 rounded-xl">
        <h2 style="text-white font-bold">Hello, phone!</h2>
      </box>
    </main>
    <bottom-navigation-bar>
      <bottom-nav-item label="Home" action="/home.ham"/>
      <bottom-nav-item label="Settings" action="/settings.ham"/>
    </bottom-navigation-bar>
  </screen>
</app>
```

A file can also be a **partial** — just the fragment (e.g. a single `<box>`)
that an `action` swaps into a target. Partials need no `<app>`/`<screen>`.

## Canonical patterns (copy these shapes)

**Local reactive state — a counter (no server involved):**
```html
<box var-count="0" style="align-center p-16">
  <text @text="$count" style="font-6xl"/>
  <button @click="$count = $count + 1">Tap me</button>
</box>
```
State declares with `var-name="initial"`, reads as `$name`, binds with
`@text`, mutates in `@click`. Conditional visibility: `@show="$flag"`.

**Server interaction — htmx-style fetch and swap:**
```html
<button action="/api/quote" target="#result" swap="inner">Load</button>
<box id="result"></box>
```

**A flip card (front child, back child, tap flips):**
```html
<flip-card>
  <box style="bg-indigo-500 p-20 rounded-xl">
    <h2 style="text-white font-bold">Front</h2>
  </box>
  <box style="bg-slate-800 p-20 rounded-xl">
    <h3 style="text-white font-bold">Back</h3>
  </box>
</flip-card>
```
Options: `flip-direction="left|right|up|down"`, `flip-speed="600"`,
`flip-on="tap|swipe"`. With an `id`: `action="#id.flip"`.

**A settings list:**
```html
<list-tile type="switch" label="Notifications"/>
<list-tile type="switch" label="Dark mode" checked="true"/>
```

## Style tokens

`style="..."` takes utility tokens, Tailwind-flavored but HAM's own scale
(numbers are density-independent pixels): `p-16`, `px-24`, `mt-10`,
`bg-indigo-500`, `text-white`, `font-bold`, `font-6xl`, `rounded-xl`,
`align-center`, `shadow`, `gradient-tl-indigo-pink-br` (gradients are
`gradient-{start}-{colors}-{end}` with `l/r/t/b/tl/tr/bl/br` positions),
`tracking-widest`, `clip-circle`. The full token list is in
`https://hypeapps.dev/llms.txt` — check it rather than guessing.

## Common mistakes to avoid

- Inventing tags (`<div class=...>` — HAM uses `style=`, not `class=`).
- Web-isms: no `<script>`, no `<style>` blocks, no CSS files, no `href`
  page links (navigation is `action` / `<navigate>`).
- Unbounded expressions: no ternaries, loops, or function calls in `@click`.
- Forgetting that `<config>` values become globals: any custom attribute on
  `<config>` (e.g. `max_items="5"`) is readable as `$max_items`.

## Sharing a snippet (public API, no auth)

Publish HAM and hand the user a link:

```bash
curl -s -X POST https://hypeapps.dev/p --data-urlencode "ham=<box style=\"p-16\"><h1>Hi</h1></box>"
```

Response (201):
```json
{ "slug": "ab3de", "url": "https://hypeapps.dev/p/ab3de", "edit_token": "..." }
```

- Open in the playground editor: `https://hypeapps.dev/playground#p/{slug}`
- The slug doubles as the five-letter code a person types into the Hype Apps
  phone app ("Got a code? Run it here." on the home screen) to run the snippet.
- Raw HAM back: `GET https://hypeapps.dev/p/{slug}` (or `/p/{slug}.json`)
- Keep the `edit_token` if the user may want to edit later; never print it
  into shared content.

## Honesty notes

HypeApps is pre-launch: there is no SDK download yet. The playground at
https://hypeapps.dev/playground is a code editor (it does not render a live
preview); snippets run for real in the Hype Apps phone app via their
five-letter code. Don't promise install steps that don't exist — point
people to https://hypeapps.dev.
