---
title: Caching
sidebar_label: Caching
sidebar_position: 2
description: How to cache rendered HTML and JSON responses in Gina, the Node.js MVC framework — memory, file-system, and redis (shared across replicas) backends, TTL modes, sliding windows, and event-driven invalidation.
level: intermediate
prereqs:
  - '[routing.json](/guides/routing)'
  - '[Controllers](/guides/controller)'
---

# Caching

Gina can cache rendered HTML pages and JSON responses so that repeated
requests to the same URL are served directly from memory or disk, bypassing
the controller and template engine entirely. Caching is configured per route in `routing.json` and switched on for the whole bundle by `server.cache.enable`, giving you fine-grained control over what is cached, for how long, and when entries are evicted.

```mermaid
flowchart LR
    A(["HTTP GET request"]) --> B{"Cache hit?"}

    B -- "hit" --> C["Cached response\n(memory, disk, or redis)"]
    C --> D(["HTTP response"])

    B -- "miss" --> E
    subgraph E["Full render pipeline — bypassed on hit"]
        direction LR
        E1["Router"] --> E2["Controller"] --> E3["Template engine"]
    end
    E --> F["Rendered response"]
    F --> G[("Cache store")]
    F --> D
```

Caching is opt-in: the cache stays off until you [turn it on for the
bundle](#quick-start), and it then serves the routes that declare a `cache`
field in `routing.json`.

:::tip Browser caching of your assets
This page covers the render cache — responses gina stores on the server. How long
browsers keep your scripts and stylesheets is set separately, by the content token
gina adds to their URLs: see [Versioned asset URLs](/reference/statics#versioned-asset-urls).
:::

---

## Quick start

**1. Turn the cache on for the bundle.** It is off by default. Set `enable` in
the `cache` block under `server` in the bundle's `settings.json`:

```json title="src/<bundle>/config/settings.json"
{
  "server": {
    "cache": { "enable": true }
  }
}
```

This turns it on in every environment. To keep it off while you develop, put
`{ "enable": true }` in `src/<bundle>/config/settings.server.cache.prod.json`
instead, which applies to `prod` only. The top-level `cache` block of
`settings.json` does not turn the cache on: see
[Server-level cache config](#server-level-cache-config).

**2. Add a `cache` field to any route:**

```json title="src/<bundle>/config/routing.json"
{
  "home": {
    "url": "/",
    "param": { "control": "home" },
    "cache": {
      "type": "memory",
      "ttl": 3600
    }
  }
}
```

The first `GET /` request renders and stores the response. Every subsequent
request is served from the cache until the entry expires, and its
[`Cache-Status`](#cache-status-response-header) header reports a `hit`.

:::danger Never cache a route you protect

A route that declares `cache` must not also declare `requireAuth`, `roles` or
`policy`. The cache is read before authorization runs, and the key is built from
the URL alone — it carries no user identity — so the first signed-in visitor's
page would be replayed to everyone who asked for that URL afterwards, signed in
or not.

Since 0.5.26 the bundle refuses to start on that pairing rather than serving it.
The same applies under
[deny-by-default](/guides/route-authorization#deny-by-default): a route the mode
gates cannot be cached either, unless you mark it `"public": true`.

Cache what is the same for every visitor. For a per-user page, leave the route
uncached and cache the expensive pieces behind it instead.

:::

:::caution Each host and language has its own cached page

Since 0.7.14 the key carries, beside the URL, the request values a page is
rendered with: the public scheme and host of a proxied request
(`X-Forwarded-Proto` with `X-Forwarded-Host`, or a `Host` without a port), its
`X-Forwarded-Prefix`, and the culture the request's culture cookie or
`Accept-Language` selects. Each combination is its own entry, and the culture is
compared as written: `fr` and `fr_FR` are two entries. A page is stored only
when it was rendered with exactly those values, so no visitor gets the page of
another host or language:

- on a route whose culture comes from its URL prefix
  ([`culturePrefix`](/guides/i18n)), a page is stored only for a request whose
  cookie or `Accept-Language` selects the same culture as the prefix; other
  requests render it each time;
- a page whose culture a middleware sets is stored only when it is the culture
  the request's headers select.

A script that pre-fills cached routes fills only the entries for the values it
sends. Send the host, scheme and language your visitors send (for example
`X-Forwarded-Proto: https` and `Accept-Language: fr` behind a proxy that sets
them), or the warmup fills entries no visitor reads.

Up to 0.7.13 the key was the URL alone: a cached page kept the host, webroot and
language of the request that filled the entry, in the links `getUrl()` builds
too, for every visitor, until the entry expired.

:::

---

## Configuration reference

The `cache` field accepts either a shorthand string or a full object.

```json
"cache": "memory"
```

```json
"cache": {
  "type"              : "memory",
  "ttl"               : 3600,
  "sliding"           : false,
  "maxAge"            : 86400,
  "invalidateOnEvents": ["invoice#saved"]
}
```

| Field | Type | Default | Description |
|---|---|---|---|
| `type` | `"memory"` \| `"fs"` \| `"redis"` | server default | Storage backend (see [Storage backends](#storage-backends)). Inherits [`server.cache.type`](#server-level-cache-config) (default `"memory"`) when omitted. `redis` also needs [`server.cache.store`](#server-level-cache-config) and a `ttl` (or `invalidateOnEvents`). |
| `ttl` | number (seconds, fractional ok) | server default | Expiry duration. Meaning depends on `sliding` — see [Expiration modes](#expiration-modes). |
| `sliding` | boolean | server default | Enable sliding-window expiration. Inherits [`server.cache.sliding`](#server-level-cache-config) (default `false`) when omitted. |
| `maxAge` | number (seconds, fractional ok) | server default | Absolute lifetime ceiling. Only meaningful when `sliding: true`. Inherits [`server.cache.maxAge`](#server-level-cache-config) when omitted. |
| `invalidateOnEvents` | string[] | — | Event names that immediately evict this entry (see [Event-driven invalidation](#event-driven-invalidation)). |
| `visibility` | `"private"` \| `"public"` | `"private"` | The `Cache-Control` visibility sent with the response while the server cache is on: `private` (the visitor's browser only) or `public` (shared caches too). Stored with the entry, so a hit replays it. |

Only `GET` requests are cached. `POST`, `PUT`, `DELETE`, and other methods
always bypass the cache.

While the server cache is on, a route's `cache` field also gives its `GET`
responses a `Cache-Control: <visibility>, max-age=<ttl>` header (the route's
`ttl`, or the bundle default; `visibility` defaults to `private`), so the
visitor's browser may reuse the response for that long without asking again.
On a response served from the cache, `max-age` is the time its entry has left.
Since 0.7.14 the same responses list in `Vary` the request headers the page
depends on: `Accept-Language` and `Cookie` (the culture cookie) select its
language, and `X-Forwarded-Host`, `X-Forwarded-Proto` and `X-Forwarded-Prefix`
its host, scheme and prefix behind a proxy. They come after the names the
response already lists (a configured `vary: Origin` stays first), so a browser
or a shared cache reuses a response only for a request that sends the same
values. `Vary: Cookie` makes a browser fetch the page again after any of its
cookies changes, and a shared cache in front of a `public` route keeps a copy
per cookie value, or none.
With the server cache off, the route adds no `Cache-Control` at all: nothing on
the server stores the response, so the browser is not told to reuse it either
(since 0.7.4 — earlier releases sent the header whatever the switch).

---

## Storage backends

### `memory`

The rendered response is stored as a string in the server's in-process `Map`.

```json
"cache": { "type": "memory", "ttl": 3600 }
```

**Use for:** the most frequently accessed, session-independent pages where
raw speed matters.

**Trade-off:** every cached page consumes heap. Keep the entry count bounded
with a short `ttl` or use `invalidateOnEvents` to evict on data changes.

### `fs` (file system)

The rendered response is written to disk. Only the file path is stored in the
in-process `Map`, so heap use is minimal regardless of response size.

```json
"cache": { "type": "fs", "ttl": 3600 }
```

Files are written to:
```
${cache.path}/${bundle}/${variant}/html${url}.html      ← HTML responses
${cache.path}/${bundle}/${variant}/data${url}.json      ← JSON responses
```

`${variant}` is `v` followed by 32 hexadecimal characters: one directory for
each host, prefix and culture a page was stored for (since 0.7.14; see
*Each host and language has its own cached page* under
[Quick start](#quick-start)).

`${url}` is the request URL, its query included, with `index` added after a
trailing slash. Since 0.7.18, a URL that cannot be a file name as it is gets
`/~` followed by 64 hexadecimal characters (its SHA-256) in the same folder,
and is cached like any other. That is a URL with a `.` or `..` segment, `//`,
a back-slash, a `,` or `;` before a `/`, a last segment `index`, or more than
240 bytes.

When an entry expires or is invalidated the cached file is deleted
automatically.

**Use for:** large HTML pages, session-aware content where payload size would
strain the heap.

#### Surviving a restart

Unlike `memory` (which is volatile and cold on every boot), the `fs` backend
**persists across a server restart**. The in-process index starts empty on
boot, but on the first request to a cached URL Gina reads the response back
from disk and repopulates the index — so a restart does not cold-start your
cache.

The original expiry is preserved: **a restart never extends a TTL**. A
non-sliding entry still expires at its original creation time plus `ttl`; a
sliding entry keeps its absolute `maxAge` ceiling. (The idle `ttl` window of a
sliding entry restarts on the first post-restart access, since last-access time
is not persisted to disk.)

Each cached file has a small sibling `<file>.meta` JSON file holding the
entry's expiry metadata (created-at, `ttl`, `sliding`, `maxAge`, visibility,
response headers). Both files are removed together on eviction. Leave the
`.meta` files in place — deleting one turns its entry into a cache miss (the
response is simply re-rendered on the next request).

:::note Cache path
Restart read-back resolves files under `server.cache.path`, the directory the
entries are written to (since 0.7.4 — until 0.7.3 it looked under the top-level
`cachePath`, `${projectPath}/cache`, so a bundle with its own `server.cache.path`
rendered every cached URL once more after a restart). The framework default ties
both to the same directory.
:::

### `redis` (shared L2 across replicas)

The `redis` backend adds a **shared second tier (L2)** on top of each replica's
in-process `memory` tier (L1). A rendered response is written to L1 synchronously
*and* to a shared redis, so every replica behind your load balancer serves the same
cached page — and a freshly-started or scaled-up replica serves content a peer
already rendered, instead of cold-starting its own cache.

```json title="src/<bundle>/config/routing.json"
"cache": { "type": "redis", "ttl": 3600 }
```

Redis needs a connection, named by `store` in the `settings.json` `cache` block,
which points at a `connectors.json` redis entry. As for every backend, the cache
itself must also be [turned on](#server-level-cache-config) with
`server.cache.enable`:

```json title="src/<bundle>/config/settings.json"
{
  "cache": { "type": "redis", "store": "cacheRedis" }
}
```

```json title="src/<bundle>/config/connectors.json"
{
  "cacheRedis": { "connector": "redis", "host": "127.0.0.1", "port": 6379 }
}
```

The `redis` connector uses `ioredis`, resolved from your project's
`node_modules` — run `npm install ioredis` in the project.

**How the two tiers cooperate:**

- **Write** — the response is stored in L1 (this replica's heap) synchronously and
  pushed to redis fire-and-forget with the entry's TTL. The response never waits on
  redis.
- **Read** — a request that misses L1 *warms* it from redis, repopulating L1 with
  the authoritative remaining TTL (an L1 entry can never outlive its L2 key), then
  serves it. A cold replica's first hit to a cached URL therefore comes straight
  from the shared L2.
- **Invalidate** — `delete` / `clear` / `invalidateByEvent` remove the matching
  redis keys as well as the L1 entries.

**Fail-open** — if redis is down or a command fails, caching transparently degrades
to per-replica `memory` behaviour (one diagnostic warning per process); a render is
never blocked or failed by a redis outage.

:::note Cross-replica invalidation reaches only registered keys
An event invalidation DELs from redis only the keys **this** replica registered via
`invalidateOnEvents`. A page cached solely on another replica stays in L2 until its
natural expiry. Give redis routes a `ttl` so nothing lives forever — see the boot
check below.
:::

#### Boot-time validation

A mis-configured redis cache fails in ways invisible until the first cache miss, so
Gina validates the resolved cache config **at boot** and refuses to start
(fail-fast) on an unsupported shape:

| Condition | Result |
|---|---|
| A `redis` route with `sliding: true` | **Boot aborts** — redis TTL is per-key absolute; sliding is not supported. Drop `sliding`, or use `memory` / `fs`. |
| A `redis` route with no `ttl` **and** no `invalidateOnEvents` | **Boot aborts** — a non-expiring redis key is orphaned permanently on a [release-namespace](#release-namespacing) change. Add a `ttl` (or `invalidateOnEvents`). |
| Any `redis` route but no `server.cache.store` | **Boot aborts** — the L2 connection cannot be built. |
| An unknown `cache.type` (per-route or bundle-wide) | **Warning** — that surface is simply not cached. |
| A `redis` route with `invalidateOnEvents` but no `ttl` | **Warning** — the invalidate-only pattern works, but the key is still orphaned on a namespace change. |

Validation and the redis connection are both gated on
[`server.cache.enable`](#server-level-cache-config): a bundle with caching disabled
boots normally and opens no redis connection, even if a route names the redis
strategy (a would-be-fatal config logs a warning naming the future error instead of
aborting).

**Use for:** multi-replica / horizontally-scaled deployments where every instance
should share one cache and a new instance should start warm.

---

## Expiration modes

### Absolute TTL (default)

```json
"cache": { "type": "memory", "ttl": 3600 }
```

The entry is evicted exactly `ttl` seconds after it was first written,
regardless of traffic. The simplest mode: a cached page is at most `ttl`
seconds stale.

### Sliding window

```json
"cache": { "type": "memory", "ttl": 300, "sliding": true }
```

`ttl` becomes an **idle threshold**. The timer resets on every cache hit.
The entry stays alive as long as it keeps receiving requests more frequently
than once every `ttl` seconds. When traffic stops, the entry expires `ttl`
seconds after the last hit.

This keeps popular routes permanently warm without pre-tuning a large fixed
TTL.

:::caution No hard ceiling
Without `maxAge`, a constantly-accessed entry never expires. Stale data can
persist indefinitely on busy routes. Add `maxAge` unless you have a separate
invalidation strategy via `invalidateOnEvents`.
:::

### Sliding window + absolute ceiling (recommended)

```json
"cache": { "type": "memory", "ttl": 300, "sliding": true, "maxAge": 3600 }
```

Combines both: the entry is evicted when it has been **idle for `ttl`
seconds** or when it reaches **`maxAge` seconds of age** — whichever comes
first.

This is the recommended pattern when `sliding` is enabled. Popular routes
stay warm; no entry can outlive `maxAge`, bounding data staleness even under
constant traffic.

### Choosing a mode

| Scenario | Recommended config |
|---|---|
| Static content, predictable staleness window | `{ ttl }` |
| Popular page, keep warm, no freshness requirement | `{ ttl, sliding: true }` |
| Popular page with a maximum staleness guarantee | `{ ttl, sliding: true, maxAge }` |
| Data invalidated by application events | `{ ttl, invalidateOnEvents: [...] }` |

---

## `ttl` and `maxAge` — what is the difference?

Both are durations in **seconds** (fractional values such as `0.5` are
supported), but they measure from different reference points:

| Field | Measures from | Active when |
|---|---|---|
| `ttl` | Last **access** time (sliding) or creation time (non-sliding) | Always |
| `maxAge` | **Creation** time, always | `sliding: true` only |

Without `sliding`, `ttl` already defines the absolute lifetime — `maxAge` is
redundant. With `sliding`, `ttl` is the idle window and `maxAge` is the hard
ceiling. They are genuinely independent: a route with `ttl: 300, maxAge: 3600`
can serve thousands of hits in an hour and still be evicted at the 1-hour
mark.

---

## Event-driven invalidation

Use `invalidateOnEvents` to evict a cached entry immediately when your
application emits a named event — for example, when a record is saved.

```json
"invoice-list": {
  "url": "/invoices",
  "param": { "control": "invoices", "file": "list" },
  "cache": {
    "type"              : "memory",
    "ttl"               : 3600,
    "invalidateOnEvents": ["invoice#saved", "invoice#deleted"]
  }
}
```

Then fire it from your controller:

```js
self.cache.invalidateByEvent('invoice#saved'); // => 2
```

All cache entries registered to `invoice#saved` are evicted immediately,
regardless of their remaining TTL, and the call returns how many were evicted.
For an `fs`-cached entry the file on disk is removed with it — including after a
restart, since the registration is stored alongside the cached body.

:::caution Scope is the calling process
`self.cache` reaches **its own bundle's cache only** — the `memory` store lives in
that bundle's heap. When a write in one bundle must evict pages cached by
*another* bundle, use the external trigger below.
:::

### Invalidating across bundles

```tty
$ gina cache:clear @<project_name> --event=invoice#saved
```

or, for a deploy pipeline / a webhook:

```tty
$ curl -X POST 'http://127.0.0.1:<port>/_gina/cache/clear?event=invoice%23saved'
```

```json
{ "ok": true, "event": "invoice#saved", "cleared": 2 }
```

Both evict only the entries registered to that event — not the whole cache. The
endpoint is admin-gated exactly like `?bundle=` (see
[Flushing the cache](#flushing-the-cache)), and `event` takes precedence over
`bundle` when both are given.

---

## Cache-Status response header

Responses that interact with the render cache carry an
[RFC 9211](https://www.rfc-editor.org/rfc/rfc9211.html) `Cache-Status` header:

| Value | Meaning |
|---|---|
| `gina-cache; fwd=uri-miss` | No cached entry for this URL — the response was rendered normally. |
| `gina-cache; hit; ttl=NNN; detail=memory` | Served from the in-process tier (L1). `NNN` seconds of absolute TTL remaining. |
| `gina-cache; hit; ttl=NNN; detail=redis` | Served from the shared redis tier (L2) by a replica whose own L1 missed — the **cross-replica warm**. The entry is repopulated into L1, so this replica's next request reports `detail=memory`. |
| `gina-cache; hit; ttl=NNN; detail=fs` | Served from the on-disk `fs` backend (read back from disk after a restart). |
| `gina-cache; hit; ttl=NNN; max-age=MMM; detail=memory` | Served from cache in sliding mode. `NNN` seconds until idle eviction; `MMM` seconds until the absolute ceiling. |

`detail` names the physical tier that served the bytes **on this request**
(RFC 9211 §2.8 — implementation-specific by design). `ttl` is the remaining
freshness lifetime in seconds, and `fwd=uri-miss` is the RFC miss form — "the
cache did not contain any responses that matched the request URI".

### The Cache-Status identifier

`gina-cache` is the **default** identifier — RFC 9211 §2 leaves the value to
the deployment, and `server.cache.name` (a sibling of `type` / `store` in the
`settings.json` `cache` block) replaces it with an operator-chosen token.
Every parameter after the identifier is unchanged, and the identifier is
resolved once at boot and used by every emission on both engines, hit and
miss — it never varies per route or per request.

Accepted values are a conservative subset of the RFC 8941 token grammar: a
letter followed by up to 63 of `[A-Za-z0-9._-]`. An invalid value is ignored
with a boot warn — the framework never rewrites a name you did not choose.

When [`server.hidePoweredBy`](/guides/security-headers#hide-x-powered-by-hdr8)
is `true` and the cache is enabled, leaving `name` unset logs a boot warn:
the operator has declared that the wire should not name the stack, but the
default identifier still does. Set any token (for example `"cache"`) to close
the disclosure, or set `"gina-cache"` explicitly to keep the current wire and
silence the warn. The identifier is a documented-stable wire value, so it
never changes implicitly — monitoring that matches on `gina-cache; hit`
keeps matching until you configure otherwise.

:::note Which responses carry the header
With the Isaac engine (the default), every `GET` on a cache-enabled bundle
carries the header — including the miss form on routes that never opted into
caching. With the Express engine, the header is emitted on routes served
through the shared cache read path (`redis`-backed routes today).
:::

Use this header to verify caching behavior — including that cross-replica
warms actually happen — without inspecting server logs (the server's
`[200][…]` log lines carry the same string).

---

## Server-level cache config

Two blocks configure the cache for a whole bundle: `server.cache`, which turns
it on and holds the bundle-wide defaults, and the top-level `cache` block of
`settings.json`, which names the default storage backend.

### The switch and the defaults: `server.cache`

```json title="src/<bundle>/config/settings.json"
{
  "server": {
    "cache": {
      "enable" : true,
      "path"   : "/path/to/cache/dir",
      "ttl"    : 3600,
      "sliding": false,
      "maxAge" : 86400
    }
  }
}
```

| Field | Description |
|---|---|
| `enable` | Master switch: `true` (or `"true"`) turns the render cache on. Defaults to `false`; while it is off, no response is stored in or served from the cache, whatever the routes declare. |
| `path` | Directory for `fs`-type cached files. |
| `ttl` | Default TTL in seconds (fractional values such as `0.5` are supported) used when a route's `cache` config does not specify one. Defaults to `3600`. |
| `sliding` | Bundle-wide [sliding-window](#expiration-modes) default, inherited by routes that omit `sliding`. Boolean; defaults to `false`. |
| `maxAge` | Bundle-wide [absolute lifetime ceiling](#expiration-modes) in seconds, inherited by routes that omit `maxAge`. Only meaningful when `sliding` is `true`; `0`, the default, sets no ceiling. |
| `maxEntries` | Upper bound on entries held in the in-memory cache; the least recently used are evicted past it. Defaults to `1000`. |

`server.cache` can be set in three places. When more than one sets the same
key, the first in this list wins:

1. `src/<bundle>/config/settings.server.cache.<env>.json`, for one environment
   only (see [the settings reference](/reference/settings#settingsservercacheenvjson)).
2. `src/<bundle>/config/settings.json`, under `server`, for every environment.
3. The project's `env.json`, under the bundle and the environment:
   `{ "<bundle>": { "prod": { "server": { "cache": { "enable": true } } } } }`.

A key that none of them sets keeps the framework default given above.

### The default backend: the top-level `cache` block

```json title="src/<bundle>/config/settings.json"
{
  "cache": {
    "type": "memory"
  }
}
```

| Field | Description |
|---|---|
| `type` | Bundle-wide default storage backend (`"memory"` \| `"fs"` \| `"redis"`), inherited by routes that set `cache` but omit `type`. Defaults to `"memory"`. A per-route `cache.type` always wins. |
| `store` | **Required for `redis`.** The name of a `connectors.json` redis entry (`{ "<name>": { "connector": "redis", "host": …, "port": … } }`) that provides the shared L2 connection. Ignored by `memory` / `fs`. See [redis](#redis-shared-l2-across-replicas). |
| `name` | Optional [RFC 9211](https://www.rfc-editor.org/rfc/rfc9211.html) `Cache-Status` identifier reported on the wire (default `gina-cache` — the wire is unchanged when unset). A letter followed by up to 63 of `[A-Za-z0-9._-]` (a conservative RFC 8941 token subset); an invalid value is ignored with a boot warn. See [the Cache-Status identifier](#the-cache-status-identifier). |

:::caution The top-level `cache` block does not turn the cache on
Use it for `type`, `store` and `name`. The six keys the framework sets by
default (`enable`, `path`, `ttl`, `sliding`, `maxAge` and `maxEntries`) are
ignored there, because those defaults take precedence over that block. If an earlier version
of this page led you to put `"enable": "true"` there, move it under
`server.cache`, as above. Since 0.7.4 the bundle logs a boot warning for each of
those keys it finds in the top-level block, naming `server.cache`.
:::

---

## Release namespacing

Cached entries are scoped to a **release namespace** so a new deployment never
serves a page that was rendered by old code. The namespace is prepended to every
cache key and (for `fs`) is a directory segment in the cache path:

| Source | When used |
|---|---|
| `GINA_CACHE_NAMESPACE` env var | Whenever it is set — an operator-chosen id such as a git commit SHA or a CI build number. Bump it on every deploy for exact per-release invalidation. |
| `GINA_VERSION` env var | The fallback (set automatically to the framework version). |
| _(neither set)_ | The flat, un-namespaced layout — rare, since `GINA_VERSION` is normally set at runtime. |

By default the cache is therefore namespaced by **framework version**: upgrading
Gina automatically invalidates every cached page. To invalidate on your *own*
release cadence — independent of framework upgrades — set `GINA_CACHE_NAMESPACE`
to a value that changes on each deploy:

```bash
export GINA_CACHE_NAMESPACE=$(git rev-parse --short HEAD)
```

The value is treated as a simple identifier (characters outside
`A-Z a-z 0-9 . _ -` are replaced with `_`).

For the `fs` backend, each namespace gets its own subdirectory:

```
${cache.path}/${bundle}/${namespace}/${variant}/html${url}.html
${cache.path}/${bundle}/${namespace}/${variant}/data${url}.json
```

When the namespace changes, new files are written under the new directory and
the previous namespace's files are left in place (orphaned) until cleared.
Reclaim them with [`gina cache:clear`](#flushing-the-cache) (see below), or prune
the stale namespace directories under `server.cache.path` as part of your
deploy.

---

## Flushing the cache

To clear a bundle's render/output cache on demand — the `static:` (HTML) and
`data:` (JSON) namespaces only, never compiled templates or HTTP/2 sessions —
use the [`gina cache:clear`](/cli/cli-cache#cacheclear) CLI:

```bash
gina cache:clear <bundle> @<project>              # flush one bundle
gina cache:clear @<project>                       # flush every bundle
gina cache:clear <bundle> @<project> --dry-run    # preview — removes nothing
```

:::note The compiled-template cache carries no request data

With `server.cache.enable` on, gina also keeps each view's **compiled swig template** in memory and persists the processed layout under the bundle's `templates/html/.gina-layout-cache/`. Since 0.7.11 neither holds per-request data. The dev Inspector's `window.__ginaData` script and the hidden inputs that carry a popin's data are spliced into the executed HTML *after* the template runs (since 0.6.27), and swig renders the values gina's client loader reads for each request (the public hostname and webroot, the proxy host, the culture and its validation labels) and a layout's `{{ page.section }}` from that request's data (since 0.7.11), so a cache hit serves the current request's values. Earlier releases wrote the first request's values into both, which every later render — and every later process — then served: the Inspector payload up to 0.6.26 (a cross-request disclosure whenever the Inspector was injected), and the loader's hostname, webroot and culture up to 0.7.10 (a forwarded host or prefix sent by that first request reached every later visitor; see the [0.7.11 migration notes](/migration#0710--0711)). A layout-cache file left by an earlier release is healed on the next compile; deleting the directory is optional, never required.

With the cache off, nothing is written there since 0.7.11: each render assembles its layout in memory and compiles the page against it, and a `.gina-layout-cache` directory an earlier release left is no longer read. Up to 0.7.10 every render with the cache off wrote the layout to that directory and compiled from it, so concurrent renders could serve one another's request values (see the [0.7.11 migration notes](/migration#0710--0711)).

:::

:::note Includes are compiled once per process outside dev mode

Since 0.7.14, outside dev mode, swig keeps each template an `{% include %}` reads, compiled, for the life of the bundle process, whether `server.cache.enable` is on or off: an include inside a `{% for %}` loop is read and compiled once, not on every iteration of every render. A template read by `self.engine.compileFile()` or `self.engine.renderFile()`, or compiled by `self.engine.compile()` with a `filename` option, is kept the same way; pass `cache: false` in the options of a `compile()` whose source changes from call to call. A template change reaches a running bundle at its restart: `gina cache:clear` does not drop these compiled templates, and `self.engine.invalidateCache()` drops them in the process that calls it. In dev mode every render still reads and compiles its includes, so an edit shows on the next render. The page and its layout are compiled on each render, unless `server.cache.enable` is on, as before. A bundle that renders with its own swig (`swig.useProject`) below 2.9.6 keeps compiling its includes on every render; see the [0.7.14 migration notes](/migration#0713--0714).

:::

It runs two passes: an **offline** reclaim of the on-disk cache directories
(including the orphaned prior-namespace directories described above), and an
**in-heap** flush of the running bundle. A bundle that is not running still gets
its on-disk cache reclaimed offline.

### The `POST /_gina/cache/clear` endpoint

The in-heap flush is backed by a built-in admin endpoint the CLI posts to. You
can also call it directly — for example, from a deploy hook:

```bash
curl -X POST 'http://127.0.0.1:<port>/_gina/cache/clear?bundle=<name>'
# → {"ok":true,"bundle":"<name>","cleared":<n>}
```

- **POST only** — a flush is a mutation, never a safe/idempotent `GET` (which a
  prefetch or crawler could fire).
- **Admin-gated** — the same IP allowlist as `/_gina/cache/stats`, read from
  `app.json` `admin.allowFrom` (default: loopback only). A request from a
  disallowed address gets `403`. Loopback admits only a caller that connects
  directly: since 0.7.1 a request relayed by a proxy on the bundle's own host is
  refused too (see [`admin.allowFrom`](/reference/app#admin)), so call the
  bundle's port.
- The optional `?bundle=<name>` query restricts the flush to one bundle; omit it
  to flush every bundle's output entries in the shared cache.
- It drops the live cache entries and, for `fs` entries, removes the
  current-namespace body file and its `.meta` sidecar. Orphaned
  prior-namespace files on disk are reclaimed by the CLI's offline pass, not the
  endpoint.

### Inspecting the cache — the `GET /_gina/cache/stats` endpoint

The sibling read endpoint reports the live in-process cache plus — when the
bundle uses the [`redis` backend](#redis-shared-l2-across-replicas) — the
health of the shared L2 connection:

```bash
curl 'http://127.0.0.1:<port>/_gina/cache/stats'
```

```json
{
  "size": 1,
  "entries": [
    { "key": "0.7.14:static:demo:v2220e2a7463b81d0fe2d582623e0318e:/", "type": "memory", "sliding": false,
      "createdAt": "…", "lastAccessedAt": "…", "ttlRemaining": 569.3, "maxAgeRemaining": null,
      "variant": "https://www.example.com||en" }
  ],
  "l2": {
    "store": "redis", "status": "ready", "mode": "standalone", "prefix": "cache:",
    "errorCount": 0, "lastError": null, "lastErrorAt": null
  }
}
```

- **Admin-gated** like `/_gina/cache/clear` (`app.json` `admin.allowFrom`,
  default loopback only).
- **`variant`** (since 0.7.14) — on an output-cache entry, the values it was
  stored for, as `<scheme>://<host>|<prefix>|<culture>`: an empty host for a
  direct request, an empty prefix when the request sent none.
- The `l2` block is **additive** — it is absent on `memory`/`fs`-only bundles,
  so existing consumers of `{ size, entries }` are unaffected.
- `l2.status` is the redis driver's live connection state (`ready`,
  `connecting`, `reconnecting`, `close`, `end`). Reading it costs **no network
  round-trip**, so the endpoint never hangs on a dead redis. During an outage
  you will see `status` leave `ready` while `errorCount` climbs and
  `lastError` names the failure (for example `connect ECONNREFUSED …`) —
  cached routes keep serving via fail-open rendering meanwhile.
- `errorCount` tallies **connection-level** driver errors only; per-command
  failures (timeouts on a black-holed socket, rejected reads) fail open into a
  normal render and are not counted here.

---

## What a cache hit sends back

A hit sends the stored body with the headers stored when the entry was filled,
except these:

| Header | On a hit |
|---|---|
| `Cache-Status` | Set for this response (see [Cache-Status response header](#cache-status-response-header)). |
| `Cache-Control` | `max-age` is the time the entry has left, when it has a TTL. |
| `Vary` | As on the response that filled the entry: its names, then `Accept-Language`, `Cookie`, `X-Forwarded-Host`, `X-Forwarded-Proto` and `X-Forwarded-Prefix`. |
| `Access-Control-Allow-Origin` | This request's own value, picked as for a response that is not cached. The filling request's is never stored. |
| `Content-Security-Policy` with a nonce | A new nonce, in the header and in the page. |
| `X-Request-Id` | This request's own id: its inbound `X-Request-Id` when valid, else a new one. |
| `Set-Cookie` | The filling request's cookies are never stored, so never sent. |
| `RateLimit`, `RateLimit-Policy` | Never stored, so never sent: a hit is answered before the [rate-limit](/guides/rate-limiting) gate runs, so it is not counted. |

So a cookie set on a cached route, by a middleware or by the action, reaches
only the visitor whose request filled the entry. On the Isaac engine a hit is
answered before any middleware runs, so it carries no cookie at all: a page
that needs a cookie per visitor, such as the [CSRF](/guides/csrf) token
cookie, gets it from the next page that is not cached. On the Express engine,
where only `redis` entries are served from the cache, the bundle's middleware
runs before the hit and the cookies it sets are kept.

Before 0.7.10 a hit also sent the stored `X-Request-Id` and `Set-Cookie`: those
of the request that filled the entry. Before 0.7.14 it sent that request's
`Access-Control-Allow-Origin`, `RateLimit` and `RateLimit-Policy` too, and `Vary`
named none of the request headers the page depends on.

---

## Caching and sessions

Cached responses are served **before** the controller runs, which means
session data is not available when serving from cache. Avoid caching routes
that render session-specific content (e.g. user dashboards, shopping carts).

Use the `fs` backend and short TTLs for pages that are mostly static but
occasionally personalised, or rely on `invalidateOnEvents` to evict when the
underlying data changes.
