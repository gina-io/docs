---
title: Controllers
sidebar_label: Controllers
sidebar_position: 1.5
description: How controllers work in Gina, the Node.js MVC framework — action methods, response rendering, request data, namespace controllers, and the per-request instance lifecycle.
level: beginner
prereqs:
  - '[Projects and bundles](/concepts/projects-and-bundles)'
  - '[routing.json basics](/guides/routing)'
---

# Controllers

A controller is where request handling logic lives in a Gina bundle. It receives the matched route, reads request data, calls queries or services, and terminates the request with a render or response method. Every incoming HTTP request gets its own controller instance, so action methods can safely use local variables without worrying about concurrent request interference.

---

## How it works

After route matching and the middleware chain, the framework calls the controller method
named by `param.control` in `routing.json`.

```mermaid
flowchart LR
    A["Route matched"] --> B["Middleware chain"]
    B --> C["Controller action<br/>this.methodName(req, res, next)"]
    C --> D["self.render()<br/>self.renderJSON()<br/>self.renderStream()<br/>self.redirect()<br/>self.throwError()"]
```

Every action must call exactly one terminal method. If an action returns without calling
any of them, the request hangs.

:::tip A JSON route without a controller
A JSON route that needs no route middleware, template or gate can skip the controller
build altogether: see [Fast lane](/guides/fast-lane).
:::

---

## Controller files

The default controller for a bundle lives at `src/<bundle>/controllers/controller.js`.

```js
// src/frontend/controllers/controller.js

var FrontendController = function() {
  var self = this;

  this.home = function(req, res, next) {
    self.render({ title: 'Home' });
  };

  this.status = function(req, res, next) {
    self.renderJSON({ status: 200, ok: true });
  };
};

module.exports = FrontendController;
```

The route that calls `this.home` looks like this in `routing.json`:

```json
{
  "home": {
    "url": "/",
    "param": { "control": "home" }
  }
}
```

---

## Per-request instances — no shared state on `this`

Each incoming request gets a **fresh controller instance** created via the framework's `inherits()` mechanism. Even so, you should not store per-request data on `this` in the constructor — keep state local to the action function for clarity and safety:

```js
// WRONG — constructor-level state is unclear and error-prone
var FrontendController = function() {
  this.currentUser = null;

  this.profile = function(req, res, next) {
    this.currentUser = req.session.user;  // works, but obscures intent — use a local variable instead
    self.render({ user: this.currentUser });
  };
};
```

```js
// CORRECT — keep data local to the action function
var FrontendController = function() {
  var self = this;

  this.profile = function(req, res, next) {
    var user = req.session.user;  // local to this invocation only
    self.render({ user: user });
  };
};
```

`req`, `res`, and `next` are re-injected on every request. Any state you need for the
duration of a request should live in local variables inside the action function.

`var self = this;` at the top of the constructor is the standard pattern — `this`
loses binding inside callbacks and async functions, so `self` is used throughout.

---

## Response methods

Every action must terminate with exactly one of these.

### `self.render(data)`

Renders an HTML template using [Swig](/templating/swig). The template is resolved from the route's `param.file`
value (defaults to the rule name). Data is merged with environment and routing metadata before
being passed to the template. The object you pass is read, never written: each render works on a
copy, so the same object can be passed on every request. Finish building it before the call.

```js
this.home = function(req, res, next) {
  self.render({
      title   : 'Home'
    , message : 'Hello, World!'
  });
};
```

Template variables are accessed with `{{ title }}`, `{{ message }}`, etc. See
[Views and templates](./views) for the full template guide.

:::note Error interception
If `data.status` is non-2xx **and** `data.error` is defined, `render()` does not execute the
template — it intercepts the call and routes to `throwError()` instead, showing the configured
error page. This means you can pass an upstream error object directly to `render()` and the
framework will display the error page automatically:

```js
self.query(opt, function(err, data) {
  if (err) {
    // err has { status, error, message } — render() intercepts and shows the error page
    return self.render(err);
  }
  self.render(data);
});
```

The actual error reason is logged at the point of interception. If you need to handle the
error in the action instead (degraded mode, fallback data), pass a 2xx-compatible data object
to `render()`, or call `self.throwError(err)` explicitly.
:::

### `self.renderJSON(data)`

Sends a JSON response. The object is serialised automatically.

```js
this.apiStatus = function(req, res, next) {
  self.renderJSON({ status: 200, ok: true });
};
```

If `data` carries a `status` key naming a valid non-200 HTTP code, the response is served
with that code — the `status` key stays in the body, so client-side JavaScript can still
read it after checking `res.ok`:

```js
self.renderJSON({ status: 404, error: 'Not found' });  // HTTP 404
```

An `errno` key on its own does not set the response code — always pass `status` when you
want a non-200 response.

### `self.renderTEXT(content)`

Sends a plain-text response.

```js
this.healthcheck = function(req, res, next) {
  self.renderTEXT('OK');
};
```

### `self.renderStream(asyncIterable, contentType)`

Streams an `AsyncIterable` as a chunked HTTP response without buffering. Required for
LLM token streaming, SSE endpoints, and any response where the full body is not known
upfront.

| Argument | Type | Default | Description |
|---|---|---|---|
| `asyncIterable` | `AsyncIterable` | required | Yields `string` or `Buffer` chunks |
| `contentType` | `string` | `text/event-stream` | Response `Content-Type` |

**Content-type determines framing:**
- `text/event-stream` — each yielded chunk is wrapped as `data: {chunk}\n\n` (SSE)
- any other type — raw chunks are written in sequence

The `asyncIterable` should yield plain strings or Buffers. Object values are coerced
via `String()`. The caller controls what each chunk contains — typically a token or
a line of text.

```mermaid
sequenceDiagram
    participant C as Controller action
    participant R as renderStream
    participant AI as AI SDK
    participant Cl as HTTP client

    C->>R: renderStream(tokens(), 'text/event-stream')
    R->>Cl: respond(200, content-type: text/event-stream)
    loop each token
        AI-->>C: yield delta.text
        C-->>R: yield token
        R->>Cl: write("data: token\n\n")
    end
    R->>Cl: end()
```

**SSE — LLM token streaming (Anthropic):**

```js
this.chat = async function(req, res, next) {
    var self = this;
    var ai   = getModel('claude');

    async function* tokens() {
        var stream = ai.client.messages.stream({
            model      : ai.model
          , max_tokens : 1024
          , messages   : [{ role: 'user', content: req.post.message }]
        });
        for await (var event of stream) {
            if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
                yield event.delta.text;
            }
        }
    }

    self.renderStream(tokens());
};
```

**SSE — LLM token streaming (OpenAI-compatible, e.g. DeepSeek, Ollama):**

```js
this.chat = async function(req, res, next) {
    var self = this;
    var ai   = getModel('deepseek');

    async function* tokens() {
        var stream = await ai.client.chat.completions.create({
            model    : ai.model
          , messages : [{ role: 'user', content: req.post.message }]
          , stream   : true
        });
        for await (var chunk of stream) {
            var text = chunk.choices[0].delta.content;
            if (text) yield text;
        }
    }

    self.renderStream(tokens());
};
```

**Chunked JSON (NDJSON):**

```js
this.export = async function(req, res, next) {
    var self = this;

    async function* rows() {
        var cursor = await db.myEntity.streamAll();
        for await (var row of cursor) {
            yield JSON.stringify(row) + '\n';
        }
    }

    self.renderStream(rows(), 'application/x-ndjson');
};
```

**Notes:**
- `renderStream` is fire-and-forget. Do not `await` it — the stream runs in the
  background while the async IIFE manages the connection lifetime.
- Upstream response headers set before `renderStream` is called (CORS, cookies, etc.)
  are automatically preserved in the initial headers frame.
- HTTP/2: uses `stream.respond()` + `stream.write()` + `stream.end()`.
- HTTP/1.1: uses automatic chunked transfer-encoding via `response.write()`.
- `x-accel-buffering: no` is set automatically for `text/event-stream` responses to
  disable nginx proxy buffering.

### `self.renderXML(xmlContent, contentType)`

