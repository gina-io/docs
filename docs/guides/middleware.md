---
title: Middleware
sidebar_label: Middleware
sidebar_position: 4
description: How middleware works in Gina, the Node.js MVC framework — writing middleware functions, global vs per-route chains, bundle-local and shared resolution, and the done callback pattern.
level: intermediate
prereqs:
  - '[Controllers](/guides/controller)'
  - '[routing.json](/guides/routing)'
---

# Middleware

Middleware functions run between route matching and the controller action in a Gina bundle. They are the right place for cross-cutting concerns that span multiple routes: authentication, session enrichment, feature flags, maintenance mode checks, and anything else that should happen before a controller takes over. Middleware is configured per route in `routing.json` or globally via `routing.global.json`, and each function in the chain can either advance to the next step or terminate the request early.

---

## How it works

The middleware chain executes sequentially. Each function receives the request, response,
next, and a `done` callback. Calling `done(req, res, next)` advances to the next
middleware or, once the list is exhausted, dispatches to the controller action.

```mermaid
flowchart LR
    A["Route matched"] --> B

    subgraph B["Middleware chain"]
        direction LR
        B1["getProjectVersion<br/>(global)"] --> B2["maintenance.check<br/>(global)"]
        B2 --> B3["passport.authentificate<br/>(route)"]
    end

    B --> C["Controller action<br/>this.invoice()"]
    C --> D["self.renderJSON(data)"]
```

Any middleware can terminate the request at any point by calling `self.renderJSON()`,
`self.redirect()`, or `self.throwError()` instead of `done`. The controller action is
never reached in that case.

---

## Middleware files

A middleware is a constructor function that lives in its own directory under
`src/<bundle>/middlewares/` (bundle-local) or `shared/middlewares/` (shared):

```
src/frontend/middlewares/
  auth/
    index.js
  global/
    index.js

shared/middlewares/
  global/
    index.js
  maintenance/
    index.js
```

The dotted middleware name in `routing.json` maps to a directory path plus a
method name:

| `routing.json` value | File resolved | Method called |
|---|---|---|
| `"middlewares.auth.require"` | `middlewares/auth/index.js` | `require()` |
| `"middlewares.global.checkScope"` | `middlewares/global/index.js` | `checkScope()` |
| `"middlewares.passport.authentificate"` | `middlewares/passport/index.js` | `authentificate()` |

---

## Resolution order

For any given middleware path the framework checks:

1. **Bundle-local first** — `src/<bundle>/middlewares/<name>/index.js`
2. **Shared fallback** — `shared/middlewares/<name>/index.js`
3. If neither exists — **501 error** ("middleware not found")

