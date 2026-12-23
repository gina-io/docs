---
title: Logging
sidebar_label: Logging
sidebar_position: 5
description: How logging works in Gina, the Node.js MVC framework — RFC 5424 severity levels, hierarchy-based filtering, multi-bundle group isolation, the MQ tail transport, opt-in structured (JSON) output, and log configuration.
level: intermediate
prereqs:
  - '[Projects and bundles](/concepts/projects-and-bundles)'
  - '[Environments](/concepts/environments)'
---

# Logging

Gina's logger is a multi-group, multi-transport structured logger built on top of
Node.js `process.emit`. It replaces the global `console` object so your bundle code
calls `console.info(...)`, `console.err(...)`, etc. as normal — with full control
over what gets shown, where, and at what severity. Because each Gina bundle runs as a separate Node.js process, log groups are isolated per bundle, and `gina tail` aggregates them into a single real-time stream on port 8125.

---

## How it works

Every `console.*` call goes through a four-step pipeline:

```mermaid
flowchart LR
    A["console.notice(msg)<br/>console.debug(msg)<br/>etc."] --> B

    subgraph B["write()  — hierarchy filter"]
        direction TB
        B1["is level.code<br/>in hierarchy array?"]
        B1 -->|yes| B2["build content string"]
        B1 -->|no| DROP["dropped silently"]
    end

    B2 --> C["emit()<br/>process.emit per flow"]

    C --> D["logger:default"]
    C --> E["logger:mq"]

    D --> F["DefaultContainer<br/>format → process.stdout"]
    E --> G["MqContainer<br/>MQSpeaker → port 8125"]
    G --> H["MQListener<br/>gina tail"]
```

1. **`write()`** — checks whether the message's severity code appears in the
   active hierarchy's allowed-codes array. If not, the message is silently
   dropped before any I/O happens.
2. **`emit()`** — broadcasts the raw payload to every registered flow via
   `process.emit('logger#<flow>', JSON.stringify(payload))`.
3. **Containers** (transports) — each flow has a container that listens for
   its event. The `default` container formats and writes to `process.stdout`.
   The `mq` container forwards to the MQ speaker on port `8125`.
4. **`format()`** — applied inside each container. Applies the template
   `[%d] [%s][%a] %m`, pads the level name to a fixed width, and wraps the
   line in the level's ANSI color.

The output line looks like:

```
[2026 Mar 05 17:54:34] [info   ][frontend@myproject] Server listening on port 3100
```

---

## Log levels