Sends a pre-serialised XML document. The outbound counterpart to
[XML request bodies](#xml-request-bodies): gina builds no XML any more than it
parses any, so you serialise with the library of your choice and this method
handles the wire — content type, charset, HEAD, and the HTTP/2 vs HTTP/1.1 split.

```js
this.acknowledge = function(req, res, next) {
    var self = this;
    var ack  = myXmlBuilder.build({ msgId: 'MSG-001' });

    self.renderXML(ack);
    // content-type: application/xml; charset=utf-8
};
```

The second argument sets the content type when `application/xml` is not what you
want — the `+xml` suffix family, typically:

```js
this.feed = function(req, res, next) {
    this.renderXML(myFeedBuilder.toXml(), 'application/atom+xml');
};

this.soap = function(req, res, next) {
    this.renderXML(envelope, 'application/soap+xml');
};
```

- **Default content type is `application/xml`**, with the charset taken from your
  bundle's `encoding`. [RFC 7303](https://www.rfc-editor.org/rfc/rfc7303) §4.1
  recommends it over `text/xml`.
- **The status code comes from the response, not the payload.** Unlike
  `renderJSON`, an XML string carries no `{ status }` envelope, so set
  `res.statusCode` before rendering, or answer errors with
  [`self.throwError()`](#selfthrowerrorres-code-err).
- A non-string is coerced with `toString()`; `null` / `undefined` send an empty body.
- No XML declaration is added for you — a framework-emitted `encoding=` could
  contradict the charset you chose, so the document stays exactly as you built it.
- HEAD requests receive the headers, including a byte-accurate `content-length`,
  with no body. Upstream response headers are preserved on HTTP/2, and opt-in
  HTTP/2 trailers registered with `self.sendTrailers(fields)` work as for every
  other delegate.
- A route using [idempotency keys](/guides/idempotency) records its response
  envelope here too, so a retried mutation replays rather than re-executing.

### `self.renderWithoutLayout(data)`

Same as `self.render()` but skips the layout wrapper. Useful for rendering partial HTML
fragments (AJAX responses, popins).

```js
this.partialNav = function(req, res, next) {
  self.renderWithoutLayout({ items: navItems });
};
```

### `self.downloadFromLocal(filename)` {#selfdownloadfromlocalfilename}

Streams a file from the local filesystem to the client as an attachment. The
`content-type` is derived from the file's extension, and the `content-disposition`
header carries the file's basename as an RFC 6266 quoted-string. A name made only of
printable ASCII characters and tabs keeps this plain form. Any other name, such as one
with an accented letter like `é` or a character above U+00FF, also gets an RFC 8187
`filename*=UTF-8''…` parameter, which browsers prefer, after an all-ASCII `filename`
fallback for clients that read only `filename`: accents are dropped, and any other
character outside printable ASCII reads `?`. So `résumé.pdf` is sent as
`filename="resume.pdf"; filename*=UTF-8''r%C3%A9sum%C3%A9.pdf`, and an accent typed as
a separate combining mark gives the same header. Up to 0.7.10 a Latin-1 character
(U+0080 to U+00FF) went out as a raw byte in `filename`, and Chromium 156 and WebKit
27.2 saved the file with `�` (U+FFFD) in its place; before 0.7.8 a name with a
character above U+00FF was answered with a `500` on HTTP/1.1.

```js
this.export = function(req, res, next) {
  var file = '/var/exports/report-' + req.params.id + '.pdf';
  self.downloadFromLocal(file);
};
```

### `self.downloadFromURL(url, options, cb)` {#selfdownloadfromurlurl-options-cb}

Fetches an `http` or `https` resource and streams it to the client. The url must end
in a filename with an extension, since that is what names the download. By default the
response is an attachment, with the filename as an RFC 6266 quoted-string, plus a
`filename*` parameter for a name with any character other than printable ASCII or a tab,
as for [`downloadFromLocal()`](#selfdownloadfromlocalfilename); pass
`{ contentDisposition: 'inline' }` to let the browser display it instead.

```js
this.logo = function(req, res, next) {
  self.downloadFromURL('https://example.com/brand/logo.png');
};
```

To save the download under another name, pass that name as `options.file`. It replaces the
url's name, so it must also end in an extension made of ASCII letters, digits or `_` (`.pdf`,
not `.été`): the extension gives the `content-type`, from gina's `mime.types`.

```js
this.invoice = function(req, res, next) {
  self.downloadFromURL('https://files.example.com/2026/proof.pdf', {
    file: 'invoice-' + req.params.id + '.pdf'
  });
};
```

A url that names no port goes to its scheme's port, 443 for `https` and 80 for `http`;
`options.port` sets one for a url that names none, and a port in the url wins. When the url's
host is that of a bundle named in `app.json`'s [`proxy`](/reference/app#proxy) and the url names
another port, the request goes to that bundle's port. Up to 0.7.10 an `https` url without a port
went to port 80, and that override put the port in place of the host: both answered a `500`.

The host and the port are read from the url's authority, what follows `scheme://` up to the
first `/`, `?` or `#`, so a `:<digits>` later in the path or the query is not a port. An IPv6
literal is written in brackets (`https://[::1]:8443/report.pdf`). Credentials do not go in the
url: pass them in `options.auth` (`'user:password'`). Up to 0.7.10 a `:<digits>/` anywhere in
the url set the port, and a `user:password@` or an IPv6 literal broke the host.

The method reads the `options` object without changing it: it works on a copy of the object
and of its `headers`, so one object can serve every call, such as an options object kept at
module level. Up to 0.7.10 it wrote its defaults, the formatted `Content-Disposition` and the
forwarded headers into that object, so a second call given the same object went out under the
first one's filename and request id.

The method answers a `500` through `throwError()`, and makes no request, when `options` is
neither an object nor `null` (a string or a number, say), the url is not a string, its scheme
is not `http` or `https`, it carries credentials before its host (`user:password@`, or `user@`
alone), it does not end in a filename, that filename or `options.file` has no such extension,
the extension is not in `mime.types`, or `options.file` is not a string.
Up to 0.7.10, such an `options`, a url that was not a string, a scheme such as `httpfoo`, or
an `options.file` without such an extension made the method's promise reject instead, and the
request got no response.

### `self.redirect(url, ignoreWebRoot)`

Redirects the client. Accepts a path, a full URL, a route name, or a cross-bundle route:

```js
self.redirect('/dashboard');             // relative path — webroot is prepended automatically
self.redirect('https://example.com');    // external URL
self.redirect('home');                   // route name in the current bundle
self.redirect('settings@account');       // route in another bundle
self.redirect('/admin', true);           // ignoreWebRoot — skips webroot prefix
```

A route name is resolved as [`lib.routing.getRoute()`](/guides/routing#reverse-routing--libroutinggetroute)
resolves it: without `@<bundle>` it names a route of the current bundle, and it is matched in
lowercase, as gina keys every route. A name that matches no route answers `404`.

Default status code is `301`. When the route that dispatched the action declares `param.code`
(`301`, `302`, `303`, `307` or `308`), `self.redirect(url)`, `self.redirect('<route>')` and
`self.redirect('<route>@<bundle>')` answer with it; see [Redirect routes](/guides/routing#redirect-routes).

:::note Redirects and browser caching
In the `dev` environment, and on any request the framework classifies as reverse-proxied, redirects are emitted with `Cache-Control: no-cache, no-store, must-revalidate` (plus `Pragma` and `Expires`) so browsers never cache them — this covers both full-page (`30x`) redirects and redirects returned to an AJAX or popin request (the `isXhrRedirect` JSON payload). A proxied redirect's target host is derived from the proxy context, and a browser-cached `301` would pin that value permanently — a stale copy would keep replaying from the client cache even after the server-side target changes. On direct (non-proxied) production requests, redirects are emitted without cache directives, so a `301` keeps its usual cacheable semantics.

Because `self.redirect()` defaults to a cacheable `301`, a client that received a redirect **before** you deployed a change can keep replaying the old one from cache — so verify redirect changes from a fresh profile or a private window, and expect "still broken" reports from clients that cached the previous response.
:::

#### Carrying request data across the redirect {#redirect-data-carry}

When the redirecting request holds params, they cross the redirect and land in `req.get`
on the next routed GET — you read them from the target action as if they had been query
params all along:

```js
// POST /invoices/create — validation failed, bounce back to the form
this.create = function(req, res) {
  if (!req.post.reference) {
    req.post.error = 'A reference is required';
    return self.redirect('form');        // req.post rides the redirect
  }
  // ...
};

// GET /invoices/form — the target action
this.form = function(req, res) {
  self.render({ error: req.get.error }); // reads what the POST sent
};
```

How they travel depends on whether the bundle has a session:

| Bundle | Carrier | Notes |
|---|---|---|
| **With a session** (the [Session plugin](./sessions) is mounted) | The session | Nothing is appended to the url. No size limit. |
| **Without a session** | The url — `?inheritedData=<encoded JSON>` | Visible in the address bar, browser history and access logs. Capped at 2000 characters; over the cap the redirect fails with a `424`. |

The session carry is **one-shot**: the data is consumed by the first routed GET that
follows and then dropped, so a page refresh does not replay it. Read what you need on the
first request and put anything durable somewhere you control.

:::caution Treat carried data as untrusted
Values reach the target action indistinguishable from regular query params, and on a
session-less bundle they are client-editable in the address bar. Validate them in the
target action; never trust them for authorization decisions.
:::

### `self.throwError(res, code, err)`

Sends an error response. For XHR/API requests the response is JSON. For HTML requests,
the framework renders a [custom error page](/guides/error-pages) if one is configured.

```js
// Explicit form
self.throwError(res, 404, new Error('Invoice not found'));

// Shorthand — uses the current response object automatically
self.throwError(404, 'Not found');

// Error object with a status property
self.throwError(new Error('Forbidden'));  // reads err.status for the HTTP code
```

#### Redirecting instead of answering with an error {#throwerror-fallback}

When the error carries `fallback`, `throwError()` answers with a redirect to it
instead of an error response, on an XHR request or on a route that renders no
template. `fallback` is a URL, used as written (the webroot is not prepended), or
a route object from [`lib.routing.getRoute()`](/guides/routing#reverse-routing--libroutinggetroute):

```js
var err = new Error('Session expired');
err.fallback = '/account/login';                           // a URL, used as written
// or a route object:
// err.fallback = lib.routing.getRoute('login@account');
return self.throwError(err);
```

The redirect answers as [`self.redirect()`](#selfredirecturl-ignorewebroot) does:
with a `301` by default, with a `303` when the request method is unsafe (see
[Redirects and the request method](/guides/routing#redirects-and-the-request-method)),
and with the `isXhrRedirect` JSON for an XHR request that carries params or comes
from a popin. On any other request the error is answered as usual.

#### Incident ref

Every JSON error body carries a top-level **`ref`** — a short, voice-relayable
correlation code (6 uppercase hex characters, e.g. `A1B2C3`) present in **all
scopes**, production included:

```json
{ "status": 404, "error": "Not Found", "message": "Invoice not found", "ref": "A1B2C3" }
```

In the `(code, err)` and `(res, code, err)` forms, `error` holds the **status text** for
the code, and the text you passed lands in `message`. In the one-argument form
`self.throwError(err)`, `error` holds the error's own `error` — or, when it has none, its
`message` (an `Error`'s message included), else the status text — and since 0.7.4 its
`message` lands in `message` as well. Either way, a client that wants to display your
sentence should read `message`, not `error`.

(The `stack` field is included only in local/development scope; outside it the
stack is stripped from the wire — see below. A stack passed *as* the message, as in
`self.throwError(res, 500, err.stack)`, gets the same treatment since 0.7.0: outside
the local scope `message` keeps its first line.) The ref carries no server detail,
so it is safe to show an end user and to have them relay to support.

Server-side, one error-level log line pairs that ref with the **full** error
detail (message + stack + `Error.cause`) and the request correlation id,
emitted **before** the stack is stripped from the wire, in every scope
including production:

```text
[ ref A1B2C3 ][ req 9f3c… ] GET [ 404 ] /invoice/abc-123
Error: Invoice not found
    at ... (full stack)
```

So support can grep a user-relayed `ref` and land on the exact failure — even
in production, where the wire response never carried the stack. The `ref`
composes with the always-on request id (it does not replace it).

**Supplying your own ref.** Pass a `ref` on the error object — a plain object or an
`Error` — to correlate a throw with your own tracking id. It is honoured in every call
form (in the one-argument form `self.throwError(err)` since 0.7.4) when relay-safe (word
characters, dots or dashes, up to 32 chars); anything else is replaced with a
fresh minted ref (so it can never be used to forge a log line):

```js
self.throwError(res, 500, { ref: 'ORDER-42', message: 'payment capture failed' });
self.throwError({ status: 502, message: 'payment capture failed', ref: 'ORDER-42' });
```

Gina does not write the minted ref back into the object you pass (since 0.7.6): when your code
needs the ref after the call, set your own as above.

**Custom error pages** receive the same value as `data.ref`, so you can surface
it in your branded HTML error template (the built-in fallback page renders it
automatically):

```html
<p>Reference: {{ data.ref }}</p>
```

The field is additive and always on — consumers that only read `status` /
`error` are unaffected until they choose to use it.

### `self.forward404Unless(condition, req, res, next)` {#selfforward404unlesscondition-req-res-next}

A shorthand for the most common `throwError` case: answer `404` unless a condition
holds. When `condition` is falsy it sends the 404 through `throwError()` and returns the
`Error` (or hands it to `next` when one is given). When it is truthy it returns `false`
(or calls `next(false)`), so the action can carry on.

```js
this.get = async function(req, res, next) {
  var doc = await db.documentEntity.getById(req.params.id);
  if (self.forward404Unless(doc, req, res)) return;  // the 404 has already been sent
  self.renderJSON(doc);
};
```

---

## Reading request data

### URL parameters

URL parameters captured in `routing.json` are available on `req.params.<key>` (and on the method-specific object, e.g. `req.get.<key>` for GET):

```json
"invoice": {
  "url": "/invoice/:id",
  "param": { "control": "get", "id": ":id" }
}
```

```js
this.get = function(req, res, next) {
  var id = req.params.id;  // actual URL value, e.g. "abc-123"
};
```

`req.params.<key>` is set on every route and for every method. Before 0.7.6 it stayed
unset on one route shape: a `DELETE` route whose `requirements` put a regex on each of
its URL placeholders (the router matches such a route in a branch of its own, which wrote
the matched values to `req.delete` only). Since 0.7.6 that branch sets `req.params` too.

When the query string or the body carries a key named like one of the route's URL
placeholders, the method's object holds the URL value, as `req.params` does: the value the
route matched, and checked when a requirement covers the placeholder. The client's value
stays readable in `req.originalUrl` on a `GET`, in `req.query` on a `DELETE`, and in
`req.rawBody` on a `POST`, `PUT` or `PATCH`:

```js
// "url": "/items/:id", "param": { "control": "remove", "id": ":id" }
// DELETE /items/42?id=99
this.remove = function(req, res, next) {
  req.delete.id;  // "42" — the URL value
  req.params.id;  // "42"
  req.query.id;   // "99" — the client's value
};
```

Before 0.7.6 the client's value won on a `POST`, on a `DELETE` whose placeholder had no regex
requirement, and on every request to a route after the first one (a `DELETE` placeholder with
a regex requirement always took the URL value). A URL segment `true`, `false` or `on` reaches
the method's object and `req.params` as a boolean; a segment `null` stays the string `"null"`.

:::note `req.params` vs `req.routing.param`
`req.params.<key>` — the actual URL segment value captured at request time.

`req.routing.param` — the raw routing configuration object (contains placeholder declarations like `":id"` and static values like `"code": 302`). Use it only to read static routing metadata you declared in `routing.json`, not URL parameter values.
:::

### Request objects by HTTP method

Each HTTP method gets its own object on `req`. The framework populates only the
object that matches the incoming method; the others are set to `undefined`. A
`HEAD` is the one exception: `req.get` is the same object as `req.head`, so an
action written for `GET` reads its parameters the same way when it answers a
`HEAD`.

| Property | Set for | Contains |
|---|---|---|
| `req.get` | `GET`, `HEAD` | Query-string parameters (`?key=value`) and the route's URL placeholders (`:id` → `req.get.id`); on a `HEAD`, the same object as `req.head` |
| `req.post` | `POST` | Parsed request body (JSON or form-encoded) and the route's URL placeholders; a top-level JSON array body is the array itself, the placeholders named on it (since 0.7.6 on the first request to a path too) |
| `req.put` | `PUT` | Parsed request body and the route's URL placeholders; a top-level JSON array body arrives as an object keyed by index (`{ "0": …, "1": … }`) |
| `req.patch` | `PATCH` | Parsed request body — fields to apply as a partial update — and the route's URL placeholders; a top-level JSON array body as for `req.post` |
| `req.delete` | `DELETE` | Query-string parameters and the route's URL placeholders |
| `req.head` | `HEAD` | Query-string parameters and the route's URL placeholders — body is suppressed in the response; `req.get` is this same object |
| `req.body` | `POST`, `PUT`, `PATCH` | Alias — same reference as `req.post`, `req.put`, or `req.patch` when the request carries a body (since 0.7.6 also on the first request to a path, where it held only the client's keys); a top-level JSON array body is the array on `POST` and `PATCH`, an object keyed by index on `PUT`; an empty JSON document (`[]` or `{}`) leaves it the request's text |
| `req.rawBody` | non-multipart POST/PUT/PATCH | The exact **unparsed** body string, captured before parsing — `''` for an empty body; not set for `multipart/form-data` uploads (use `req.files`). Use it to verify webhook signatures (see below). |

:::note How request values are decoded
A form-encoded body and a query string are split into names and values
**first**, and each name and value is then percent-decoded **exactly once**. An
encoded `&`, `=` or `%` is therefore data, never a separator:
`bio=hi%26role%3Dadmin` arrives as the single field `bio: 'hi&role=admin'`, and a
typed `100%25` arrives as `100%25`. The values of a form-encoded body stay
strings (`active=true` gives `'true'`), while in a query string `true`, `false`
and `on` become booleans and `null` becomes `null`. A JSON value inside a form
field keeps its own types, and an `application/json` body is parsed verbatim.
The full contract is on the [data helper](/globals/data) page.
:::

:::note When the parse itself fails
The request data is parsed before your action runs. If the framework raises an
exception while it parses it, the request is answered with a `500` through the
same surface as [`self.throwError()`](#incident-ref): JSON carrying a `ref`, or
your [custom error page](/guides/error-pages) for an HTML request. The server
log pairs that `ref` with the stack, and the bundle keeps running (since 0.7.4).
:::

**`req.body`** is the method-agnostic shortcut. Use it when the action doesn't
need to distinguish between POST, PUT, and PATCH:

```js
// Works for POST, PUT, and PATCH — req.body points to the right object automatically
this.save = async function(req, res, next) {
    var title = req.body.title;
    // ...
};
```

Use the method-specific name when the action is intentionally method-aware:

```js
// Explicit POST — create a new resource
this.create = function(req, res, next) {
    var name = req.post.name;
};

// Explicit PUT — replace the full resource
this.replace = function(req, res, next) {
    var data = req.put;
};

// Explicit PATCH — partial update (only the fields sent are changed)
this.update = function(req, res, next) {
    var data = req.patch;
};
```

### Raw request body — req.rawBody {#raw-request-body}

`req.rawBody` is the exact, **unparsed** request body — the raw bytes as received,
captured *before* the framework parses them into `req.post` / `req.put` / `req.patch`.
You need it to verify an **inbound webhook signature**: providers (Stripe, GitHub, …)
sign a digest of the literal request bytes, so an HMAC recomputed over a parsed and
re-serialized object would differ (whitespace, key order) and never match — only
`req.rawBody` reproduces the bytes that were signed.

- Populated for non-multipart request bodies (POST/PUT/PATCH). It is the empty
  string `''` for an empty body.
- `multipart/form-data` uploads stream to `req.files` and do **not** set
  `req.rawBody`.
- It is a reference to the already-buffered body — always available, no opt-in,
  no extra copy.

```mermaid
sequenceDiagram
    participant P as Webhook provider
    participant G as Gina runtime
    participant A as Controller action
    P->>G: POST /webhooks/x<br/>X-Hub-Signature-256 header + raw body
    G->>G: capture req.rawBody (before parsing)
    G->>G: parse body into req.post
    G->>A: receive(req, res, next)
    A->>A: HMAC-SHA256 over req.rawBody
    alt computed digest === header (timingSafeEqual)
        A-->>P: 200 OK
    else mismatch
        A-->>P: 401 Unauthorized
    end
```

Mark the route `csrfExempt: true` — a webhook can't present a CSRF token (see
[CSRF · Per-route opt-out](/guides/csrf#per-route-opt-out)) — then verify the
signature over `req.rawBody` in the action:

```js title="src/api/controllers/controller.webhook.js"
var crypto = require('crypto');

var WebhookController = function() {
    var self = this;

    // POST /webhooks/x  — the route is marked csrfExempt: true in routing.json
    this.receive = function(req, res, next) {
        var secret    = getEnvVar('WEBHOOK_SECRET');
        var signature = req.headers['x-hub-signature-256'] || '';

        // Recompute the HMAC over the EXACT bytes received. Signing a parsed and
        // re-serialized object would differ (whitespace, key order) and never match.
        var expected = 'sha256=' + crypto
            .createHmac('sha256', secret)
            .update(req.rawBody || '')
            .digest('hex');

        // Constant-time compare. timingSafeEqual throws on a length mismatch,
        // so guard the lengths first.
        var a = Buffer.from(signature);
        var b = Buffer.from(expected);
        if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
            return self.throwError(res, 401, 'invalid webhook signature');
        }

        // Verified — req.post holds the parsed JSON payload as usual.
        self.renderJSON({ status: 200, received: req.post.type });
    };
};

module.exports = WebhookController;
```

### XML request bodies {#xml-request-bodies}

A request whose `Content-Type` is `application/xml`, `text/xml`, or any
`application/*+xml` type — `application/soap+xml`, `application/atom+xml`, a
vendor tree such as `application/vnd.acme.order+xml` — reaches your action
**verbatim**. Gina does not parse XML: it hands you the exact document and steps
out of the way, so you parse it with the library of your choice.

- `req.body` is the document as a **string**, byte-identical to what the client
  sent — the same value [`req.rawBody`](#raw-request-body) carries.
- The method slot (`req.post` / `req.put` / `req.patch`) is an empty object:
  an XML document has no form fields to expose.
- Applies to POST, PUT and PATCH. `multipart/form-data` uploads are unaffected
  and still stream to `req.files`.

```js title="src/api/controllers/controller.payments.js"
// routing.json: { "url": "/iso20022/pain001", "method": "POST", ... }
this.receive = function(req, res, next) {
    var self = this;
    var doc  = myXmlParser.parse(req.body);   // your library, your rules

    self.renderJSON({ status: 200, messageId: doc.MsgId });
};
```

To answer in XML rather than JSON — the usual shape for an ISO 20022-style
acknowledgement — see [`self.renderXML()`](#selfrenderxmlxmlcontent-contenttype).

:::note Which content types count as XML
The `+xml` suffix wildcard is scoped to `application/`, matching the convention
ASP.NET Core, Spring and `type-is` share. So `image/svg+xml` is **not** treated
as an XML body, and neither are the media types that are not XML *documents* —
`application/xml-dtd` and `application/xml-external-parsed-entity`. Those keep
the form-encoded path exactly as before.
:::

:::caution The parser is yours — so is its hardening
Because gina never parses XML, it adds no XML attack surface of its own. That
also means **XXE, entity expansion and schema resolution are your parser's
concern**: disable external entity resolution in whichever library you choose.
:::

### PUT vs PATCH — when to use which

**PUT** replaces the entire resource. The client sends a complete representation
and the server stores it verbatim — fields that are absent in the body are treated
as removed or reset to defaults.

**PATCH** applies a partial update. Only the fields present in the request body are
changed; everything else is left as-is on the server.

Most ORMs and HTTP clients treat the two differently. Sending a PATCH when you
intend a full replacement silently loses fields. Sending PUT when you only want to
change one field forces the client to first fetch the full object, modify it, then
send it back.

```js
// PUT /users/42  — full replacement
// Body: { name: "Alice", email: "alice@example.com", role: "admin" }
// All three fields are written; missing fields are removed.
this.replace = async function(req, res, next) {
    var ok = await db.userEntity.replaceById(req.params.id, req.put);
    self.renderJSON({ ok: ok });
};

// PATCH /users/42  — partial update
// Body: { email: "new@example.com" }
// Only email is updated; name and role are untouched.
this.update = async function(req, res, next) {
    var ok = await db.userEntity.patchById(req.params.id, req.patch);
    self.renderJSON({ ok: ok });
};
```

### HEAD — resource metadata without the body

HEAD works exactly like GET but the response body is suppressed. The framework
runs the full controller action (database queries, header logic), then drops the
body before writing to the wire. This makes HEAD useful for:

- Checking whether a resource exists (status code)
- Reading `content-type`, `content-length`, or `etag` before downloading
- Cache validation by CDNs and reverse proxies
- Health checks that confirm an endpoint is reachable

Routes declared as `GET` automatically accept `HEAD` requests — no extra routing
rule is needed.

```js
// routing.json — one rule covers both GET and HEAD
{
  "document-get": {
    "method": "GET",
    "url": "/documents/:id",
    "param": { "control": "get" }
  }
}
```

```js
// controller
this.get = async function(req, res, next) {
    var doc = await db.documentEntity.getById(req.params.id);
    if (!doc) return self.throwError(404, 'Not found');
    // For HEAD: headers are sent, body is suppressed automatically
    self.renderJSON(doc);
};
```

```bash
# Check existence and content-type without downloading the document
curl -I https://api.example.com/documents/42
# HTTP/1.1 200 OK
# content-type: application/json; charset=utf-8
# content-length: 847
```

Query-string parameters and URI params are merged in automatically for all methods; when
both carry the same name, the URI param wins (since 0.7.6, see [URL parameters](#url-parameters)):

```js
// GET /search?q=gina&page=2
var query = req.get.q;                  // "gina"
var page  = parseInt(req.get.page, 10); // 2 — values arrive as strings; cast them yourself

// POST { username: "alice", password: "..." }
var username = req.post.username;
```

Use `count()` to check whether any data was submitted:

```js
if (req.post.count() > 0) {
  // Form was submitted
}
```

A few string values are coerced on the way in. `"true"`, `"false"` and `"on"` become
booleans (`"on"` is what a checked checkbox submits, so it arrives as `true`), and
`"null"` becomes `null` in request bodies. A URL placeholder's segment follows the
same rule, except `null`, which stays the string `"null"`. Nothing else is cast: a numeric
value such as `"2"` stays a string, so convert it before comparing.

:::note OPTIONS
`OPTIONS` is reserved for CORS preflight and is handled internally — it never
reaches a controller action.
:::

### Session and authentication state

Auth state is stored on `req.session.user`, not `req.user`:

```js
this.dashboard = function(req, res, next) {
  var user = req.session.user;

  if (!user) {
    return self.redirect('/login', true);
  }

  self.render({ user: user });
};
```

### Request priority — `req.priority` {#request-priority}

Since 0.6.31 every request carries the parsed RFC 9218 `Priority` header —
`{ urgency: 0-7, incremental: boolean, present: boolean }`, with the RFC defaults
(`3`, `false`) and `present: false` when the header is absent or malformed. It is
client-supplied and advisory: read it to yield, never to grant more.

```js
this.feed = function(req, res, next) {
    var lowPriority = req.priority.present && req.priority.urgency >= 5;
    self.renderJSON(lowPriority ? cachedFeed() : freshFeed());
};
```

Full contract, propagation on outbound calls and the response header:
[Request priorities (RFC 9218)](/guides/http2-native#request-priorities-rfc-9218).

---

## Pausing and resuming requests {#pausing-resuming-requests}

When an unauthenticated visitor hits a protected route, redirecting them straight to
`/login` loses *where they were trying to go*. The controller trio `pauseRequest()` /
`resumeRequest()` / `isHaltedRequest()` implements the "deep-link before login" pattern:
**snapshot** the intended request, redirect to login, then **replay** the original request
once the visitor has authenticated. The snapshot — url, method, data and url params — is
stored on `req.session` under `haltedRequest`, so it survives the redirect round-trip.

```mermaid
sequenceDiagram
  participant B as Browser
  participant G as Auth gate (middleware)
  participant L as Login action
  participant T as Target action
  B->>G: GET /dashboard (no session)
  G->>G: self.pauseRequest(req.get)
  Note over G: snapshot into req.session.haltedRequest
  G-->>B: 302 to /login
  B->>L: POST /login (credentials)
  L->>L: authenticate, then self.resumeRequest()
  Note over L: reads req.session.haltedRequest
  L-->>B: 302 to /dashboard (the resolved url)
  B->>T: GET /dashboard (now authenticated)
  T-->>B: 200 — the intended page
```

### The methods

| Method | What it does |
|---|---|
| `self.pauseRequest(data[, requestStorage])` | Snapshots the current request (`{ url, routing, method, data }`) into `requestStorage.haltedRequest`. The `url` is the byte-exact incoming URL, query string included (`req.originalUrl` when the engine preserves it, else `req.url`). `requestStorage` defaults to `req.session`. Returns the storage object. |
| `self.isHaltedRequest([session])` | `true` when the session (or the passed object) holds a `haltedRequest`. Defaults to `req.session` / `req.session.user`. |
| `self.resumeRequest([requestStorage])` | Replays the snapshot — restores the original url / method / data / params onto the live request and re-dispatches it, then clears the snapshot. |

### Pausing before the login redirect

Call `pauseRequest()` in your auth gate, right before bouncing the visitor to login:

```js
// src/frontend/middlewares/auth/index.js
this.require = function(req, res, next, done) {
  if (!req.session || !req.session.user) {
    self.pauseRequest(req.get);            // snapshot into req.session.haltedRequest
    return self.redirect('/login', true);
  }

  done(req, res, next);
};
```

### Resuming after authentication

After a successful login, replay whatever the visitor was reaching for:

```js
this.login = function(req, res, next) {
  // ... validate credentials, set req.session.user ...

  if (self.isHaltedRequest()) {
    return self.resumeRequest();           // replays req.session.haltedRequest
  }

  self.redirect('/dashboard', true);       // no paused request — go to a default
};
```

### How the replay works

`resumeRequest()` dispatches differently depending on the paused request's method:

- **GET** — replayed by redirecting to the **byte-exact url that was halted — query
  string included** (an XHR / popin request gets a JSON redirect to the same url
  instead); the browser re-issues the now-authenticated GET.
- **non-GET** (POST / PUT / …) — re-dispatched **in-process**: the original method, data
  and params are restored onto the live request and the target controller action is invoked
  directly, crossing namespaces via `requireController()` when the paused route lived in a
  different namespace.

Either way, the `haltedRequest` snapshot is cleared from storage once it has been consumed.
After a **GET** replay the storage additionally records the replayed url — byte-exact,
query string included — under `haltedRequestUrlResumed`, which a gate middleware can read
(and delete) to recognise the replayed request; compare it against
`req.originalUrl || req.url`, since the default engine's `req.url` is path-only.

On a **GET** replay the redirect target is the paused request's own url — path and
query string alike — so query-driven routes (a `param` binding sourced from the query,
a mode switch, a `returnTo`-style pointer) replay exactly as they were requested. Any
extra data you snapshotted additionally rides the session — the replayed action reads
it from `req.get`, one-shot, exactly as described under
[Carrying request data across the redirect](#redirect-data-carry). Snapshotting into a
custom `requestStorage` with no live session (below) instead recomposes the url from
the route pattern and the snapshotted url params, with extra data landing as query
parameters — without a session, the composed url is the only channel that data has.

:::tip Custom storage
Pass a second argument to `pauseRequest(data, requestStorage)` (and to
`resumeRequest(requestStorage)`) to snapshot into your own persistent object instead of
`req.session` — for example a store keyed by a one-time token when you don't want to rely on
the session cookie.
:::

See also: the [Middleware guide](./middleware) (auth gates) and [Sessions](./sessions),
where the `haltedRequest` snapshot lives.

---

## Configuration

`self.getConfig()` returns a private **copy-on-write view** of the bundle configuration —
reads pass through, your writes stay in the view, and nothing you do to it reaches the live
configuration or another call. Pass a key to read a specific config file:

```js
var settings = self.getConfig('settings');  // settings.json
var app      = self.getConfig('app');       // app.json
var conf     = self.getConfig();            // full conf object
```

See [Reading configuration efficiently](./middleware#reading-configuration-efficiently)
for the three things a view cannot do (`structuredClone`, `Object.freeze` before enumerating,
`console.log`) and the `controller.getConfig.mode: "clone"` opt-out that restores a deep copy
for a bundle.

Two predicates answer which scope the bundle is running under, for the rare action
that has to branch on it:

```js
if (self.isProductionScope()) { /* production-only behaviour */ }
if (self.isLocalScope())      { /* local development */ }
```

---

## Outgoing requests

`self.query()` makes an outbound HTTP or HTTPS request. Use it to call a backend API
or microservice from a controller action.

```js
this.invoice = function(req, res, next) {
  var id = req.params.id;

  self.query(
    { hostname: 'api-internal', path: '/invoices/' + id },
    function(err, data) {
      if (err) return self.render(err);   // render() intercepts and shows the error page
      self.renderJSON(data);
    }
  );
};
```

Key options:

| Option | Default | Description |
|---|---|---|
| `hostname` | — | Target host (resolved via `app.json` proxy config) |
| `path` | — | Request path |
| `method` | `"GET"` | HTTP method |
| `port` | `80` | Target port |
| `requestTimeout` | route `queryTimeout` or `"10s"` | Accepts `"30s"`, `"500ms"`, `"2m"`, or ms integer |
| `maxSockets` | `100` | HTTP/1.1 only, since 0.6.33: the most connections `self.query()` opens to one upstream at once. Calls to an upstream share one keep-alive pool; a call beyond the limit waits for a free connection, and its `requestTimeout` starts once it has one. Calls that set a different value get a pool of their own |
| `body` | — | Since 0.6.28: a `Buffer` or `string` sent **verbatim**, under your own `headers['content-type']` (`application/octet-stream` when you set none). `data` must then be empty, or the call is refused with `BODY_AND_DATA` before any upstream contact; any other type is refused with `BODY_TYPE`. Use it for a body the framework should not encode — this is how `control: "forward"` relays multipart |
| `priority` | the inbound `req.priority`, when present | Since 0.6.31: the RFC 9218 `Priority` header of the outbound call — `{ urgency, incremental }`, a wire string such as `'u=5, i'`, or `false` to send none. Omitted, a present inbound header propagates as is (RFC 9218 is end to end); a `headers.priority` you set yourself always wins — [Request priorities](/guides/http2-native#request-priorities-rfc-9218) |

**How `data` travels.** The second argument of `self.query()` is sent according to the method.
A `POST`, `PUT` or `PATCH` sends it as a JSON body. Any other method (`GET`, `HEAD`, `DELETE`, …)
sends it in the query string only, with no body, which is where a gina bundle reads it
(`req.get`, `req.delete`). Each key is sent once, and an object value as its JSON text. When
`path` already holds a query string, the data joins it with `&`, and a key that query string
already holds is not sent again: the value written in `path` travels.

```js
// GET /items?page=2&tag=new: the page written in path wins
self.query({ hostname: 'api-internal', path: '/items?page=2' }, { page: 5, tag: 'new' }, cb);

// PATCH /items/42 with the JSON body {"title":"Renamed"}
self.query({ hostname: 'api-internal', path: '/items/42', method: 'PATCH' }, { title: 'Renamed' }, cb);
```

Before 0.7.5 a `PATCH` sent its data as a `?key=value` string under the `application/json`
label, which a gina bundle refuses with a `500`; a `GET` or `DELETE` also sent that string as
a body; and a `path` that already held a query string received a second `?`, which a
standard query parser reads as part of the previous value. To send a body the framework
should not encode, use the `body` option.

When the callback is omitted, `self.query()` returns a small handle with an
`.onComplete(cb)` method — it is **not** a Promise, so it cannot be `await`ed
directly. Since 0.6.27 that handle is a **per-call channel**: concurrent fluent
queries on the same controller each deliver to their own callback,
`onComplete()` returns the handle so registrations chain and every registration
fires, a registration made after the call settled fires on the next tick, and
the handle comes back on every path — a synchronous failure such as a missing
host reaches `cb(err)` on the next tick instead of throwing at the call site.
That includes a query issued while the controller is rendering from another
required controller (`requireController` shares the caller's options, so a
second render entered on that request deepens its `renderingStack`): the call
is refused without contacting the upstream, and the callback receives an
`Error` whose `code` is `NESTED_RENDER` — in-line in the callback form, on the
next tick through the handle (wrapped as `{status: 500, error}`).
The controller's `query#complete` event is emitted only when nothing consumed
the outcome (no callback and no `.onComplete()`), one tick after settlement.
To use `await`, promisify the call (the framework uses the same idiom
internally):

```js
var promisify = require('util').promisify;

var data = await promisify(self.query)({ hostname: 'api-internal', path: '/x' }, {});
```

A non-2xx upstream status rejects the promisified call with the plain
`{status, error, message}` object described below; a connection failure rejects
with a native `Error`.

The `.onComplete(cb)` listener itself is invoked err-first: on success
`cb(false, data)`; on failure `cb(err)` with `data` undefined — `err` is the
plain `{status, error}` object for a non-2xx status or a transport failure
(the connection-failure case arrives status-wrapped here, where the callback
form receives the bare `Error`), and a native `Error` for a pre-transport
failure such as a missing host or an unreadable certificate.

**Error shape**

When the upstream returns a non-2xx status, the callback receives a plain object —
not an `Error` instance:

```js
{
    status  : 502           // HTTP status code from the upstream response
  , error   : "Bad Gateway" // human-readable label for the status
  , message : "..."         // upstream response body or reason phrase
  , ref     : "A1B2C3"      // the upstream's incident ref, when it sent one
}
```

The status is the body's `status` when the upstream sent one. When the body carries
none (an empty body, text, JSON without `status`, or the HTML page a proxy in front of
a bundle answers with itself), a 4xx or 5xx is read from the response's status line,
for a status Gina's status-code map knows: `error` is the map's label, and `message`
the body text, the JSON text, or the label for an empty body. A status the map does not
know (such as 599) is delivered as a success. Before 0.7.7 only the body's `status` was
read, so such an answer reached the callback as a success (an empty one over HTTP/2 as
`{ status: 200, empty: true }`).

When the connection itself fails (TCP error, timeout), the callback receives a
native `Error` with a `.stack` property. Over HTTP/1.1, a call that reaches `requestTimeout`
fails with an `Error` whose `code` is `ETIMEDOUT`, with `status` 503, `retryCount` (the number
of re-sends before it) and the message `[HTTP1] No response from <hostname> after <time>`;
relayed with `self.throwError(err)`, it answers 503. Over HTTP/2 the timeout is a
`GinaHttp2Error` coded `TIMEOUT`, also with `status` 503
([HTTP/2 resilience](/guides/http2-resilience)). Before 0.7.8 an HTTP/1.1 timeout failed like a
reset connection (`ECONNRESET`, reported as « could not connect » for a bundle's port, with no
`status`), and a response that stalled after its headers never called back.

**Handling errors**

```js
self.query(opt, function(err, data) {
  if (err) {
    // Option A — show the framework error page automatically
    return self.render(err);

    // Option B — custom degraded response
    // return self.renderJSON({ status: 200, items: [], degraded: true });

    // Option C — explicit error page with a specific code
    // return self.throwError(err.status || 500, err.message);

    // Option D — relay the upstream's error as it came
    // return self.throwError(err);
  }
  self.render(data);
});
```

Relaying with `self.throwError(err)` (Option D) keeps the upstream's status, its
`message` and its incident `ref` (since 0.7.4), so the ref your client sees is the one in
the upstream bundle's log line.

**Async callbacks are owned too.** If the function you pass — to the callback
form or to `.onComplete()` — is `async` and its promise rejects, the framework
answers **500** (carrying the incident `ref`) instead of leaving the request
hanging. This holds on every delivery: success, non-2xx status, and connection
failure alike. A callback that already sent a response before rejecting is
absorbed safely (logged server-side, never a double response). Synchronous
throws are owned the same way: on every delivery — success, non-2xx, and
connection failure alike — a throwing callback answers 500 rather than
escaping.

---

## Forwarding a route to another bundle {#forwarding}

`forward` is a ready-made action: a route names it as its `control` and the target
route in `param.url`, and the framework relays the request and the answer. The
target is `<rule>` for a route of the current bundle, or `<rule>@<bundle>` for a
sibling bundle of the same project — the same reference form `redirect()` accepts.

```json
"orders-facade": {
  "url": "/v1/orders",
  "method": "GET",
  "param": { "control": "forward", "url": "orders-list@api" },
  "middleware": ["middlewares.auth.require"]
}
```

:::info Uploads are relayed since 0.6.28
A `multipart/form-data` request is re-encoded and relayed as multipart, files
included: the parsed text fields are re-flattened to bracket notation and the staged
`req.files` are read back into one body under a fresh boundary, so the target parses
it exactly as it would a direct upload — same field names, same filenames, same
upload group, same bytes.

The body is **buffered**, so it is bounded. The cap is the source bundle's
`upload.maxFieldsSize` when that setting is configured, and 16 MB otherwise; it is
checked against the text-field bytes plus the on-disk size of every staged file
*before* anything is read, and a request over it answers **413**. Relaying files
under a method that carries no body answers **400**, and a staged file that has
already been swept answers **500**. Staged files are read, never deleted — the
source bundle's own cleanup still owns them.

Sizing is yours: peak memory is roughly the cap times the number of relays in
flight. If you relay uploads larger than you can afford to buffer, terminate them
in the receiving bundle instead of forwarding them.

One edge worth knowing if the source and the target are configured at the *same*
cap. The check above is made against the **decoded** bytes — the field values plus
the size of each staged file — while the target receives an ordinary multipart
request and applies its own `upload.maxFieldsSize` to the **encoded**
`content-length`, which is larger by the multipart framing (a few hundred bytes:
roughly 200 per part). So an upload sitting within a few hundred bytes of the cap
can clear the relay and still be refused **431** by the target. If you see that,
it is the framing difference, not a corrupted body — raise the target's cap
slightly above the source's.
:::

Every other non-reserved key of `param` is a placeholder value for the target route.
It is read from the captured URL parameter when the incoming URL provided one, and
taken as a static value otherwise:

```json
"invoice-relay": {
  "url": "/legacy/invoice/:id",
  "param": { "control": "forward", "url": "invoice-get@api", "id": ":id" }
}
```

The target route binds its own placeholder the way any parameterised route does —
`invoice-get@api` above declares `"id": ":id"` in its own `param`. Without that binding
the framework treats `:id` in the target's url as a literal path segment, and the
forwarded value travels as request data instead of substituting into the path.

How it relays:

- The upstream call goes through [`self.query()`](#outgoing-requests). A sibling
  bundle's host, port, protocol and scheme come from the environment
  configuration; the resolved route url, webroot included, is the forwarded path.
- The incoming request's data (`req.get`, `req.post`, …) travels the way
  [`self.query()` sends data](#outgoing-requests): in the query string for a `GET`, `HEAD` or
  `DELETE`, as a JSON body for a `POST`, `PUT` or `PATCH`. `param.method` overrides the
  forwarded HTTP method.
- A static `param` value that the target's URL does not carry travels in the query string, and
  since 0.7.5 an incoming value of the same name does not replace it. To let the caller choose
  that value, leave the key out of `param`: the incoming query string is forwarded as it is.
- An object answer is relayed with `renderJSON()`; a string answer is relayed
  verbatim with `renderTEXT()`. `query()` delivers the parsed body only, so a
  non-JSON answer keeps its bytes but not its content type — forward JSON-answering
  routes.
- A non-2xx status, a transport failure or an unknown target route is answered
  through `throwError()`.
- `hostname`, `port` and `path` in `param` address a raw host instead of a bundle.
- When the target route has [several URLs](/guides/routing#multiple-urls),
  `param.urlIndex` names the one forwarded to (0-based); without it, the URL is
  chosen as `getRoute()` chooses it. An index that names no URL of the target is
  answered through `throwError()`.

Reserved `param` keys, never forwarded as placeholders: `url`, `urlIndex`, `control`,
`file`, `title`, `bundle`, `project`, `hostname`, `port`, `path`, `method`.

### Forward or redirect? {#forward-or-redirect}

Both accept the same route reference, and that is where the resemblance ends.

| | `self.redirect()` | `control: "forward"` |
|---|---|---|
| Who makes the hop | The browser, on the 3xx answer (301 by default) | This bundle, server-to-server through `self.query()` |
| What the client sees | A second request; the address changes | One request, one answer; the address stays |
| Who answers the client | The target route, directly | This route, relaying the target's answer: `renderJSON()`, `renderTEXT()`, or `throwError()` on a non-2xx |
| Session at the target | The browser's cookies travel, so the target sees the user's session | None: `query()` sends no cookies, so the target sees a server-to-server call |
| Request data | Carried one-shot through the session, or as `?inheritedData=` without one | `req[method]` as the query string or a JSON body; a `multipart/form-data` request is re-encoded and relayed as multipart, files included (buffered and bounded — see the note above) |
| Targets | A route reference, a relative path, or a full URL | A route reference, or a raw host through `param.hostname`, `port` and `path` |
| Method at the target | The browser's follow-up request, normally a `GET` | The incoming method, or `param.method` |
| How you use it | `control: "redirect"` in `routing.json`, or `self.redirect(url, ignoreWebRoot)` from an action | `control: "forward"` in `routing.json` only; the target is the route's own `param.url` |

Redirect to send the user somewhere. Forward to serve another route's answer under this
route's address, an API facade or a legacy path kept alive.

---

## Pushing to connected clients {#pushing-to-connected-clients}

`self.push(payload, option, callback)` sends a Server-Sent Events payload to clients
connected to the bundle's push channel. The recipient is decided server-side and can
never be chosen by the request body: an explicit `option.sessionID` wins, otherwise the
payload goes to the caller's own session. Reaching every connected client requires
`option.broadcast` to be strictly `true`, supplied by your code and never inferred from a
missing value. A call with no resolvable recipient sends nothing and logs a warning,
because that is a bug rather than a request to broadcast.

```mermaid
flowchart TD
    A["self.push(payload, option)"] --> B{"option.broadcast === true?"}
    B -- yes --> C["every connected client"]
    B -- no --> D{"option.sessionID given?"}
    D -- yes --> E["that session"]
    D -- no --> F{"caller has a session?"}
    F -- yes --> G["the caller's own session"]
    F -- no --> H["nothing sent, warning logged"]
```

| Argument | Description |
|---|---|
| `payload` | Data to push. `null` falls back to `req[method].payload`. |
| `option.sessionID` | Explicit recipient session id. |
| `option.broadcast` | `true`, strictly, to reach every connected client. |
| `option.section` | Section stamped onto the payload; falls back to `req[method].section`. |
| `callback` | `callback(err, result)`. |

```js
self.push({ event: 'saved' });                                      // the caller's own session
self.push({ event: 'invited' }, { sessionID: invitee.sessionId });  // a session your code selected
self.push({ event: 'maintenance' }, { broadcast: true });           // everyone — deliberate, never implicit
```

:::note Engine
The push channel is a facility of the built-in engine. Under the Express engine a push
sends nothing, logs a warning, and reports a `PUSH_CHANNEL_NOT_CONFIGURED` error to the
callback rather than failing the request.
:::

---

## Async actions

Actions can be declared `async`. The router automatically attaches `.catch()` to
any thenable returned by an action — unhandled rejections become `500` responses
rather than crashing the process. `self.query()` applies the same ownership to
an `async` callback's rejection (see *Handling errors* above). You can still add an explicit `try/catch` when
you want to map specific errors to different status codes.

```js
// Minimal async action — router handles unhandled rejections automatically
var promisify = require('util').promisify;

var Controller = function() {
    var self = this;

    this.report = async function(req, res, next) {
        var data = await promisify(self.query)({
            hostname : 'api-internal'
          , path     : '/report/' + req.params.id
        }, {});
        self.renderJSON(data);
    };
};
module.exports = Controller;
```

```js
// Explicit try/catch when you want fine-grained status codes
var promisify = require('util').promisify;

var Controller = function() {
    var self = this;

    this.report = async function(req, res, next) {
        try {
            var data = await promisify(self.query)({
                hostname : 'api-internal'
              , path     : '/report/' + req.params.id
            }, {});
            self.renderJSON(data);
        } catch (err) {
            self.throwError(res, err.status || 500, err);
        }
    };
};
module.exports = Controller;
```

### Long-running work — start an async job instead of awaiting

`await` holds the request open until the work finishes. For work too slow to block a request — an LLM `.infer()` taking 1–30s, a heavy report — start an **async job** instead: `self.startJob(fn)` returns a job id immediately and runs `fn` out-of-band on a concurrency-limited worker. Poll the built-in `GET /_gina/jobs/:id` for state, or opt into a completion webhook. See the [Async jobs guide](./async-jobs).

```js
this.summarise = function(req, res, next) {
    var jobId = self.inferAsync(
        [{ role: 'user', content: req.post.text }],
        { connector: 'myModel' }
    );
    self.renderJSON({ jobId: jobId }); // returns immediately
};
```

### `await` with entity methods

Entity methods return a native Promise — use `await` directly:

```js
var db = getModel('blog'); // your database, schema, or bucket name

var Controller = function() {
    var self = this;

    this.profile = async function(req, res, next) {
        var user = await db.userEntity.getById(req.session.user.id);
        self.renderJSON(user);
    };
};
module.exports = Controller;
```

A datastore error — whether it rejects an `await` or reaches an `.onComplete()`
callback — carries `err.isTransient` and `err.transientReason`, so you can
answer a self-healing failure with a retry response instead of a generic 500 —
or let the framework do it for you: the opt-in `server.transientErrors` setting
renders stamped-transient failures as 503 + `Retry-After` automatically.
See [Models → Transient vs permanent errors](/guides/models#transient-vs-permanent-errors).
This is specific to the model layer; the `self.query()` error shape documented
above is a different contract and does not carry those fields.

### `await` with PathObject and Shell — `onCompleteCall()`

PathObject file operations (`mkdir`, `cp`, `mv`, `rm`) and `Shell` commands fire
an `.onComplete(cb)` event instead of returning a Promise. Wrap them with the
global [`onCompleteCall(emitter)`](../globals/async.md#oncompletecallemitter) adapter:

```js
var Controller = function() {
    var self = this;

    this.upload = async function(req, res, next) {
        // mkdir returns an EventEmitter; onCompleteCall wraps it in a Promise
        await onCompleteCall( _(self.uploadDir).mkdir() );
        self.renderJSON({ ok: true });
    };
};
module.exports = Controller;
```

---

## Namespace controllers

A route with a `namespace` field is handled by a separate controller file:

```json
"account-settings": {
  "namespace": "account",
  "url":        "/account/settings",
  "param":      { "control": "settings" }
}
```

The framework loads `controllers/controller.account.js` and calls `this.settings()`.

```js
// src/frontend/controllers/controller.account.js

var AccountController = function() {
  var self = this;

  this.settings = function(req, res, next) {
    self.render({ title: 'Account settings' });
  };
};

module.exports = AccountController;
```

The inheritance chain is:

```
AccountController → FrontendController (controller.js) → SuperController
```

All `self.*` methods (`render`, `renderJSON`, `throwError`, etc.) are available in
namespace controllers through this chain. Dot notation nests deeper:
`"namespace": "account.billing"` resolves to `controller.account.billing.js`.

---

## Detecting request type

Two helpers are useful when one action handles both HTML and XHR requests:

```js
this.login = function(req, res, next) {
  if (req.post.count() > 0) {
    var ok = authenticate(req.post.username, req.post.password);

    if (self.isXMLRequest()) {
      return self.renderJSON({ status: ok ? 200 : 401 });
    }

    return ok ? self.redirect('/dashboard') : self.redirect('/login');
  }

  self.render({ title: 'Log in' });
};
```

| Method | Returns `true` when |
|---|---|
| `self.isXMLRequest()` | Request has `X-Requested-With: XMLHttpRequest` |
| `self.isWithCredentials()` | Request was made with credentials |
| `self.isPopinContext()` | Request originated from inside a Gina popin |

---

## 103 Early Hints

The framework sends `103 Early Hints` in two ways: **automatically** for the
bundle's known CSS/JS resources, and **manually** via `self.setEarlyHints(links)`
for anything else.

### Automatic (zero config)

When `render()` is called over HTTP/2 in production mode, the framework sends a
103 automatically with the page's declared CSS and JS preload links — before the
template engine compiles the template. The browser can start loading stylesheet
and script files during the render latency window with no developer action
required.

The hint carries the stylesheets and scripts declared for the view in
`templates.json`. Assets discovered later by parsing the compiled layout —
images, fonts, anything `getAssets()` finds — cannot be in it, because at hint
time the template has not been rendered yet; those still reach the browser
through the `Link` header on the final `200`, which carries the declared assets
*and* the parsed ones.

Both are limited to `preloadHintsMaxSize` bytes (1,024 by default) and can be
turned off with `preloadHintsEnabled: false` in `templates.json`; since 0.7.3 the
103 goes out over HTTP/1.1 only when `settings.json > server.earlyHintsOverHTTP1`
is `true`. See [Preload hints](/guides/https#preload-hints).

Three cases send no automatic hint: an XHR/fragment request (there is no document
load to preload for), dev mode, and any asset with
[Subresource Integrity](/reference/templates#subresource-integrity-srienabled) enabled —
a preload hint carries no integrity metadata, so a hinted fetch could not be
matched to the integrity-checked consumer.

:::info Fixed in 0.6.28
The automatic 103 did not fire in any release before `0.6.28`: the preload list
was assembled after the point that read it, so the hint was always empty and was
skipped. `self.setEarlyHints()` below was unaffected and has always worked. If
you added a manual `setEarlyHints()` call for your bundle's own CSS/JS as a
workaround, you can drop it — or keep it, since a duplicate hint is harmless.
:::

### Manual: `self.setEarlyHints(links)`

Call this at the start of an action for resources the framework cannot know about
— API-driven images, fonts selected at runtime, above-the-fold hero images, etc.
The 103 is sent immediately when called.

| Transport | Mechanism |
|---|---|
| HTTP/2 | `stream.additionalHeaders({ ':status': 103, 'link': '...' })` |
| HTTP/1.1 | `res.writeEarlyHints({ link: [ ... ] })`, one element per entry — only when `settings.json > server.earlyHintsOverHTTP1` is `true` |

`links` is a `Link` header value string or an array of strings. Over HTTP/2,
multiple values are joined with `', '` into one header. Over HTTP/1.1 they are
handed to Node.js one by one, limited to the page's `preloadHintsMaxSize`; an
entry whose parameter holds a space (an `imagesrcset`) makes Node.js drop that
103.

```js
this.home = function(req, res, next) {
    // Hint resources the framework doesn't know about
    self.setEarlyHints([
        '</fonts/Inter.woff2>; rel=preload; as=font; crossorigin',
        '</img/hero.webp>; rel=preload; as=image'
    ]);

    // ... fetch data ...
    self.render({ title: 'Home' });
    // ↑ also auto-sends 103 for bundle CSS/JS before Swig compiles
};
```

`setEarlyHints` returns `self` for optional chaining:

```js
self
    .setEarlyHints('</css/critical.css>; rel=preload; as=style')
    .setEarlyHints('</fonts/Inter.woff2>; rel=preload; as=font; crossorigin');
```

**Behaviour:**
- Silent no-op when headers have already been sent (guards against double-call).
- Errors from the underlying write are caught and discarded — a hint failure never
  affects the main response.

:::note HTTP/2 only
Browsers act on 103 responses only over HTTP/2 and HTTP/3. Since 0.7.3 gina sends
none over HTTP/1.1 unless `settings.json > server.earlyHintsOverHTTP1` is `true`:
an nginx older than 1.29 between the browser and the bundle takes a 103 for the
final response and breaks the page. The automatic 103 from CSS/JS hints only fires
in HTTP/2 non-dev mode (dev mode uses per-request cache eviction, not the preload
list). See [Preload hints](/guides/https#preload-hints).
:::

---

## Response priority — `self.setPriority(spec)` {#response-priority}

Emit an RFC 9218 `Priority` **response** header — the origin's own view of how the
response should be prioritised, for intermediaries that honour it (browsers ignore it).

```js
this.export = function(req, res, next) {
    self.setPriority({ urgency: 6, incremental: true }); // Priority: u=6, i
    self.renderStream(rows);
};
```

`spec` is `{ urgency?: 0-7, incremental?: boolean }`. An explicit `urgency` is always
emitted — including `3` — because on a response only an explicit member overrides the
client's value; `incremental` is emitted as `i` when `true`. Out-of-range values are
dropped rather than thrown, and the call is a silent no-op once headers have been sent.
Returns `self` for chaining.

The framework cannot reorder its own writes on the strength of this header — Node has
no API for it — so this is signalling, never a scheduling promise. Reading the client's
header and propagating it on outbound calls is covered in
[Request priorities (RFC 9218)](/guides/http2-native#request-priorities-rfc-9218).

---

## Dev mode hot-reload

In dev mode (`NODE_ENV_IS_DEV=true`) the framework starts `WatcherService` once the bundle
calls `onStarted()` in its `index.js` (see [Watchers](/reference/watchers); the `index.js`
gina scaffolds leaves that call commented out), and registers watchers for:

| Watched path | Dirty flag | Effect |
|---|---|---|
| `${core}/controller/controller.js` | `core` | Re-requires `SuperController` on next request |
| `${core}/controller/controller.render-swig.js` | `core` | Re-requires render delegate on next request |
| `${bundle}/controllers/` (directory) | `action` | Re-requires the matched controller file on next request |

A save that replaces the file, as many editors do, counts as a change (*fixed in 0.7.17*: a
bundle controller saved that way did not reload on macOS, and gina's own files reloaded once per
start).

`require.cache` is evicted **only when a watched file has actually changed** — not on every
request. This eliminates the per-request eviction overhead while keeping the instant-feedback
DX. Without the watcher, dev mode evicts and re-requires the controller files on every
request; production loads them once. A controller loaded with `requireController()` follows
the same rule: in development it is required again on every call, and in production it loads
once per process (up to 0.7.10 it was required again on every call there too).

> **Do not rely on module-level variables** in controller files or `controller.js` — they are
> evicted and re-required on each change, resetting any state they hold.

---

## Method index {#method-index}

Every public method on a controller instance, grouped by concern, with where it is
documented. Methods without a link are described here in one line.

**Responding**

- [`render`](#selfrenderdata) · [`renderWithoutLayout`](#selfrenderwithoutlayoutdata) · [`renderJSON`](#selfrenderjsondata) · [`renderTEXT`](#selfrendertextcontent) · [`renderStream`](#selfrenderstreamasynciterable-contenttype) · [`renderXML`](#selfrenderxmlxmlcontent-contenttype) — above.
- [`redirect`](#selfredirecturl-ignorewebroot) · [`throwError`](#selfthrowerrorres-code-err) · [`forward404Unless`](#selfforward404unlesscondition-req-res-next) — above.
- [`downloadFromLocal`](#selfdownloadfromlocalfilename) · [`downloadFromURL`](#selfdownloadfromurlurl-options-cb) — above.
- [`setEarlyHints`](#103-early-hints) · [`setPriority`](#response-priority) — above. `sendTrailers(fields)` — records opt-in HTTP/2 response trailers, best-effort, sent after the body by `renderJSON`, `renderStream`, `renderXML` and `render`. A field the HTTP/2 layer could not send is dropped when it is recorded, and the others are sent: a name that is not an HTTP token, a connection-specific name (`connection`, `upgrade`, `http2-settings`, `keep-alive`, `proxy-connection`, `transfer-encoding`, and `te` unless its value is `trailers`), a value that is neither a string nor a number, or a string value holding a character other than a tab, U+0020 to U+007E and U+0080 to U+00FF (a CR, a LF, a NUL or another control character, DEL, or a character above U+00FF). Names are sent lower-case. A HEAD and a 204 carry none, and neither does an answer `throwError()` gives. Through 0.7.8 no field arrived. An action that answers on `res.stream` itself calls `res.addTrailers(fields)` before `res.stream.respond()`: a `wantTrailers` listener of its own sends nothing.
- `setTemplate(file, ext)` — override the route's template path or extension at action time; the path must resolve inside the section's template root — [Templating](/templating).

**Request state**

- [`getConfig`](#configuration) · [`isLocalScope` / `isProductionScope`](#configuration) · [`isXMLRequest` / `isWithCredentials` / `isPopinContext`](#detecting-request-type) — above.
- `getRequestMethod()` / `setRequestMethod(method, conf)` — read or override the HTTP method the framework treats the current request as.
- `getRequestMethodParams()` / `setRequestMethodParams(params)` — read or override the parsed params held on `req[method]`.
- `getLocales(shortCountryCode)` — locale data for a short country code.
- `t(key, params, culture)` — translate, auto-bound to the request's culture — [Internationalisation](./i18n).
- `getFormsRules()` — the bundle's form validation rules — [Middleware](./middleware).

**Flow control**

- [`query`](#outgoing-requests) · [`pauseRequest` / `isHaltedRequest` / `resumeRequest`](#pausing-resuming-requests) · [`push`](#pushing-to-connected-clients) · [`forward`](#forwarding) — above.
- `requireController(namespace[, options])` — load another namespace controller in-process; without `options` it is built with the request's own, the object an action passes as `self._options` — [Middleware](./middleware).

**Jobs, events, health**

- [`startJob` / `inferAsync`](#async-actions) — above. `jobStatus(id, cb)` — read a job's state — [Async jobs](./async-jobs).
- `emitEvent(name, metadata)` — emit a named application event to the dev Inspector — [Inspector](./inspector).
- `getBundleStatus(req, res, next)` — a ready-made health-check action answering `{ status: 200, isAlive: true }`. `checkBundleStatus(bundle, cb)` — ping a sibling bundle's health-check and report its status.

**Files, storage, security**

- `store(target, files, cb)` — persist uploaded files — [File uploads](./file-uploads).
- `serveFromStorage(driverName, key, opts)` — serve an object from a storage driver — [Storage](./storage).
- `hasRole(role)` — `true` when the authenticated caller holds the role — [Route authorization](./route-authorization).
- `audit(action, data, cb)` — append an audit-trail record — [Audit trail](./audit-trail).

Not part of the public contract: the internal accessors `getRequestObject`, `getResponseObject`,
`getNextCallback` and `isCacheless`; `renderCustomError`, the error-page renderer that
`throwError()` delegates to.

---

## See also

- [Routing guide](./routing) — Declaring routes and mapping them to controller actions
- [Views and templates](./views) — Template rendering and the Swig template engine
- [Swig reference](/templating/swig) — Swig syntax, tags, filters, and API
- [Middleware guide](./middleware) — Code that runs between route matching and the controller
- [Async jobs](./async-jobs) — Run slow work (LLM calls, heavy reports) out-of-band with `self.startJob` / `self.inferAsync`
