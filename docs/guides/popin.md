---
title: Popins and Dialogs
sidebar_label: Popins and Dialogs
sidebar_position: 3.9
description: Open server-rendered content in a native dialog with one attribute — AJAX loading, hover and idle preloading, partial swaps that preserve dialog chrome, modal and non-modal modes, loading states, and the gina.popin API.
level: intermediate
prereqs:
  - '[Views](/guides/views)'
  - '[Forms and Validation](/guides/forms-and-validation)'
keywords:
  - node.js modal dialog
  - server rendered modal
  - ajax dialog node.js
  - html dialog element
  - popin
---

# Popins and dialogs

A **popin** is server-rendered content shown in a native `<dialog>` element. You
mark a trigger with one attribute, and Gina fetches the content, injects it,
opens the dialog, and manages focus, loading state and teardown.

The content is a normal route rendering normal templates — the server stays the
source of truth, the markup is what a designer edits, and nothing is duplicated
client-side.

:::caution The attribute you may have seen is the old one
`data-gina-popin-name` and `data-gina-popin-url` are **deprecated**. They still
work, on an older open path, and they behave differently in ways that matter. Do
not wait for a warning: the console names one of them only when it sits on the same
element as a current attribute. The current attributes
are `data-gina-dialog` and `data-gina-dialog-src`. See
[Migrating from the legacy attributes](#migrating-from-the-legacy-attributes).
:::

---

## Quick start

**In-page dialog** — the content is already in the document:

```html
<a href="#terms" data-gina-dialog="terms">Read the terms</a>

<dialog id="terms">
  <button class="gina-popin-close">Close</button>
  <h2>Terms</h2>
  <p>…</p>
</dialog>
```

**AJAX dialog** — the content comes from a route:

```html
<a href="/terms" data-gina-dialog="terms" data-gina-dialog-src="/terms">
  Read the terms
</a>
```

The `href` is a real URL, so the link keeps working without JavaScript, in a new
tab, and for crawlers — Gina intercepts the plain left-click only. With
<kbd>Cmd</kbd>/<kbd>Ctrl</kbd>, <kbd>Shift</kbd> or <kbd>Alt</kbd> held, the click is the
browser's: it opens a tab or a window, or downloads the link. A trigger with nothing to
open there, a `<button>` or an `<a href="#">`, opens its dialog whatever key is held. Close
controls are any element carrying the `gina-popin-close` class.

*Fixed in 0.7.17:* such a click opened the dialog, or loaded a link of the popin's content
into it, and the browser opened nothing. The fix reaches a page when its bundle is rebuilt.

**No bundle code is required.** The declarative `data-gina-dialog` API boots
itself once the framework has loaded.

## How an open works

```mermaid
sequenceDiagram
    participant U as User
    participant P as gina/popin
    participant C as Preload cache
    participant S as Server
    U->>P: hover or focus the trigger
    P->>S: warm GET (default, same-origin)
    S-->>C: cache a 2xx non-JSON body
    U->>P: click the trigger
    P->>C: warm entry for this URL?
    alt cached
        C-->>P: body — no request, opens immediately
    else still in flight
        C-->>P: adopt the running fetch (no second GET)
    else cold
        P->>S: GET the source URL
        S-->>P: rendered HTML
    end
    P->>P: inject content, re-create external scripts
    P->>U: open the dialog, move focus
```

## Attribute reference

Two families, and the distinction matters: some attributes **you author**, and
some **Gina writes** for you to style or inspect. Never author the second group.

### Attributes you author

| Attribute | Value | Effect |
|---|---|---|
| `data-gina-dialog` | the dialog's `id` | Opens that dialog |
| `data-gina-dialog-src` | a URL | Loads the content from that route over AJAX. Valid on its own, without `data-gina-dialog` |
| `data-gina-dialog-target` | a CSS selector | **Partial swap** — replaces only that region's contents, so chrome (close button, header, footer) and its bindings survive |
| `data-gina-dialog-modal` | `"false"` ⇒ non-modal; **any** other value ⇒ modal | Overrides the modal mode for this trigger |
| `data-gina-dialog-preload` | `"false"` or `"eager"` | Controls prefetching — see [Preloading](#preloading) |

On an `<a>`, the `href` doubles as the source URL, so `data-gina-dialog-src` can
be omitted (an empty `href`, `#`, or one starting with `#` is ignored).

:::warning These two parse `"false"` differently
`data-gina-dialog-modal` compares **case-sensitively** — `"False"` is not
`"false"`, so it gives you a *modal* dialog. `data-gina-dialog-preload` matches
case-**insensitively**, deliberately, so a templated `"False"` cannot silently
fail open. Same-looking value, opposite parsing.
:::

### Attributes Gina writes

| Attribute | Where | Meaning |
|---|---|---|
| `data-gina-loading` | trigger | A request from this control is in flight |
| `data-gina-popin-loading` | container, then the dialog | This popin is filling |
| `data-gina-popin-is-link` | links inside popin content | Engine bookkeeping for link handling |
| `data-gina-popin-inert` | sibling dialogs | Marks the `inert` Gina added, so teardown removes only its own |
| `data-gina-popin-scroll-lock` | `<body>` | Non-modal scroll lock |

Gina also manages `aria-haspopup`, `aria-controls`, `aria-labelledby`,
`aria-disabled`, `inert` and `tabindex` on the elements it owns.

## Modal and non-modal

A modal dialog (`showModal()`) gets Escape-to-close, an inert background, a focus
trap and a scroll block from the browser. A non-modal dialog (`show()`) gets none
of those, so Gina supplies equivalents itself.

**Declarative `data-gina-dialog` triggers default to non-modal.** The mode is
resolved by this precedence, highest first:

1. A **legacy trigger** (`data-gina-popin-name`) — always modal, not overridable.
2. `data-gina-dialog-modal` on the trigger.
3. The per-popin constructor option, `new Popin({ modal: true })`.
4. `gina.config.popin.modal`.
5. The framework default — **non-modal**.

:::caution `gina.config.popin.modal` is not a global switch
That chain runs only for declarative triggers. Anything that opens a popin
another way — a legacy trigger, or a direct `gina.popin.open(name)` call —
**falls back to modal** regardless of your config. Setting it to `false` will not
make a programmatic open non-modal.
:::

Because non-modal is the default for the current API, opening a popin does **not**
close the one it supersedes: both stay in the page. Gina inerts sibling dialogs
that are still open so only the topmost is reachable, leaves already-closed ones
alone (the browser hides those anyway), and on teardown restores exactly what it
marked — an `inert` your own code set is never claimed or cleared.

## Preloading

**Hover and focus preloading is on by default** for every trigger with a source
URL. A click that arrives while a warm request is still running **adopts** it
instead of issuing a second identical `GET`.

| Value | Behaviour |
|---|---|
| *(absent)* | Warm on hover or focus — the default |
| `"eager"` | Also warm at browser idle after `window` load, one trigger at a time. Skipped when the browser signals Save-Data |
| `"false"` | Never warm, and never serve from a cache entry — a **hard always-refetch guarantee** |

Warm requests are same-origin only, sent without credentials, and only a `2xx`
answer the popin would write is cached (see
[What happens to the content](#what-happens-to-the-content)): a JSON redirect
envelope is left for the click to handle, and an answer that is a file stops the
warm at its headers, so the click loads the URL and saves the file. An answer
that a redirect brought from another site is not cached either: the click loads
the URL itself, and the popin refuses that answer (see
[Links inside popins](#links-inside-popins)). A cache
entry never outlives the open it warmed, so reopening fetches current content
rather than replaying the previous body.

*Fixed in 0.7.15:* a source on another origin written protocol-relative
(`//host/path`) was warmed, and an answer sent with `Access-Control-Allow-Origin`
was written into the popin at the click. A source on the page's own origin that
answered with a redirect to another site allowing the page with CORS headers had
that site's answer cached, and the click wrote it into the popin.

:::warning Preload turns a hover into a GET
The warm is a real request, fired before any click. If a URL has server-side
effects, mark its trigger `data-gina-dialog-preload="false"`. This matters most
for triggers built at render time from stored data — those are invisible to a
template grep, so an audit that only reads templates will miss them.
:::

## Partial swaps

`data-gina-dialog-target` takes a CSS selector. Gina parses the response, finds
the matching region in it, and replaces **the contents of** the matching element
in the open dialog — the element itself survives, which is what preserves chrome
and its event bindings.

The selector is applied on **both** sides — it finds the region in the response
*and* the slot in the open dialog — so there are two ways it can miss, and each
has its own fallback:

- **Nothing matches in the open dialog** — including a selector the browser
  refuses as malformed — and the whole dialog is replaced, as if no target had
  been given.
- **Nothing matches in the response** and the whole response body goes into the
  slot.

Both fallbacks are deliberate: a popin open is a read the user can retry, so
working-but-wrong beats refusing. Neither is visible from the outside, so each
one now **logs a console warning in dev mode**, naming the popin, the selector
and which fallback ran. Production stays silent.

**It applies to the current API only.** A *pure* legacy trigger — one carrying
`data-gina-popin-name` / `data-gina-popin-url` and **neither**
`data-gina-dialog` nor `data-gina-dialog-src` — keeps its own open path and does
a full replace. A mixed trigger, one given `data-gina-dialog-src` alongside the
legacy attributes, goes through the current path and **does** get the partial
swap.

:::note How this compares to the form attributes
`data-gina-dialog-target` is the dialog-scoped sibling of
[`data-gina-form-select`](/guides/forms-and-validation#swapping-the-answer-into-the-page),
not of `data-gina-form-target`: it is **one plain selector applied on both
sides**, and there is nothing here to resolve relative to an element, so the
`this` / `closest x` / `find x` / `next x` grammar a form target accepts does not
apply here. All four spellings happen to be valid CSS in their own right, so
writing one here matches nothing and takes the fallback above rather than
reporting a mistake.

The form attributes also behave the opposite way on a miss: they **refuse the
submit** when the target cannot be resolved, instead of falling back. The
difference is deliberate — a popin open is a read the user can retry, while a
submit has already changed something on the server, and there
working-but-wrong is the worse outcome.
:::

## What happens to the content

A popin writes only an answer meant for it: a `2xx` answer declared as HTML
(`text/html` or `application/xhtml+xml`) and not sent as an attachment. A JSON
answer (`application/json`) keeps its protocol, and an empty answer (`204`,
`205`, an empty body) is applied as before. Any other `2xx` answer (an
attachment of any type, a text, an SVG or XML document, an image, an archive, an
answer with no `Content-Type`) is saved as a file from the same request, named
from its `Content-Disposition` when the answer exposes it, else from the URL's
last path segment. The popin is then left as it was: a trigger does not open
its popin, a link keeps the content in place, and a loading shell closes. In dev
mode a console warning names the URL. Declare `text/html` on every fragment
meant for a popin.

A JSON answer that redirects (its `location`, or `popin.location` or `popin.url`
for a load into the popin) is followed only when that URL resolves to `http:` or
`https:`, a relative URL included. Any other (`javascript:`, `data:`, a URL that
cannot be parsed) is refused: the popin fires `error` with status `422`, a
dev-mode console warning names it, and nothing is followed. A load into the popin
is held to the page's site as well (see [The `gina.popin` API](#the-ginapopin-api)).
With `isXhrRedirect`, a `target` named `blank`, `self`, `parent` or `top` is read
as `_blank`, `_self`, `_parent` or `_top`, and any other `target` (one written with
its `_` included) is kept as written.

```mermaid
flowchart TD
  A["2xx answer to a popin load"] --> E{"204, 205 or an empty body?"}
  E -- yes --> P["applied as before"]
  E -- no --> B{"sent as an attachment?"}
  B -- yes --> F["saved as a file, the popin left as it was"]
  B -- no --> C{"application/json?"}
  C -- yes --> J["the JSON protocol"]
  C -- no --> D{"text/html or XHTML?"}
  D -- yes --> W["written into the popin"]
  D -- no --> F
```

*Changed in 0.7.15:* every `2xx` answer but JSON was written into the popin, a
file's bytes included, so markup inside a file (an event-handler attribute, a
`<script src>`) ran in the page.

*Fixed in 0.7.15:* a JSON answer whose `location` was a `javascript:` URL ran its
script in the page, a `data:` popin URL was written into the popin, and a
`target` written `_self` opened a window named `__self` instead of loading into
the popin.

Injected popin content follows the same contract as any HTML inserted through
`innerHTML`:

- **External scripts and stylesheets are re-created** in `<head>`, with a dedup
  guard against the resources the host page already had, so a fragment may safely
  re-declare the page's bundles. This is why
  [client components](/guides/client-components) work inside popins with no
  rebinding. The guard is a snapshot taken when the popin is registered, so a
  resource added to the page *after* that point will be re-injected.
- **Inline scripts never execute.** Anything a popin needs must be a `src`-bearing
  script or already present on the page.
- **Closing tears down.** Injected scripts and stylesheets are removed, AJAX
  content is wiped, focus returns to the trigger, and components'
  `disconnectedCallback` fires. An in-page dialog keeps its authored content.
  Reopening an AJAX popin refetches.

### Forms inside popins

Form binding is **not automatic** — it happens when the popin was constructed
with a validator instance:

```js
new Popin({ name: 'signup', validator: gina.validator });
```

With one, each form in the content is bound through
[validation](/guides/forms-and-validation) and gains a `close` method. Because a
form in a modal popin lives inside a `showModal()` dialog — where everything
outside is inert — its validation live region stays inside the form itself.

This holds whichever trigger opens the popin: a `data-gina-dialog` trigger binds
the forms with the popin's validator, as a `data-gina-popin-name` trigger does.

*Fixed in 0.7.15:* such a popin opened by a `data-gina-dialog` trigger left its
forms unbound: they did not validate, and their submit posted the whole page.

Closing the popin tears its forms down — through its close button, its own
`close()`, `gina.popin.close(name)`, or a
[client navigation](/guides/client-navigation#after-a-swap) that swaps the page
while it is open — and reopening it binds the new content's forms again,
[staged file inputs](/guides/file-uploads#the-client-upload-layer) included.
*Changed in 0.7.2:* `gina.popin.close(name)` used to skip that teardown — and so
did a client navigation, which closes the open popin through that call — so a
reopened form was not bound again: it lost its rules, its submit handling and
its declared events. Before 0.7.2 a staged file input in a reopened popin also
sent nothing, after any of these closes.

A contained form's `text/html` answer replaces **this popin's** content — the
popin is chosen by containment, not by whichever one happens to be open. A form
that declares its own
[`data-gina-form-target`](/guides/forms-and-validation#swapping-the-answer-into-the-page)
overrides that: the answer goes to the declared element, inside the popin or
outside it, and the popin's content is left alone. The same containment rule
places a contained form's
[staged uploads](/guides/file-uploads#the-client-upload-layer): the virtual
upload form and its staging request belong to the popin the real form is inside,
and a page form's upload stays with the page whatever popins are open.

An element of the answer carrying
[`data-gina-swap-oob`](/guides/forms-and-validation#out-of-band-swaps) updates the
page **behind** the dialog, wherever the rest of the answer goes. If the answer
held nothing else, the dialog keeps its own content rather than being blanked.

### Links inside popins

A link in the content (an `<a href>` with no `#` in its URL, no `target` and
no `download`) loads its page into the same popin instead of navigating the page,
when its URL is on the page's site: the page's own origin, or another origin with the
same root domain (`app.example.com` and `api.example.com` are one site). A link to
another site is left to the browser, which follows it as it would outside a popin;
give it a `target` to open it in another window. A click
with <kbd>Cmd</kbd>/<kbd>Ctrl</kbd>, <kbd>Shift</kbd> or <kbd>Alt</kbd> held is the browser's as well (since
0.7.17), as a middle click is: it opens the link's URL on its own, so a route that renders a fragment shows
there without your layout. An
`<a>` carrying `data-gina-dialog` or `data-gina-dialog-src` is a trigger rather than a link: its
click opens its dialog, as a `<button>` trigger does (one carrying only `data-gina-dialog-preload`
stays a link). A link with a `target`, a link with `download` and a link whose URL
has a scheme other than http(s) (`mailto:`, `tel:`, `javascript:`) are left to the
browser, as they would be outside a popin: it opens that window, honouring the
link's `rel` (`noopener`, `noreferrer`), its `referrerpolicy` and the `noopener`
that `target="_blank"` implies, saves the file, or hands the URL to its handler. An element
carrying `gina-popin-close` closes the popin. Any of them that carries `disabled` (any
value but `"false"`) does nothing when clicked, wherever the click lands on it; remove
the attribute, or set it to `"false"`, and it works again. An `<a>` with no `href` that
carries `disabled` is left as you wrote it.

An `<a>` that has no `href` when the content loads can be given one by your script
afterwards, for example once the URL of a file is known: its click then follows the
same rules, with one exception: a link given an `href` on another site after the
content loaded, or a disabled link to another site enabled later, is refused rather
than followed. The popin fires `error` with status `0` and loads nothing; write such
a link's `href` before the content loads, or give it a `target`. A URL that answers
with a file is saved rather than written into the popin (see
[What happens to the content](#what-happens-to-the-content)); still write
`download` (or a `target`) on such a link together with its `href`, so the browser
fetches the file itself.

```html
<a class="get-file">Download the archive</a>
```

```js
// in your script, once the URL is known
var a = document.querySelector('.get-file');
a.setAttribute('href', '/files/archive.zip');
a.setAttribute('download', '');
```

In a popin registered with the validator, a link inside a form carrying
`data-gina-form-inherits-data` loads with that data added to its URL as
`?inheritedData=`. A link given its `href` after the content loaded, a `download`
link and a link with a `target` do not carry it.

While such a load is in flight, the popin waits for the page the user asked for:
`gina.popin.close(name)` and a form's `close()` are ignored until it lands or fails.
Escape and the close button still close the popin, and the late answer is then
dropped. Once the load has settled, every close works.

*Fixed in 0.7.6:* after such a load, Escape closed the `<dialog>` while the popin
stayed open, its trigger could no longer show it, and `gina.popin.close(name)`, a
form's `close()` and a [client navigation](/guides/client-navigation#after-a-swap)
did nothing. A close during the load let the late answer fill the closed popin, or
reopen it.

*Fixed in 0.7.6:* a click on an element inside a link with a `target` (an icon, or a
`<span>` label) loaded the link's page into the popin instead of opening that window.

*Fixed in 0.7.17:* a link with an `id` of its own closed the popin and loaded nothing, and a
`gina-popin-close` element with an `id` closed it on the first open only. An `id` changes nothing
now: to close a popin, use the `gina-popin-close` class.

*Fixed in 0.7.7:* a link carrying `disabled` when the content loaded was followed by
the browser, in the page or in its `target` window, even once the attribute was
removed. On a link disabled later, a click on an icon or a `<span>` inside it loaded
the link into the popin, and a click on the link itself left `gina.popin.close(name)`
and a form's `close()` ignored. A click inside a disabled close element closed the
popin. A click on an `<a>` with no `href`, or with an empty one, left
`gina.popin.close(name)` and a form's `close()` ignored, even when the anchor's own
click handler called the close.

*Fixed in 0.7.7:* an `<a>` given its `href` after the content loaded did nothing when
clicked, and `gina.popin.close(name)` and a form's `close()` were ignored afterwards. A
link carrying `download` loaded its file into the popin instead of saving it, and a
`mailto:`, `tel:` or `javascript:` link failed with an error.

*Fixed in 0.7.15:* an `<a>` carrying `data-gina-dialog` or `data-gina-dialog-src` in the content
loaded its URL into the current popin instead of opening its dialog.

*Fixed in 0.7.15:* a link without `download` whose URL answered with a file had
the file's bytes written into the popin, where markup inside the file ran in the
page.

*Fixed in 0.7.15:* a link with a `target` was opened by script, with its `href` and
`target` alone, so its `rel` did nothing: the opened page kept `window.opener` and
received the Referer even with `rel="noopener noreferrer"`, and a
`target="_blank"` link with no `rel` kept the opener as well. In a popin holding a
form carrying `data-gina-form-inherits-data`, such a link also had
`?inheritedData=` added to its `href`.

```mermaid
flowchart TD
  U["a popin URL: a link, a trigger's source, load()"] --> R["resolved against the page"]
  R --> O{"the page's own origin?"}
  O -- yes --> L["loaded into the popin"]
  O -- no --> S{"http(s), same root domain?"}
  S -- yes --> L
  S -- no --> K{"an http(s) link, enabled in the content when it loaded?"}
  K -- yes --> B["left to the browser"]
  K -- no --> X["refused: error, status 0"]
```

*Changed in 0.7.15:* a link to another site was loaded into the popin by XHR. It
failed unless that site allowed it with CORS headers; when it did, the site's
markup was written into the popin, where it ran in the page. Such a link is now
left to the browser, and a trigger whose source is on another site, or a
`gina.popin.load()` of another site, is refused before any request (see
[The `gina.popin` API](#the-ginapopin-api)).

An HTML answer that something else sends into a popin follows the same rule: the
answer to a `data-gina-link` anchor that the link plugin registered inside an open
popin, and the answer to a form inside an open popin. It is written only when the
URL it came from, read after any redirect, is on the page's site. An answer from
another site writes nothing (no out-of-band swap either): `error` fires with status
`0`, on the link plugin's instance for a link and on the form for a form, and in dev
mode a console warning names the popin and the URL. Outside popins the link plugin
keeps its cross-origin answers.

*Changed in 0.7.15:* such an answer from another site that allowed the page with
CORS headers was written into the popin, where it ran in the page.

The popin's own load follows the same rule: the answer to a link in its content, a
popin trigger, a `data-gina-dialog` trigger or `gina.popin.load()` is read on the
URL it came from, after any redirect. An HTML answer from another site writes
nothing: `error` fires with status `0`, a popin still loading closes, and in dev
mode a console warning names the popin and the URL. A JSON answer keeps its
protocol, and a file answer is still saved.

*Changed in 0.7.15:* a URL on the page's site that answered with a redirect to
another site allowing the page with CORS headers had that site's markup written
into the popin, where it ran in the page.

## Loading state

While a popin loads, the trigger carries a loading attribute and the container
carries `data-gina-popin-loading`. They sit on different elements and answer
different questions: the container one says *this popin is filling*, the trigger
one says *this control is busy*.

:::caution Match the value, not the presence
The trigger attribute is never removed — it is set back to `"false"`. Style
`[data-gina-loading="true"]`; a bare `[data-gina-loading]` also matches a
released trigger and pins the busy style on permanently. Its name is
configurable through `gina.config.loadingAttribute`, so read that rather than
hard-coding the literal if your project renames it.
:::

Two more details worth knowing:

- `data-gina-popin-loading` lands on the shared container for the first load, and
  on the dialog element for every load after the first open. Write CSS that
  covers both.
- An open served entirely from a warm cache issues no request, so it sets
  **neither** attribute. That is expected, not a bug — there is nothing to wait
  for.

Gina ships a default look (a `progress` cursor and an opacity pulse, the pulse
gated on `prefers-reduced-motion`) which you can replace entirely. For a popin
that should appear instantly and fill afterwards, construct it with
`preOpen: true` and optionally your own `loadingShell` markup.

A pre-opened popin is in an explicit **loading state** — `isLoading` is `true` on the
popin object — from the moment its shell shows until its content lands and the real
open runs (`isOpen` stays `false` until then). While it loads, `close()` and `destroy()`
cancel the load and take the shell down: the content still in flight is dropped, a
transport still in flight is aborted without firing `error`, and a dismissed dialog never
comes back when its answer arrives. A native Escape on the shell takes the same path. If
the load fails, `error` fires first — a listener that calls `loadContent()` on the popin
keeps the dialog open with its own content — and the shell closes if nothing handled it,
so a failed load never leaves a spinner behind. A popin without `preOpen` shows nothing
while it loads and never enters the state.

*Fixed in 0.7.15:* page code that closed a popin and opened the same popin again in the same task
(a trigger click, `gina.popin.load(name, url).open()`, a `data-gina-dialog` trigger) saw nothing
open: the native `close` event of the close ran after the new open and cancelled its load, or
closed the popin once its content had landed. A click by a person runs in a later task and was
not affected.

### A load that never answers

By default a load waits as long as its request does, so a content request that never
answers keeps the shell showing and the trigger busy. Give the popin a limit, in
milliseconds, to fail such a load instead:

```js
new Popin({ name: 'report', preOpen: true, loadTimeout: 15000 });
```

To give the same limit to every popin that has none of its own:

```js
gina.setOptions({ popin: { loadTimeout: 15000 } });
```

A load still unanswered at the limit is aborted and fails like any other failed load:
`error` fires with `{ status: 408, error: 'Request Timeout' }`, a listener that calls
`loadContent()` keeps the dialog open with its own content, and otherwise the shell
closes. The trigger is released either way, and the limit applies with or without
`preOpen`.

- A popin's own `loadTimeout` wins over the one set through `gina.setOptions()`, and a
  popin's `0` means no limit for that popin.
- Closing the popin during the load still cancels it: no `error` follows, before the
  limit or after it.
- A hover or focus warm of the URL carries the same limit. A click that adopted a warm
  still in flight therefore does not wait forever: when the warm fails at its limit, the
  click loads the content itself, with its own limit, so the `error` comes at most twice
  the limit after the warm began.

There is no limit unless you set one: failing a slow load changes behaviour, so it stays
opt-in. *Added in 0.7.11.*

## The `gina.popin` API

```js
gina.popin.open(name);              // opens MODAL — see the caution above
gina.popin.close(name);
gina.popin.load(name, url, options);
gina.popin.loadContent(html);       // inject content you already have (into the active popin)
gina.popin.getActivePopin();        // the most recently opened OPEN popin, or null
gina.popin.getPopinContaining(el);  // the popin whose dialog contains el, or null
gina.popin.getPopinByName(name);
gina.popin.getPopinById(id);
gina.popin.isUrlAllowed(url);       // true when url is on the page's site
gina.popin.destroy(name);
```

The registry is shared across every popin instance, so a form in one popin can
redirect into another. `gina.popin.activePopinId` and `gina.popin.$popins` expose
the live state, and each popin object carries `isOpen` and — for a `preOpen: true`
popin — `isLoading` (see [Loading state](#loading-state)).

`open()` throws if the name is unknown, `loadContent()` throws if the popin is
neither open nor loading, and `load()` throws if the name cannot be resolved — so
guard calls whose names come from data. `load()` refuses a URL that is not on the
page's site (another site, a `data:` or `javascript:` URL, a URL that cannot be
parsed) before any request: the popin fires `error` with `{ status: 0, error }`, a
dev-mode console warning names the URL, and the returned handle's `open()` opens
nothing. Its answer is read on the URL it came from, after any redirect: an HTML
answer from another site is not written (`error` with `{ status: 0, error }`).
`gina.popin.isUrlAllowed(url)` applies that rule (since 0.7.15): it returns `true` for a
URL on the page's site, the page's own origin or another origin with the same root
domain, and `false` for any other URL. A protocol-relative URL (`//host/path`) is read as the absolute URL the
browser would request. Called on a popin instance —
`gina.popin.getPopinByName('details').loadContent(html)` — `loadContent()` loads
into **that** popin; called on `gina.popin` itself it loads into the active one.
Called on a popin that is still **loading**, it injects into the shell and completes
the open — `open` fires once, from that completion — and the content still in flight
lands afterwards as any later `loadContent()` would. `gina.popin.loadContent(html)`
reaches open popins only, since a loading popin is not the active one.

`load(name, url, options)` copies the options it is given: the object you pass is
left as it was, so one object can serve several loads, and each popin keeps its own
options. *Fixed in 0.7.11:* two popins loaded with `load()` and no options, or with
one options object passed to both loads, shared one options object, so the second
showed the first one's loading shell (`preOpen`) and took its `loadingShell` and
class.

`getActivePopin()` returns **open** popins only: with two open it returns the most
recently opened one, and a popin that is registered but not yet open — during its
own click-time load, for instance — is never returned. Prefer looking a popin up
by name when you know which one you mean, and `getPopinContaining(el)` when what
you know is an element inside it — that is how the validator decides where a
form's HTML answer goes (see [Reacting to the result](/guides/forms-and-validation#html-answers-and-popins)).

**Events**, observable with `gina.popin.on('<event>', handler)`. `ready` is the popin manager's own;
each of the others is heard from every popin, those registered later included. The handler receives
the event, then the payload:

| Event | Payload |
|---|---|
| `ready` | the popin |
| `open` | the popin |
| `close` | the popin |
| `loaded` | the response body |
| `success` | the parsed JSON body — a JSON answer that neither redirects nor reloads |
| `error` | `{ status, error }` — `{ status: 408, error: 'Request Timeout' }` when the [load limit](#a-load-that-never-answers) stopped the load |
| `destroy` | `{ name, id }` |

```js
gina.popin.on('open', function (event, $popin) {
    console.log($popin.name + ' is open');
});
```

To listen to one popin only, use its own `on()`: `gina.popin.getPopinByName('details').on('close', handler)`.
Register it before that popin's first open: a `loaded` handler given later can miss events.

*Fixed in 0.7.17:* `gina.popin.on()` received `ready` only, and an open whose content came from the
[preload](#preloading) fired no `loaded`. Handlers that never ran before now run.

*Fixed in 0.7.15:* a `loaded` handler registered on a popin before its first `data-gina-dialog`
open kept that open from showing anything. Each later open by such a trigger applied the content
once more than the one before, and a later `data-gina-popin-name` open applied it twice.

:::note Two names that do not fire
`progress` and `click` exist in the internal event registry but no current code
path delivers them — do not subscribe to them expecting callbacks. Use `loaded`
for content arrival, `success` for a JSON answer and `error` for failures.
`success` fires from 0.6.10; before that, such an answer raised `error` with a
`422` status.
:::

### A page in a frame

A gina page loaded in an `<iframe>` starts its own client: its `gina`, its `gina.popin` and the
popin container are the frame's own, so its popins open inside the frame and its
`data-gina-dialog` triggers and `new Popin()` work as on any page. A frame that needs the parent
page's popins calls them through `parent.gina.popin`, when the two pages share an origin.

*Fixed in 0.7.11:* a page in a same-origin frame took over its parent page's `gina` instance, so
its own popins did not start and `new Popin()` failed on the parent's container.

## Migrating from the legacy attributes

| Legacy (deprecated) | Current |
|---|---|
| `data-gina-popin-name="X"` | `data-gina-dialog="X"` |
| `data-gina-popin-url="/u"` | `data-gina-dialog-src="/u"` |

Both still work. A trigger that carries only legacy attributes gives no warning, so
search your templates for the two names. Three differences matter when you convert:

- **Modal mode.** A legacy trigger is always modal; the current API defaults to
  non-modal. If you rely on modal behaviour, add `data-gina-dialog-modal` when
  you convert.
- **Partial swaps.** `data-gina-dialog-target` has no effect on a *pure* legacy
  trigger — one carrying neither `data-gina-dialog` nor `data-gina-dialog-src`.
  Adding `data-gina-dialog-src` moves the trigger onto the current open path,
  and the partial swap starts working.
- **Setup.** Legacy triggers only work when your code constructs the matching
  popin (`new Popin({ name: '…' })`); the current API needs no setup at all.

Only those two attributes are deprecated. `data-gina-popin-loading` and
`data-gina-popin-is-link` are written by Gina, are current, and never warn — keep
styling `data-gina-popin-loading` as you do today.

:::caution Picking this up needs a bundle rebuild
The popin plugin ships inside each bundle's browser bundle. Upgrading the
framework updates the server half only — run `gina bundle:build` for plugin
changes to reach your pages.
:::

## Related

- [Client-Side Components](/guides/client-components) — widgets that upgrade
  automatically inside popin content and tear down on close.
- [SPA Navigation](/guides/client-navigation) — whole-page fragment navigation;
  it defers to popin-owned triggers and closes an open popin on swap.
- [Forms and Validation](/guides/forms-and-validation) — the submit lifecycle and
  loading state that forms inside popins participate in.
- [Controllers](/guides/controller) — `renderWithoutLayout()` for the layoutless
  fragments popins usually load.