Gina follows the [Syslog severity scale (RFC 5424)](https://datatracker.ietf.org/doc/html/rfc5424#section-6.2.1)
for its level codes. Lower code = higher severity.

| Method | Alias | Code | Color | Description |
|--------|-------|:----:|-------|-------------|
| `console.emerg(msg)` | — | 0 | magenta | System is unusable. Process exits. |
| `console.alert(msg)` | — | 1 | red | Immediate action required. |
| `console.crit(msg)` | — | 2 | magenta | Critical condition. |
| `console.err(msg)` | `console.error` *(deprecated)* | 3 | red | Error condition. |
| `console.warning(msg)` | `console.warn` *(deprecated)* | 4 | yellow | Warning condition. |
| `console.notice(msg)` | — | 5 | black† | Normal but significant event. See [notice](#the-notice-level). |
| `console.info(msg)` | — | 6 | cyan | Informational message. |
| `console.debug(msg)` | — | 7 | gray | Debug detail. |

> † `notice` renders in black — use a light-background terminal, or override the
> color in `~/.gina/user/extensions/logger/default/config.json`.

---

## Hierarchy — the cascade design

### Valid hierarchies

The active hierarchy controls which levels are visible. Set it with:

```bash
gina framework:set --log-level=debug
```

or at runtime inside a bundle (see [Setting the level in code](#setting-the-level-in-code)).

Valid values: `trace` · `debug` · `info` · `warn` · `error` · `fatal`

:::caution
Setting `LOG_LEVEL` to a level name that is not a valid hierarchy (e.g. `notice`,
`alert`, `crit`) will cause the logger to fall back to `info` with a warning. This
is enforced both at init time and when calling `console.setLevel()`.
:::

### Which messages appear at each hierarchy

```mermaid
%%{init: {"theme": "neutral"}}%%
block-beta
  columns 9
  H["Hierarchy"]:1 E0["emerg<br/>0"]:1 E1["alert<br/>1"]:1 E2["crit<br/>2"]:1 E3["err<br/>3"]:1 E4["warn<br/>4"]:1 E5["notice<br/>5"]:1 E6["info<br/>6"]:1 E7["debug<br/>7"]:1

  T["trace"]:1  T0["✓"]:1 T1["✓"]:1 T2["✓"]:1 T3["✓"]:1 T4["✓"]:1 T5["✓"]:1 T6["✓"]:1 T7["✓"]:1
  D["debug"]:1  D0["✓"]:1 D1["✓"]:1 D2["✓"]:1 D3["✓"]:1 D4["✓"]:1 D5["✓"]:1 D6["✓"]:1 D7["✓"]:1
  I["info"]:1   I0["✓"]:1 I1["✓"]:1 I2["✓"]:1 I3["✓"]:1 I4["✓"]:1 I5["✓"]:1 I6["✓"]:1 I7["–"]:1
  W["warn"]:1   W0["✓"]:1 W1["✓"]:1 W2["✓"]:1 W3["✓"]:1 W4["✓"]:1 W5["✓"]:1 W6["–"]:1 W7["–"]:1
  ER["error"]:1 R0["✓"]:1 R1["✓"]:1 R2["✓"]:1 R3["✓"]:1 R4["–"]:1 R5["✓"]:1 R6["–"]:1 R7["–"]:1
  F["fatal"]:1  F0["✓"]:1 F1["✓"]:1 F2["✓"]:1 F3["–"]:1 F4["–"]:1 F5["✓"]:1 F6["–"]:1 F7["–"]:1
```

As a plain table:

| Hierarchy | emerg (0) | alert (1) | crit (2) | err (3) | warn (4) | notice (5) | info (6) | debug (7) |
|-----------|:---------:|:---------:|:--------:|:-------:|:--------:|:----------:|:--------:|:---------:|
| `trace`   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `debug`   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `info`    | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| `warn`    | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — | — |
| `error`   | ✓ | ✓ | ✓ | ✓ | — | ✓ | — | — |
| `fatal`   | ✓ | ✓ | ✓ | — | — | ✓ | — | — |

### How this differs from standard syslog

Standard syslog uses a **pure threshold**: setting the level to `warn` shows everything
with a code **≤ 4** (emerg through warn). The rule is simply `message.code ≤ hierarchy.code`.

Gina's cascade is an **explicit whitelist per hierarchy**. Each entry is an array of
allowed codes. This is a deliberate deviation with one specific goal: **`notice` (code 5)
appears at every hierarchy, including `error` and `fatal`.**

```mermaid
flowchart LR
    subgraph syslog["Standard syslog — threshold"]
        S["message.code ≤ hierarchy.code?"]
        S -->|yes| SA["shown"]
        S -->|no| SB["dropped"]
    end

    subgraph gina["Gina — whitelist per hierarchy"]
        G["hierarchy_array.indexOf(message.code) >= 0?"]
        G -->|yes| GA["shown"]
        G -->|no| GB["dropped"]
    end
```

Comparison at `error` level:

| | emerg | alert | crit | err | **warn** | **notice** | info | debug |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Syslog `error` | ✓ | ✓ | ✓ | ✓ | — | — | — | — |
| Gina `error` | ✓ | ✓ | ✓ | ✓ | — | **✓** | — | — |

At `fatal` level Gina also drops `err` (code 3) while retaining `notice` (code 5) —
something a pure threshold model cannot express.

### The `notice` level

`notice` is not just a severity level — it is a **framework signalling channel**.
The framework itself emits `notice` messages to flag state transitions that child
processes (CLI, workers, other bundles) need to react to, regardless of the verbosity
setting the operator has chosen. Keeping it visible at `error` and `fatal` — levels
where an operator is usually trying to reduce noise — means those signals are never
lost in production.

### Design trade-offs

| | Whitelist arrays (Gina) | Pure threshold (syslog) |
|---|---|---|
| `notice` always visible | ✓ native | requires special-casing |
| Adding a new level | update 6 arrays manually | just assign a code |
| `trace` and `fatal` as hierarchies (no matching level) | ✓ works, no level code needed | would require fake codes |
| Predictability | non-contiguous ranges are surprising | strictly monotone |
| Valid `LOG_LEVEL` values | only the 6 hierarchy keys | every level name works |

---

## Using the logger in your bundle

### Bundle bootstrap

Replace the global `console` once, in `src/<bundle>/index.js`, before anything
else runs:

```js
var lib     = require('gina').lib;
var console = lib.logger;

// Set the log level for this bundle's group.
// The group name is "<bundle>@<project>" by default, derived from process.title.
console.setLevel(process.env.LOG_LEVEL || 'info', process.title);
```

After this point every `console.*` call anywhere in the bundle process uses the
Gina logger.

### In controllers

Controllers receive the logger via the replaced global `console`. Use semantic
levels that match the actual severity of the event:

```js
// controller.content.js
var ContentController = function() {
    var self = this;

    this.home = function(req, res, next) {
        try {
            var data = { title: 'Home' };
            console.info('[HOME] Rendering home page for ' + req.session.user.id);
            self.render(data);
        } catch (err) {
            console.err('[HOME] Render failed:', err.stack);
            self.throwError(res, 500, err);
        }
    };

    this.login = function(req, res, next) {
        var body = req.body;

        if (!body.email || !body.password) {
            console.warning('[AUTH] Login attempt with missing credentials from ' + req.ip);
            return self.throwError(res, 400, 'Missing credentials');
        }

        // ... authenticate ...
        console.info('[AUTH] Login successful for ' + body.email);
        self.renderJSON({ success: true });
    };
};
module.exports = ContentController;
```

Since `0.6.19` you can also pass the `Error` object itself — `console.err('[HOME] Render failed:', err)` — and it renders the way Node's own console does: message, stack, own properties such as `err.code`, and the `cause` chain, whether the error is a direct argument or nested inside a logged object. Passing `err.stack` as a string, as above, works the same as it always has.

### In models and entities

```js
// models/session.js
var SessionModel = function() {

    this.findById = function(sessionId) {
        var e = new EventEmitter();

        db.get(sessionId, function(err, result) {
            if (err) {
                console.err('[SESSION] Lookup failed for id=' + sessionId, err.stack);
                return e.emit('error', err);
            }
            if (!result) {
                console.debug('[SESSION] Cache miss for id=' + sessionId);
            }
            e.emit('complete', null, result);
        });

        return e;
    };

    this.keepAlive = function(bucketName) {
        // Framework signalling — use notice so it appears at any log level
        console.notice('[CONNECTOR] Connection to bucket `' + bucketName + '` is being kept alive');
    };
};
```

### Multi-bundle logging — group isolation

Each bundle runs as a separate process. When you call `console.setLevel('warn', 'api@myproject')`,
only the `api` bundle's output is affected. Other bundles keep their own level:

```js
// In api bundle bootstrap:
console.setLevel('warn', process.title);      // api@myproject → warn and above

// In frontend bundle bootstrap:
console.setLevel('debug', process.title);     // frontend@myproject → everything
```

`gina tail` aggregates all groups into a single stream. Each line is prefixed with
the group name so you can grep by bundle:

```bash
gina tail | grep "api@myproject"
```

---

## Configuring the log level

### Via the CLI (persisted to settings.json)

```bash
gina framework:set --log-level=debug   # show everything
gina framework:set --log-level=info    # default
gina framework:set --log-level=warn    # warnings and above
gina framework:set --log-level=error   # errors, crit, alert, emerg + notice
gina framework:set --log-level=fatal   # only emerg, alert, crit + notice
```

The setting is stored in `~/.gina/<version>/settings.json` under `log_level` and
applies to all bundles on the next start.

### Via the environment

```bash
LOG_LEVEL=debug gina bundle:start api @myapp
```

Set `LOG_LEVEL` before starting the framework or a bundle. The logger reads this
variable at init time. Note that only the six hierarchy values above are valid —
setting `LOG_LEVEL=notice` will fall back to `info` with a printed warning.

### Setting the level in code

Call `console.setLevel()` in the bundle bootstrap to override the global setting
for that specific group:

```js
// Force debug output for this bundle regardless of the global setting
if (process.env.NODE_ENV_IS_DEV === 'true') {
    console.setLevel('debug', process.title);
}
```

---

## Log containers (transports)

Gina calls transports **containers**. Two are built in:

| Container | Flow name | Destination | Always active |
|-----------|-----------|-------------|:---:|
| `default` | `logger#default` | `process.stdout` | ✓ |
| `mq` | `logger#mq` | MQSpeaker → port 8125 → MQListener | ✓ |
| `file` | `logger#file` | Rotating log files on disk, one per bundle | opt-in |

The `mq` container is what powers `gina tail`. Every formatted log line is
broadcast to the MQ listener, which forwards it to any connected tail clients.

For custom container configuration, see [Logger API reference → Containers](/api/logger#containers).

---

## Structured (JSON) logging

By default the `default` container writes the coloured, human-readable line shown
[above](#how-it-works) — ideal for a terminal or `docker logs`. For log
aggregation (Loki, Datadog, CloudWatch, Fluentd) you can opt into **one
machine-parseable JSON object per line** by setting an environment variable on the
bundle process:

- **`GINA_LOG_FORMAT=json`** — emit JSON instead of the coloured text. The default is
  `text`, so interactive output is unchanged unless you opt in. For a bundle started
  through the framework daemon, set it where the
  [daemon starts](#where-to-set-it-under-the-daemon).
- **`GINA_LOG_STDOUT=true`** — the container preset: implies JSON output **and**
  skips the MQ transport (there is no MQ listener inside a container). `gina-container`
  applies it itself when the variable is unset (0.6.30). See
  [Kubernetes &amp; Docker → Stdout logging](/guides/k8s-docker#stdout-logging).

Each line is then a single JSON object:

```json
{"ts":"2026-03-05T17:54:34.000Z","level":"info","bundle":"frontend@myproject","message":"Server listening on port 3100","group":"frontend@myproject","msg":"Server listening on port 3100"}
```

| Field | Meaning |
|-------|---------|
| `ts` | ISO 8601 timestamp |
| `level` | RFC 5424 severity (`debug` … `emerg`) |
| `bundle` | the emitting `bundle@project` |
| `message` | the log message |
| `group`, `msg` | back-compat aliases of `bundle` / `message`, for collectors set up against earlier Gina versions |

Resolution precedence is `GINA_LOG_FORMAT` → `GINA_LOG_STDOUT` (back-compat alias)
→ `text` (default). Both the level methods (`self.info`, `self.debug`, …) and plain
`console.log` honour the mode, so the stream stays uniformly parseable.

### Where to set it under the daemon

A bundle started with `gina bundle:start` gets its variables from the process that
**started the daemon**, not from the command. Set the variable on `gina start`, and every
bundle that daemon starts logs JSON:

```bash
GINA_LOG_FORMAT=json gina start
gina bundle:start api @myproject
```

Set on a later `gina bundle:start`, with the daemon already running, it does not reach the
bundle: restart the daemon with it. Before 0.7.17 the variable had no effect on a bundle
started through the daemon, wherever it was set.

Once the bundle has started, the daemon no longer reads its stdout, so what this changes
there is the [log files](#file-transport-experimental) and the boot lines that `gina bundle:start` prints.
`gina tail` chooses its own format, from the variable on its own process.

### Containers that run a framework daemon

When a container starts a daemon and keeps itself alive with the relay —
`gina start`, then `gina bundle:start`, then `gina tail` in the foreground — the
lines that reach `kubectl logs` are `gina tail`'s: the daemon discards a bundle's
own stdout once the bundle has started, so the MQ relay is the only path a runtime
line has to the collector, and it must stay on. Three consequences:

- Do **not** set `GINA_LOG_STDOUT=true` there — it disables the transport `gina tail`
  reads.
- Set **`GINA_LOG_FORMAT=json` on the `gina tail` process** (the pod's environment
  reaches it). From 0.6.30 `gina tail` renders every relayed line as one JSON object
  with the same `ts`/`level`/`bundle`/`message` keys (plus the `group`/`msg`
  aliases). The relay carries no request context, so `requestId` and `durationMs`
  are not present on relayed lines.
- Expect a bundle's **boot-time lines at `warn` and above in the `bundle:start`
  output**, not in the tail's. The relay keeps no backlog, and in this order
  `gina tail` connects after the bundle has started, so it never receives what the
  bundle logged while it booted. From 0.7.1 `gina bundle:start` prints those lines
  (`warn`, `warning`, `error`, `err`, `crit`, `alert`) before its `started` line,
  and its output reaches `kubectl logs` like the tail's. They keep the bundle's own
  format: text, or JSON when the daemon was started with `GINA_LOG_FORMAT=json`
  (0.7.17). A tail already connected when the bundle starts receives them too, so each
  appears twice.

### Per-request `requestId` and `durationMs`

In JSON mode, every line emitted **during a request** also carries two per-request
fields, so a collector can group all the lines from one request:

| Field | Meaning |
|-------|---------|
| `requestId` | a stable id for the request. An inbound `X-Request-Id` header is honoured when present — so an id forwarded by an upstream proxy or a sibling service flows through for distributed tracing — otherwise Gina generates one. |
| `durationMs` | milliseconds elapsed since the request began, at the moment the line was written |

```json
{"ts":"2026-03-05T17:54:34.120Z","level":"info","bundle":"api@myproject","message":"order created","group":"api@myproject","msg":"order created","requestId":"7f3c2b18-…","durationMs":42}
```

Lines emitted **outside** a request — boot, CLI commands, scheduled jobs — simply omit
both fields. They appear only in JSON mode (the text format has no id column), so they
cost nothing on the default text path.

To propagate an id from your edge proxy, forward an `X-Request-Id` header; Gina
sanitises it (length-capped, restricted character set) and falls back to a generated id
if it is malformed.

---

## Request-entry line

Gina logs a request when it completes: `GET [200] /orders/42`. A request that blocks
the bundle's main thread (a slow body parse, a middleware, an action or a render that
does not yield) writes nothing until it ends, so while it holds the bundle it appears
nowhere in the bundle's log. From 0.7.10 you can turn on a **request-entry line**: one
`info` line written when an application request arrives, before its body is read.

Set `server.logRequestStart` in the bundle's `settings.json`:

```json
{
  "server": {
    "logRequestStart": true
  }
}
```

Only the boolean `true` turns it on, and it is off by default. The setting is read once
when the bundle starts, so turning it on or off takes a bundle restart. See
[`settings.json` → `server`](/reference/settings#server).

The entry line is written before every step that can block the bundle:

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Bundle
    participant L as Bundle log
    C->>B: request
    B->>L: entry line, GET [>] /orders/42 [ req 7f3c2b18-… ]
    B->>B: read and parse the body
    B->>B: routing and middleware
    B->>B: your action and its render
    B->>L: completion line, GET [200] /orders/42
```

So a request that blocks the bundle has already written its entry line, and the log
names it while it still holds the bundle. In text mode the two lines read:

```
[2026 Nov 05 10:40:02] [info   ][api@myproject] GET [>] /orders/42 [ req 7f3c2b18-… ]
[2026 Nov 05 10:40:02] [info   ][api@myproject] GET [200] /orders/42
```

| Part | Meaning |
|------|---------|
| `GET` | the request method |
| `[>]` | marks the request's arrival; the completion line has the status code in its place |
| `/orders/42` | the request's path, without its query string; a control character in it is written as a visible escape (see [Line breaks in a logged value](#line-breaks-in-a-logged-value)) |
| `[ req … ]` | the request's correlation id: an inbound `X-Request-Id`, sanitised as [above](#per-request-requestid-and-durationms), or the id Gina generates when there is none. The response carries the same id in its `X-Request-Id` header |

In JSON mode both lines carry the request's `requestId` and `durationMs`, so a
collector can pair them:

```json
{"ts":"2026-11-05T10:40:02.118Z","level":"info","bundle":"api@myproject","message":"GET [>] /orders/42 [ req 7f3c2b18-… ]","group":"api@myproject","msg":"GET [>] /orders/42 [ req 7f3c2b18-… ]","requestId":"7f3c2b18-…","durationMs":1}
{"ts":"2026-11-05T10:40:02.124Z","level":"info","bundle":"api@myproject","message":"GET [200] /orders/42","group":"api@myproject","msg":"GET [200] /orders/42","requestId":"7f3c2b18-…","durationMs":7}
```

The entry line is an `info` line: a hierarchy that hides `info` (`warn`, `error`,
`fatal`) hides it too, as it hides the completion line (see
[Which messages appear at each hierarchy](#which-messages-appear-at-each-hierarchy)).

### What writes no entry line

The line is written where Gina starts work on an application request. Answers given
before that point write none:

- the framework's own `/_gina/*` endpoints, such as the health check
  (`/_gina/health/check`), `/_gina/info`, `/_gina/cache/stats` and `/_gina/metrics`;
- static files;
- the `503` answers of [maintenance mode](/guides/maintenance-mode);
- on the isaac engine, a page the in-memory [render cache](/guides/caching) serves.
  Its completion line still records the hit:
  `GET [200][gina-cache; hit; ttl=59; detail=memory] /orders`.

A `/_gina/` path that none of the framework's endpoints answers, an unknown one for
instance, goes through routing like any other request: it writes its entry line, then
gets a `404`.


## Stall watchdog

The [request-entry line](#request-entry-line) names a request that blocks the bundle,
provided someone reads the log while the block lasts. A block that does not end is often
ended from outside: the orchestrator's liveness probe gets no answer and the process is
killed. A blocked main thread writes nothing of its own, since every log line goes through
its event loop, so such a stall can leave no trace at all. From 0.7.11 a **stall
watchdog** writes one: a worker thread watches the main thread and, when it stops for too
long, writes a `crit` line itself while the main thread is still blocked, naming where it
is blocked (its call frames, on Node) and the requests in flight.

Set `server.stallWatchdog` in the bundle's `settings.json`:

```json
{
  "server": {
    "stallWatchdog": {
      "enabled": true,
      "threshold": "5s"
    }
  }
}
```

| Key | Type | Default | Meaning |
|-----|------|---------|---------|
| `enabled` | boolean | `false` | Only the boolean `true` turns the watchdog on. A truthy value of another type (the string `"true"`) leaves it off, with a warning at boot. |
| `threshold` | string or number | `"5s"` | How long the main thread may stay silent before a stall is reported: `"5s"`, `"1500ms"`, `"1m"`, or a number of milliseconds. At least `1s`. |
| `inFlight` | integer | `8` | How many requests in flight the line names, the oldest first (1 to 64). |
| `captureFrames` | boolean | `true` | Name the blocked thread's call frames in the line (see [The call frames](#the-call-frames)). Node only: on Bun the line says `frames: none (bun)`. With `false`, the line names no frames and the main thread is never paused. |
| `frames` | integer | `8` | How many call frames the line names, innermost first (1 to 32). A deeper stack ends with `<- …`. |

The block is read once when the bundle starts, so a change takes a bundle restart. On an
enabled block, a key that is not in this table, or a wrong value, stops the boot with a
message naming it, before the bundle listens. See
[`settings.json` → `server`](/reference/settings#server).

### How the watchdog works

```mermaid
sequenceDiagram
    participant M as Main thread
    participant W as Watchdog thread
    participant O as stdout and gina tail
    loop every 250 ms
        M->>W: heartbeat
    end
    M->>W: request in: PUT /orders/42 [ req 7f3c2b18-… ]
    Note over M: blocked (a body parse, an action, a render)
    W->>W: no heartbeat for 5 s
    W->>M: pause, read the call frames, resume (Node)
    W->>O: crit — main thread blocked, frames: …, in flight: PUT /orders/42 …
    Note over M: runs again
    M->>W: heartbeat
    W->>M: the stall is over: 6.1 s
    M->>O: warn — main thread resumed
```

The main thread bumps a heartbeat every 250 ms, and tells the watchdog thread when an
application request arrives (before its body is read, as the request-entry line is
written) and when its response is done. When the heartbeat has not moved for
`threshold`, the watchdog thread reads where the main thread is blocked (on Node, see
[The call frames](#the-call-frames)), then writes one line. This one comes from a bundle
`web` whose action `swBlock` blocks the main thread for 6 s, with `threshold: "2s"` (the
request ids are shortened):

```
[2026 Nov 07 01:27:18] [crit   ][web@myproject] [ STALL ] main thread blocked: no heartbeat for 2.1s — frames: WebContentController.swBlock (src/web/controllers/controller.content.js:21:9) <- _msvDispatchBand (core/router.js:1355:57) <- _dispatchControllerAction (core/router.js:1319:21) <- _idemThenDispatch (core/router.js:1397:21) <- Router.route (core/router.js:1399:17) <- onNextMiddleware (core/server.js:8372:28) <- composeHeadersMiddleware (core/gna.js:2093:45) <- nextMiddleware (core/server.js:8342:9) <- … — in flight 2: PUT /web/sw/put [ req 706305fe-… ] 2.4s, GET /web/sw/block [ req ec3ec774-… ] 2.1s
```

| Part | Meaning |
|------|---------|
| `no heartbeat for 2.1s` | how long the main thread has been silent when the line is written |
| `frames: WebContentController.swBlock (…:21:9) <- …` | where the main thread is blocked: its call frames, innermost first, each called from the next; when they cannot be read, `frames: none (<reason>)` (see [The call frames](#the-call-frames)) |
| `in flight 2` | how many application requests have arrived and not finished; with more than `inFlight`, the line adds `(oldest 8)` and names those |
| `PUT /web/sw/put [ req … ] 2.4s` | one of them: its method, its path, its correlation id (the `X-Request-Id` its answer echoes) and its age |

The requests are those that write a [request-entry line](#what-writes-no-entry-line),
whether that line is on or not; their paths are written the same way, and a backtick
in a path is written `%60`. One line per stall: while the stall lasts, nothing more is
written. When the main thread runs again, it logs a `warn` line with the whole silence:

```
[2026 Nov 07 01:27:22] [warn   ][web@myproject] [ STALL ] main thread resumed: no heartbeat for 6.3s in all
```

### The call frames

On Node, before it writes the line, the watchdog thread reads where the main thread is
blocked. It connects to the main thread's inspector from inside the process (no
`--inspect` flag, and no port is opened), pauses the thread, reads its call frames,
resumes it and disconnects. Each step has one second and the whole capture three; a step
that fails or runs out of time ends the capture with the disconnect, which resumes the
thread.

The line names the top `frames` call frames, innermost first, each called from the next
(`<-`), and ends with `<- …` when the stack is deeper. As in a stack trace, a frame names
its function (`(anonymous)` when it has none), then its file, line and column, counted
from 1. A file of the project is written relative to the project's root, a file of the
framework relative to the framework's directory, and Node's own as Node names them
(`node:internal/timers`).

#### When the line names no frames

When the frames cannot be read, the line says why in their place:

| The line says | Why |
|---------------|-----|
| `frames: none (native-call-or-outside-js)` | The main thread did not answer within a second: it is inside a native call (a synchronous `crypto`, `zlib`, `fs` or child-process call) or otherwise outside JavaScript, and answers only when it runs JavaScript again. It is not paused afterwards, and the line comes a second later than without frames. |
| `frames: none (debugger)` | Another inspector session, a debugger at a breakpoint, already holds the main thread paused. The watchdog neither pauses nor resumes it, and leaves that pause in place. |
| `frames: none (ended)` | The main thread ran again during the capture: the frames read would be those of the code that ran next, not the stall's. |
| `frames: none (bun)` | The bundle runs on Bun, whose inspector cannot be used without opening a debugging port, which the watchdog never does. |
| `frames: none (unavailable)` | The runtime has no inspector to connect to. |
| `frames: none (error:<code>)` | A step of the capture failed with that error. |

With `captureFrames: false`, the line names no frames and the main thread is never paused.

### Where the line goes

The logger runs on the blocked thread, so the watchdog thread writes its line itself:

- to the process's **stdout**. Under [`gina-container`](/guides/k8s-docker#gina-container--foreground-bundle-launcher)
  that is the container's log, which the orchestrator keeps after it ends the process;
- to the **log relay `gina tail` reads**, when the bundle runs under the framework daemon
  (`gina bundle:start`): the watchdog thread opens its own connection to it.

It never writes to stderr, and the [file transport](#file-transport-experimental), which
only the logger writes, does not get it. The `warn` line, written by the logger once the
main thread runs again, reaches every transport.

In JSON mode the line is one JSON object at `crit`, with a `stall` object (here with
`"frames": 2`):

```json
{"ts":"2026-11-07T00:27:01.969Z","level":"crit","bundle":"web@myproject","message":"[ STALL ] main thread blocked: no heartbeat for 2.0s — frames: WebContentController.swBlock (src/web/controllers/controller.content.js:21:9) <- _msvDispatchBand (core/router.js:1355:57) <- … — in flight 2: PUT /web/sw/put [ req ebdb2693-… ] 2.3s, GET /web/sw/block [ req 149b9620-… ] 2.0s","group":"web@myproject","msg":"[ STALL ] main thread blocked: no heartbeat for 2.0s — frames: WebContentController.swBlock (src/web/controllers/controller.content.js:21:9) <- _msvDispatchBand (core/router.js:1355:57) <- … — in flight 2: PUT /web/sw/put [ req ebdb2693-… ] 2.3s, GET /web/sw/block [ req 149b9620-… ] 2.0s","stall":{"ms":2007,"runtime":"node","captured":true,"frames":[{"fn":"WebContentController.swBlock","file":"src/web/controllers/controller.content.js","line":21,"col":9},{"fn":"_msvDispatchBand","file":"core/router.js","line":1355,"col":57}],"inFlight":[{"id":"ebdb2693-…","method":"PUT","path":"/web/sw/put","ms":2281},{"id":"149b9620-…","method":"GET","path":"/web/sw/block","ms":1987}]}}
```

It has no `requestId` or `durationMs`: the stall is not one request's. `stall.frames`
holds the call frames as objects (`fn`, `file`, `line`, `col`), with `stall.captured`
`true`; when none were read, `captured` is `false`, `frames` is empty, and `message` says
why. The line is masked with the bundle's [log redaction rules](#redacting-credentials-from-logs),
including rules set after the bundle started.

With [Prometheus metrics](/guides/observability#main-thread-stalls) enabled, each stall is also
counted when the main thread runs again: `gina_main_thread_stalls_total` and
`gina_main_thread_stall_seconds`.

### What it costs, and what it cannot see

Turned on, the watchdog costs one thread (about 13 MB of memory on Node, 7 MB on Bun) and
under a microsecond per application request on Node; turned off, one test per request. It
works on Node and Bun; the call frames are Node only. Reading them takes the blocked
thread 18 to 61 ms once per stall (measured on a JavaScript block), with no lasting
slowdown after it.

- A process that is stopped or asleep as a whole (`SIGSTOP`, a laptop's sleep) is not a
  stall: the watchdog thread stops with it, and starts counting again when it runs again.
  For the same reason, a host so loaded that the watchdog thread itself does not run for
  `threshold` gets no line.
- A main thread paused at a debugger breakpoint is a stall: the line says
  `frames: none (debugger)`, and the watchdog leaves the debugger's pause alone. Leave the
  watchdog off while you debug.
- In development, the framework reloads its code on every request, which can take
  hundreds of milliseconds: keep `threshold` at a few seconds.

---

## Line breaks in a logged value

A log is only useful when one message is one record. In the text format a line
feed inside a logged value starts a new physical line, and a value that came
from a request can be shaped so that the new line reads like a genuine record
(log injection, CWE-117). From 0.7.4 the logger and the framework's own lines
write such a value on the line it belongs to.

How each kind of argument is written in the text format:

```mermaid
flowchart TD
    A["console.info(a, b, ...)"] --> B{"argument"}
    B -->|"a string"| S["written as it is"]
    B -->|"an object or an array"| O["one line: control characters<br/>shown as visible escapes"]
    B -->|"an Error"| E["message, stack and cause chain<br/>on several lines"]
```

| Argument | How it is written |
|----------|-------------------|
| A string | As it is, a carriage return being written as a line feed. A real line feed in it starts a new line, as with Node's own console. The two written characters backslash + `n` stay two characters: up to 0.7.3 they were turned into a real line feed. |
| An object or an array | On one line. Its keys and its string values, nested arrays included, are written with their control characters as visible escapes. |
| An `Error` | Its message, its stack and its `cause` chain, on several lines, whether it is a direct argument or held by a logged object. |

The visible escapes are `\n`, `\r` and `\t` for a line feed, a carriage return
and a tab, and `\uXXXX` for the other control characters (U+0000 to U+001F,
U+007F to U+009F) and for the two Unicode line separators (U+2028, U+2029).
A character outside that set is never changed.

### Logging a value that came from a request

Pass the value inside an object you build, or escape it yourself:

```js
// one line: a line feed in the value is written as the two characters backslash + n
console.info('[SEARCH] query', { value: req.get.q });

// the same guarantee with a string you build
console.info('[SEARCH] query ' + JSON.stringify(req.get.q));

// not this: a line feed in the value starts a new line of the log
console.info('[SEARCH] query ' + req.get.q);
```

Build the object yourself and log the fields you need, rather than logging an
object the client shaped (`req.body`, `req.get`): its keys are the client's text
as well.

Up to 0.7.3 such an object could also make the log call throw: a key named
`count`, or a null-prototype object such as the result of `querystring.parse()`.
From 0.7.4 it is written like any other object; the advice above still stands.

### What the framework's own lines do

The lines Gina writes with a value taken from the request use the same visible
escapes: the multipart upload messages, the request-body parse warnings, the
validator warnings, the route placeholder warning, the template file name
lines, and the error line written for every error response.

An error line keeps a real line break only before a stack frame or a
`caused by:` line; any other line break in the error's detail is written as
`\n`. A 404 therefore logs on two lines, not three:

```text
[2026 Oct 09 22:39:54] [error  ][frontend@myproject] [ BUNDLE ][ frontend ][ ref 1EF5B9 ][ req 2a43360f ] GET [ 404 ] /nope
Page not found: \n/nope
```

### What is not escaped

- **A real line feed in a string you log** still starts a new line. Log the value
  inside an object, or `JSON.stringify` it, as above.
- **The message of an `Error` you log** is written as it is. An error whose
  message quotes a request value carries that value's line breaks.
- **A line shaped like a stack frame** (whitespace, `at`, then any text) keeps its
  line break on an error line, because a stack passed by your code is logged
  whole and a crafted frame line cannot be told from a real one.

When a collector parses the stream, use [structured (JSON) logging](#structured-json-logging):
one message is always one line there, whatever its content.

---

## Redacting credentials from logs

The access line logs the request URL as received — `GET [200] /reset?token=…` —
and so do the error pages, the render delegates and the CSRF filter. A credential
that travels in a URL (a password-reset link, a signed download link, a one-time
invite) would therefore reach stdout in plaintext. Gina redacts it **before the
message is rendered**, at the single point every log message passes through, so
the masked line is what stdout, `gina tail`, the file transport and the Inspector
all receive — in text and JSON mode alike.

A redirect is logged by a line of its own, such as `GET [303] /target`, written once
`self.redirect()` has sent its answer. From 0.7.16 that line holds the target without
its query string and fragment: a target on another site (an identity provider's
authorize URL, a storage provider's signed URL) carries values meant for that site,
such as `state`, `login_hint` or a signature, that no list of names can all cover.
The full target is logged at `debug`, through the same rules, and the `Location`
header is unchanged; for a target on the same site, the access line of the request
that follows logs its query again.

Redaction is **on by default** and configured per bundle in `settings.json`:

```json
{
  "log": {
    "redact": {
      "enabled":  true,
      "defaults": true,
      "secrets":  true,
      "patterns": []
    }
  }
}
```

Two rule sources compose:

- **`defaults`** — the built-in pattern set: JSON Web Tokens; URL userinfo passwords
  (`https://user:PASSWORD@host` keeps the user; from 0.7.17 also `redis://:PASSWORD@host`); `Bearer` / `Basic` credentials;
  named credential query keys — `token`, `access_token`, `refresh_token`, `id_token`,
  `api_key`, `secret`, `client_secret`, `password`, `passwd`, `pwd`, `passcode`, `auth`,
  `authorization`, `signature`, `sig`, `otp`, `session_token`, and from 0.7.16 the
  signature of an S3 or GCS signed URL (`X-Amz-Signature`, `X-Goog-Signature`) — with
  the key kept and the value masked; and api-key style headers (`x-api-key`,
  `x-auth-token`, …).
  Generic keys such as `code`, `key` or `session` are left alone, so
  `?code=FR&sort=name` logs unchanged.
- **`secrets`** — every value the [secrets resolver](/guides/secrets) substituted for a
  `${secret:KEY}` placeholder in this bundle's configs is masked verbatim wherever it
  appears, so a connection string or a connector error does not print a password.
  The end of this section says how far that reaches, and what it does not cover.
  Values shorter than 8 characters are skipped (a boot warning names the config path).

```text
GET [200] /reset?token=[REDACTED]
proxy target https://svc:[REDACTED]@internal.host:8443/v1
[ ref 5f2a… ][ req 12 ] GET [ 404 ] /invite?otp=[REDACTED]
Error: route not found for /invite?otp=[REDACTED]
```

The last example is the 404 error line: the URL appears twice in one record —
once in the prefix and once inside the error's own message — and both copies are
masked, because the rules run over the whole message, not over the URL field alone.

The rules also read through the [visible escapes](#line-breaks-in-a-logged-value)
a logged value is written with. A message that holds one is read twice, as
written and with each escape read as the character it stands for, and whatever
either reading finds is masked: a credential right after an escaped line break
(a `password=` line of a multi-line value, a multi-line key resolved from a
`${secret:KEY}` placeholder) is masked, and so is a credential that itself holds a written
backslash + `n`. The escape stays as written; nothing decoded is put back in
the log.

```text
{"env": "A=1\npassword=[REDACTED]"}
```

The same holds for the quotes of a string value. Inside a logged object,
`console.info` and the other level methods write a double quote as `\"` and a
single quote as `\'`, and `console.log` renders an object with
`JSON.stringify`, which writes a double quote as `\"`. Both escapes are read
back too, so a resolved secret that holds a quote is masked inside a logged
object, and through `console.log` in an object or an array.

```text
{"dsn": "[REDACTED]"}
```

A resolved secret is followed further than that. Three more writers change a
value before the redaction reads the message: `JSON.stringify` — an object, an
array or a key logged through `console.log`, or a JSON string you build and
then log — and `util.inspect` — an `Error`, at any level or through
`console.log` — escape the backslash itself and write a control character or a
lone surrogate in their own way; `util.inspect` also splits a long multi-line
value after each line feed and indents the message of a nested `Error`; and a
level method writes a carriage return in a plain string as a line feed. From
0.7.4 the secret values are read through all of it: each layer of escaping is
read back, up to three layers, because a value can be rendered more than once
(an `Error` held by a logged object, a JSON string held by an object or by an
`Error`), and a secret's line breaks match the layout those writers give them.
So a multi-line key, or a password holding a backslash, is masked whichever of
these wrote it:

```text
{"key": "[REDACTED]"}
Error: connect failed
    at connect (/srv/app/models/db.js:12:11) {
  options: { host: 'db.internal', password: '[REDACTED]' }
}
```

What is not masked:

- **A value that is not written as its own characters** — the bytes of a
  `Buffer`, base64, URL-encoding, the escapes of a serialiser other than
  `JSON.stringify` and `util.inspect`.
- **A value under more than three layers of escaping.**
- **A secret inside a longer string of more than 10,000 characters that an
  `Error` holds.** Node cuts such a string at 10,000 characters. When the secret
  is the whole string, the head Node keeps is masked; when it sits further
  inside, the part before the cut can be printed.

### Adding your own patterns

A bare long-hex path segment is **deliberately not** a default: a content-address
key served from [storage](/guides/storage) and an opaque 64-character bearer
credential are the same shape, so no default can tell them apart. If your
credentials look like that, add one pattern:

```json
{
  "log": {
    "redact": {
      "patterns": [
        "(?<![0-9a-f])[0-9a-f]{64}(?![0-9a-f])",
        { "pattern": "(invite=)[^&\\s]+", "flags": "gi", "replacement": "$1[REDACTED]", "name": "invites" }
      ]
    }
  }
}
```

A string entry is a regex source whose whole match becomes `[REDACTED]`; the object
form lets you keep a capture group (`$1`) and pick the flags — `g` is always added,
otherwise only the first credential on a line would be masked. A pattern that does
not compile, or that matches the empty string, **refuses the boot**: a rule dropped
silently would be a leak. The backtracking behaviour of your own patterns is yours
to check: try each one on a long run of a repeated short text, such as `a.a.a.`, as long
as the longest URL your proxy accepts. Every built-in rule is linear from 0.7.17, and
costs about a microsecond on an ordinary line; up to 0.7.16 the URL password rule was
not (see the [migration notes](/migration)).

To switch redaction off for a bundle, set `"enabled": false`; to keep only your own
rules, set `"defaults": false`. When several bundles share one process, the effective
rule set is the union of every bundle's block — one bundle enabling redaction is
enough for the whole process to redact.

:::note What it does not cover
Redaction applies to what the **logger** writes. Data the Inspector captures for its
own panels (request payloads, query parameters) has its own, dev-only
[`inspector.redact`](/guides/inspector) rules.
:::

---

## Following logs in real time

```bash
gina tail
```

`gina tail` is an alias for `gina framework:tail`. It connects to the MQ listener
on port `8125` and streams formatted output from all running bundles to your terminal.

The listener keeps no backlog: `gina tail` receives what bundles log after it has
connected, and nothing from before. To see everything a bundle logs while it starts,
start the tail first, as in the [development workflow](#typical-development-workflow)
below. From 0.7.1 `gina bundle:start` also prints the lines a bundle logs at `warn`
and above while it starts, so a boot warning reaches you even when your tail
connects later.

### `--follow` — stay connected across restarts

Without `--follow`, `gina tail` exits as soon as the MQ stream ends (e.g. when a
bundle stops). With `--follow`, the tail process re-connects automatically and keeps
streaming even if bundles restart:

```bash
gina tail --follow
```

This is the recommended mode during development — it survives `gina bundle:restart`
and framework restarts without any manual intervention.

With `--follow`, `gina tail` also restarts a bundle that goes down on an abort or
an out-of-memory error: it re-runs the start command saved at that bundle's last
`gina bundle:start` or `gina bundle:restart`. The command is saved in
`~/.gina/run/<bundle>@<project>.argv` (under `$GINA_HOMEDIR/run/` when you set
`GINA_HOMEDIR`), a file written with mode `0600`, and it is re-run only when that
file is a regular file you own that group and other cannot write — otherwise
`gina tail` logs a `[getBundleStartingArgv] refusing …` warning and leaves the
bundle down. Up to 0.6.33 the file lived in the system tmp directory: after
upgrading, restart `gina tail --follow` and start each bundle once so its file is
written in the new place.

### Filtering output

Pipe `gina tail` through `grep` to focus on a specific bundle:

```bash
# Only show api bundle output
gina tail --follow | grep "api@myproject"

# Only show warnings and above from any bundle
gina tail --follow | grep -E "\[(emerg|alert|crit|error|err|warn|warning) *\]"

# Exclude debug lines, keep everything else
gina tail --follow | grep -v "\[debug"

# Watch a specific controller action across all bundles
gina tail --follow | grep "\[HOME\]"
```

The level name is padded to a fixed width (`[warn   ]`, `[emerg  ]`), and a line
shows the name its logging call used: `warn` or `warning`, `error` or `err`. The
warnings-and-above pattern therefore allows both spellings and the padding.

### Typical development workflow

One terminal window for logs, another for commands:

```bash
# Terminal 1 — persistent log stream
gina tail --follow

# Terminal 2 — start, restart, build as needed
gina bundle:start frontend @myproject
gina bundle:restart api @myproject
```

---

## Log storage

By default, Gina does **not** persist logs to disk. Logs are event-driven and
printed to `process.stdout`. You can capture them at the OS level:

### Development — `gina tail`

Best for development. One terminal window shows all bundles and the framework.

### Production — capture `gina tail`, or the container's stdout

`gina bundle:start` returns once the bundle is up. Its output holds the start
banner and, from 0.7.1, the lines the bundle logged at `warn` and above while it
started, not the bundle's logs, so redirecting it does not capture them. Two ways
to keep them:

- Under a framework daemon, redirect `gina tail --follow`, started **before** the
  bundles, since it receives only what they log after it connects. Let it connect
  before you start them: it logs `[MQTail] Connected …` once it has.

  ```bash
  gina tail --follow >> /var/log/myapp/gina.log 2>&1 &
  gina bundle:start api @myapp
  ```

- In a container, start the bundle with `gina-container`: it runs the bundle in
  the foreground and writes the bundle's own lines to its stdout. See
  [Kubernetes &amp; Docker → Stdout logging](/guides/k8s-docker#stdout-logging).

Pair a redirected file with [logrotate](https://linux.die.net/man/8/logrotate),
using `copytruncate` since `gina tail` keeps the file open, or use the file
transport below, which rotates on its own.

### File transport (experimental)

Enable the built-in file container by adding `"file"` to the `flows` array in
`~/.gina/user/extensions/logger/default/config.json`, then restart:

```bash
gina restart
```

Each log group is written to its own file, `<logdir>/<bundle>@<project>.log`,
so exactly one process writes one file. Lines whose group is not a bundle — the
CLI's own output and the daemon's — are not filed; they still go to stdout.

The container is **in-process**: it consumes the same event the stdout container
consumes and writes the lines that process logged, so it opens no socket and
needs no framework daemon. It works under `gina-container` and inside a container
as well as under a daemon.

:::tip Containers still prefer stdout
Even though the file sink works in a container, logging to stdout and letting the
platform rotate is what Kubernetes and Docker already do, and it is the
[twelve-factor](https://12factor.net/logs) answer. Reach for the file transport
when you want a bundle's log on the host's own disk.
:::

Records are written without the terminal colour codes, and `GINA_LOG_FORMAT=json`
is honoured, so the file is as parseable as stdout is.

### Rotation

Rotation is **on by default** at 10MB with 5 files kept — the same shape as the
kubelet's own `containerLogMaxSize` / `containerLogMaxFiles`. Configure it in
`~/.gina/user/extensions/logger/file/config.json`:

```json
{
    "rotate": {
        "enabled": true,
        "when": "daily",
        "size": "10MB",
        "count": 5,
        "maxAge": "30d"
    }
}
```

| Key | Default | Meaning |
| --- | --- | --- |
| `enabled` | `true` | Set `false` to append without bound. |
| `when` | `"daily"` | Rotate at the day boundary. `null` disables the time trigger. |
| `size` | `"10MB"` | Rotate once the file would exceed this. A **unit is required** — `"10"` is refused, never read as bytes. `null` disables the size trigger. |
| `count` | `5` | Rotated files kept, as `<name>.log.1` … `.log.N`. |
| `maxAge` | `null` | Also delete rotated files older than this, e.g. `"30d"`. |

The live file is **renamed and reopened**, never copied and truncated, so no line
is lost while rotating.

An invalid value disables rotation and says so loudly — through the log flows,
so the message reaches stdout and `gina tail` alike. It never falls back to a
default, because a rotation policy that quietly did something other than what was
written is how a disk fills up. Logging itself continues either way.

Two bounds worth knowing. Bytes still queued when a process exits can be lost:
flushing is asynchronous, and making every write synchronous would let a full
disk block the request loop. And if the file stops draining, the sink drops lines
past a 4MB buffer rather than growing without bound, warning once per outage —
the same posture the MQ transport takes.

---

## See also

- [Logger API reference](/api/logger) — method signatures, `console.setLevel()` parameters, and container configuration