If **both** a bundle-local and a shared file exist for the same path, the bundle-local
constructor **inherits from the shared one**. The local file can override specific
methods while everything else falls through to shared. See
[Bundle-local and shared middlewares](#bundle-local-and-shared-middlewares) below.

---

## Writing a middleware

A middleware file exports a plain constructor function. For each request the framework
constructs an instance of it, as `new Middleware()` would, and then calls the method whose
name matches the last segment of the dotted path.

```js
// src/frontend/middlewares/auth/index.js

function AuthMiddleware() {
  var self = this;

  this.require = function(req, res, next, done) {
    if (!req.session || !req.session.user) {
      var conf     = self.getConfig();
      var loginUrl = conf.hostname + '/login';
      return self.redirect(loginUrl, true);
    }

    done(req, res, next);
  };
}

module.exports = AuthMiddleware;
```

Use it on a route:

```json
{
  "dashboard": {
    "url": "/dashboard",
    "param": { "control": "home" },
    "middleware": [
      "middlewares.auth.require"
    ]
  }
}
```

---

## Function signature

Every middleware method receives four arguments:

```js
this.methodName = function(req, res, next, done) {
  // req  — HTTP request object (same reference throughout the chain)
  // res  — HTTP response object
  // next — framework next(), rarely called directly
  // done — call this to advance to the next middleware or controller action
};
```

Call `done(req, res, next)` to continue the chain. To terminate early, call one of
the controller methods instead:

```js
// src/shared/middlewares/maintenance/index.js

function MaintenanceMiddleware() {
  var self = this;

  this.check = function(req, res, next, done) {
    var conf = self.getConfig();

    if (conf.maintenanceMode === true) {
      if (self.isXMLRequest()) {
        return self.renderJSON({ status: 503, message: 'Under maintenance.' });
      }
      return self.throwError(res, 503, new Error('Under maintenance.'));
    }

    done(req, res, next);
  };
}

module.exports = MaintenanceMiddleware;
```

Middleware methods can also be `async`:

```js
this.checkScope = async function(req, res, next, done) {
  var result = await someAsyncCheck();
  if (!result) return self.redirect('/login', true);
  done(req, res, next);
};
```

If the promise an `async` method returns rejects, the framework answers the request with a 500
that names the middleware: the client gets an `#ERRREF` correlation reference, and the detail
goes to the server log. Catch the errors you can recover from inside the method.

---

## Available methods

Every middleware gets the same methods as a controller action. They are the methods of the
request being served: the instance is constructed for that request on a prototype layer of
its own, so the methods are reachable from the constructor body and still answer that
request after an `await` or in a callback. Nothing is written onto your class.

| Method | Description |
|---|---|
| `self.getConfig(key)` | Read bundle configuration (`settings.json`, `app.json`, etc.) |
| `self.getLocales([languageCode])` | Return the locales of the request's resolved language, or of the language code given |
| `self.getFormsRules()` | Return the form validation rules the client selected (see [below](#reading-form-validation-rules)) |
| `self.render(data)` | Render an HTML response and terminate the request (see [Rendering a template from a middleware](#rendering-a-template-from-a-middleware)) |
| `self.renderJSON(data)` | Render a JSON response and terminate the request |
| `self.renderWithoutLayout(data)` | Render the current view without its layout and terminate the request |
| `self.redirect(url, permanent)` | Issue a redirect and terminate the request |
| `self.throwError(res, code, err)` | Send an error response |
| `self.isXMLRequest()` | True when the request has `X-Requested-With: XMLHttpRequest` |
| `self.isWithCredentials()` | True when the request sends credentials |
| `self.isCacheless()` | True in the development environment (`NODE_ENV_IS_DEV` is `true`) |
| `self.isHaltedRequest([session])` | True when a request was paused (see below) |
| `self.pauseRequest(data[, requestStorage])` | Snapshot the current request for later resumption |
| `self.resumeRequest([requestStorage])` | Replay a paused request |
| `self.query(...)` | Run a model query |
| `self.requireController(ns[, opts])` | Load another namespace's controller for this request; without `opts` it is built with the request's own options (a middleware has no `self._options` to pass) |
| `self.checkBundleStatus(bundle[, cb])` | Ping another bundle's health check; `cb(err, { isAlive })`, or a promise when `cb` is omitted |

The `pauseRequest` / `resumeRequest` / `isHaltedRequest` trio is covered in full — with the
login-replay flow and a worked example — in
[Pausing and resuming requests](/guides/controller#pausing-resuming-requests).

### Reading configuration efficiently

Middleware instances are **constructed once per request**, for every middleware in the
matched route's chain. Anything in the constructor body therefore runs on every request
that matches the route — before the framework even knows which of your methods it will
call.

`getConfig()` returns a **private copy-on-write view** of the configuration rather than a
deep copy: reads pass straight through to the live configuration at no copy cost, a write
lands in the view's own overlay — it never reaches the live configuration, and no other
call sees it — and the first enumeration of a node (`Object.keys`, `JSON.stringify`,
`for…in`, spread) copies that subtree once. A constructor-body read therefore costs
microseconds rather than a whole-configuration copy. Two rules still follow, for clarity
more than cost:

**1. Read configuration inside the method that uses it, not in the constructor.**

```js
// ✅ read where it is used
function AuthMiddleware() {
  var self = this;

  this.require = function(req, res, next, done) {
    var security = self.getConfig('security');
    // …
  };
}

// ❌ read at construction time, for every method, used or not
function AuthMiddleware() {
  var self     = this;
  var security = self.getConfig('security');   // runs at construction time

  this.require = function(req, res, next, done) { /* … */ };
}
```

Every example in this guide follows the first shape.

**2. Prefer the named form.** `getConfig('security')` views just that section; the bare
`getConfig()` views the **whole** bundle configuration — routing, templates, forms, locales
and app settings together — and is the only form that carries the proxy-aware host pair
(below).

:::note When you do need the bare form
`getConfig()` is currently the only accessor that resolves `hostname` and `host` against
the **per-request** proxy classification (an `X-Forwarded-*` fronted request sees the
public host, not the internal one). A named call does not carry that pair. So if you need
the proxy-aware host, call `getConfig()` — inside the method, once, and reuse the value
for the rest of that call.
:::

:::info What a view cannot do
Three things a deep copy allowed do not work on a node you have **not** enumerated yet:
`structuredClone(conf)` throws a `DataCloneError`; `Object.freeze(conf.section)` /
`Object.seal` throw a `TypeError` (they would freeze the live object — enumerate the parent
first, and the section is a plain copy you can freeze); and `console.log(conf)` /
`util.inspect` print the live values rather than your writes (property reads and
`JSON.stringify` are always truthful). A bundle whose code relies on one of them opts back
into deep copies with `settings.json > controller.getConfig.mode: "clone"`.
:::

The view also keeps the configuration's `settings` and `content.settings` as the same
object, which the deep copy silently split into two.

A view is cheap, but a chain still constructs every middleware per request — see the note
under [Bundle-local and shared middlewares](#bundle-local-and-shared-middlewares) for the
case that multiplies construction.

### Reading form validation rules

`self.getFormsRules()` takes **no arguments**. It returns a rule set from the
bundle's `forms.rules`, selected by the form id the **client** sent with the
request — the caller does not choose it:

- The id is read from the `X-Gina-Form-Id` request header, and only when
  `X-Gina-Form-Rule` is sent as well. `X-Gina-Form-Id` on its own selects
  nothing.
- When neither header is sent, the method returns an empty object (`{}`),
  silently.
- When the id names a form the bundle has no rules for, it also returns `{}` and
  logs a warning naming the id it could not resolve. It does not throw in either
  case.
- `self.query()` forwards the client's `X-Gina-Form-*` headers on to the bundle
  it calls, so the same client-sent id also selects rules in the downstream
  bundle.

Because the selection is client-driven and an unmatched id yields an empty rule
set, treat the return value as *the rules the client asked for* — not as a gate.
An empty rule set gives the rule engine nothing to check, so nothing is
rejected. For re-validating a posted body on the server, see
[Server-side validation](/guides/forms-and-validation#server-side-validation): a
route that declares a DTO (`param.dto`) has its body checked before the action
runs. No method re-runs the rule engine on demand, so any other check belongs in
your action.

### Rendering a template from a middleware

`self.render(data)` renders the route's template as an action's render does: your data is
`page.data`, and `page.environment` carries the same values. Since `0.7.6` the template also
sees the filters, tags and extensions your bundle registers in `controllers/setup.js`, from
the first request after a boot.

The router runs `setup.js` only for a request that reaches a controller action, after the
route middlewares. A swig render now runs `setup.js` itself on its template engine when that
engine has not run it yet, with the members the router hands it (`this.engine`,
`this.getConfig`, …); an action request still runs it once. Before `0.7.6`, a template a
middleware rendered answered a `500` `Invalid filter` until a request had reached an action
in the same process, and on every request when the route's middleware renders them all, such
as a login or maintenance wall. With Nunjucks (`render.engine: "nunjucks"`), a render already
ran `setup.js` itself.

Two consequences for `setup.js`: register synchronously, because a render does not wait for a
promise it returns; and expect it to run for a request a middleware refuses with a render
(the login wall's request, with its own `req`), where before it ran only for a request that
reached an action. A bundle filter named like one of gina's own (`nl2br`, `getUrl`, …) still
loses to gina's.

---

## Configuring middlewares on routes

Add middlewares to a route's `middleware` array in `routing.json`. They execute
in the order listed:

```json
{
  "account-password-update": {
    "namespace": "account",
    "url": "/account/password",
    "method": "PUT",
    "param": { "control": "passwordUpdate" },
    "middleware": [
      "middlewares.passport.authentificate",
      "middlewares.global.requirePasswordCheck"
    ]
  }
}
```

The full chain for this route is:

```
[global middlewares] → passport.authentificate → global.requirePasswordCheck → account#passwordUpdate
```

---

## Attaching data to `req`

Middlewares commonly enrich `req` with helpers or data so downstream middlewares
and controllers can use them without repeating the same checks:

```js
// src/auth/middlewares/global/index.js

var lib     = require('gina').lib;
var routing = lib.routing;

function GlobalMiddleware() {
  var self = this;

  this.checkScope = async function(req, res, next, done) {
    var conf = self.getConfig();

    // Attach a helper function once — idempotent across the chain
    if (typeof req.isAllowedForScope === 'undefined') {
      req.isAllowedForScope = function() {
        var property = 'scope';
        var sess = this;
        if (!sess._passport && typeof sess.session !== 'undefined') {
          sess = sess.session;
        }
        return (sess[property] || (sess.session && sess.session[property])) ? true : false;
      };
    }

    // The login-to-scope route itself must not be gated
    if (/^login-to-scope@/i.test(req.routing.rule) || /^login@/i.test(req.routing.rule)) {
      return done(req, res, next);
    }

    if (!req.isAllowedForScope()) {
      var scopeUrl = routing.getRoute('login-to-scope@auth', {
        scope: process.env.NODE_SCOPE
      }).toUrl();
      return self.redirect(scopeUrl, true);
    }

    done(req, res, next);
  };
}

module.exports = GlobalMiddleware;
```

Any controller or later middleware on the same request can now call
`req.isAllowedForScope()` without knowing how the check works.

---

## Global middlewares

`routing.global.json` defines middlewares that run on **every route** in the bundle.

```json
{
  "middleware": [
    "middlewares.global.getProjectVersion",
    "middlewares.maintenance.check"
  ]
}
```

The file lives at:

- `shared/config/routing.global.json` — applies to all bundles in the project
- `src/<bundle>/config/routing.global.json` — applies to one bundle only

Global middlewares are **prepended** to every route's own list. A route that declares
`"middlewares.passport.authentificate"` produces this chain at runtime:

```
getProjectVersion → maintenance.check → passport.authentificate → controller action
```

To protect every route in a bundle, add the middleware to `routing.global.json`.
To protect only specific routes, add it to those routes' `middleware` arrays.

---

## Bundle-local and shared middlewares

When both a bundle-local and a shared file exist for the same middleware path, the
framework merges them using prototype inheritance — the bundle-local constructor
inherits from the shared one:

```mermaid
flowchart TD
    A["shared/middlewares/global/index.js<br/>getProjectVersion()<br/>checkHost()<br/>checkScope()<br/>requirePasswordCheck()"]
    B["src/auth/middlewares/global/index.js<br/>checkScope()   ← overrides shared"]
    C["Resolved GlobalMiddleware for auth bundle<br/>getProjectVersion()  → from shared<br/>checkHost()         → from shared<br/>checkScope()        → from auth-local<br/>requirePasswordCheck() → from shared"]

    A -->|"inherits(local, shared)"| C
    B --> C
```

This means:

- Methods defined only in **shared** are available as-is.
- Methods defined only in **bundle-local** are added on top.
- Methods defined in **both** use the bundle-local version.

:::caution Both constructors run, on every request
Inheritance composes the two constructors: instantiating the resolved middleware calls the
**shared** constructor body and then the **bundle-local** one. Since middlewares are
constructed once per request, any work placed in either constructor is paid twice per
request for an inherited middleware.

Keep both constructor bodies to method definitions only, and read configuration inside the
methods — see [Reading configuration efficiently](#reading-configuration-efficiently).
:::

A typical pattern is to write the general logic in shared and override only what
differs per bundle:

```js
// shared/middlewares/global/index.js — general version

function GlobalMiddleware() {
  var self = this;

  this.getProjectVersion = function(req, res, next, done) {
    res.setHeader('X-Version', '3.0.0');
    done(req, res, next);
  };

  this.checkScope = function(req, res, next, done) {
    // Default scope check — works for most bundles
    if (req.session && !req.session.scope) {
      return self.redirect('/login-to-' + process.env.NODE_SCOPE, true);
    }
    done(req, res, next);
  };

  this.requirePasswordCheck = async function(req, res, next, done) {
    // Shared password confirmation logic used by multiple bundles
    if (!req.isAuthenticated()) {
      return self.throwError(res, 401, new Error('Not authenticated'));
    }
    done(req, res, next);
  };
}

module.exports = GlobalMiddleware;
```

```js
// src/auth/middlewares/global/index.js — auth bundle override

function GlobalMiddleware() {
  var self = this;

  // Override checkScope with auth-specific logic that also attaches
  // req.isAllowedForScope, req.scopeIn, and req.scopeOut helpers,
  // and excepts the login routes from the scope gate.
  this.checkScope = async function(req, res, next, done) {
    if (typeof req.isAllowedForScope === 'undefined') {
      req.isAllowedForScope = function() { /* ... */ };
    }
    if (typeof req.scopeIn === 'undefined') {
      req.scopeIn = function(scope, options, cb) { /* ... */ };
    }

    if (/^login-to-scope@/i.test(req.routing.rule) || /^login@/i.test(req.routing.rule)) {
      return done(req, res, next);
    }

    if (!req.isAllowedForScope()) {
      return self.redirect('/login-to-' + process.env.NODE_SCOPE, true);
    }

    done(req, res, next);
  };

  // getProjectVersion and requirePasswordCheck are inherited from shared —
  // no need to redeclare them here.
}

module.exports = GlobalMiddleware;
```

When you reference `"middlewares.global.checkScope"` from the `auth` bundle, the
auth-local `checkScope` runs. When you reference `"middlewares.global.requirePasswordCheck"`
from the same bundle, the shared version runs because auth-local does not define it.

---

## See also

- [Routing guide](./routing) — Declaring routes and attaching middleware
- [Rendering a template from a middleware](#rendering-a-template-from-a-middleware) — What a middleware's `self.render()` sees
- [Views and templates](./views) — Templates, layouts and the data a template reads
- [Routing API reference](/api/routing) — `getRoute()` for building redirect URLs inside middlewares
