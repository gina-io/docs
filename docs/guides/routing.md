---
title: Routing
sidebar_label: Routing
sidebar_position: 1
description: How Gina routes HTTP requests — URL patterns, parameter validation, namespaces, scopes, query timeouts, global middleware, and reverse routing via routing.json.
level: beginner
prereqs:
  - '[Projects and bundles](/concepts/projects-and-bundles)'
  - '[Controllers](/guides/controller)'
---

# Routing

Every HTTP request that arrives at a bundle is matched against that bundle's routing table.
Routes are declared in `src/<bundle>/config/routing.json` — they are not registered in code.
The router evaluates rules in order, checking scope, URL pattern, parameter requirements, and HTTP method before handing execution to the matched controller action through the middleware chain.

---

## How it works

When a request arrives, the router tests the routes in declaration order, skipping those
whose URL pattern cannot match the request's path. The first rule whose URL pattern,
requirements, HTTP method, and scope all match wins. The matched route's middleware list
(global middlewares prepended, then route-specific) executes sequentially before the
controller action is called.

```mermaid
flowchart LR
    A["HTTP request"] --> B

    subgraph B["Router — match"]
        direction TB
        B1["filter by scope"] --> B2["match URL pattern"]
        B2 --> B3["validate requirements"]
        B3 --> B4["check HTTP method"]
    end

    B --> C

    subgraph C["Middleware chain"]
        direction LR
        C1["global middlewares<br/>(routing.global.json)"] --> C2["route middlewares<br/>(routing.json)"]
    end

    C --> D["controller action<br/>this.methodName()"]
    D --> E["self.render()<br/>self.renderJSON()<br/>self.throwError()"]
```

Matched route metadata is available on every request as `req.routing`.

---

## Basic example

Given this route in `src/frontend/config/routing.json`:

```json
{
  "home": {
    "url": "/",
    "param": {
      "control": "home"
    }
  }
}
```

A `GET /` request on the `frontend` bundle calls `this.home(req, res, next)` in
`controllers/controller.js`.

---

## Route fields

Each key in `routing.json` is a **rule name** (e.g. `"home"`, `"invoice"`). The framework
appends `@<bundle>` internally — `"home"` becomes `"home@frontend"` — so rule names are
unique across the project.

```json
{
  "rule-name": {
    "url": "/path/:param",
    "method": "GET",
    "namespace": "account",
    "requirements": {
      "param": "/^[a-z]+$/i"
    },
    "param": {
      "control": "methodName",
      "file": "template/path",
      "title": "Page title",
      "param": ":param"
    },
    "middleware": [
      "middlewares.passport.authentificate"
    ],
    "scopes": ["production", "beta"],
    "queryTimeout": "30s",
    "cache": {
      "type": "memory",
      "ttl": 3600
    }
  }
}
```

| Field | Required | Default | Description |
|---|:---:|---|---|
| `url` | — | `/<rule-name>` | URL pattern. Supports `:param` and multiple URLs (comma-separated) |
| `method` | — | `"GET"` | HTTP method(s). Comma-separated for multiple: `"GET, POST"` |
| `namespace` | — | — | Maps to `controller.<namespace>.js` and the views subdirectory |
| `requirements` | — | — | Regex or validator constraints per URL parameter |
| `param.control` | ✓ | — | Controller method to invoke — on a [fast-lane](./fast-lane.md) route, the function the lane module exports |
| `param.lane` | — | — | Serve the route through the [fast lane](./fast-lane.md): a module under the bundle's `lanes/` directory answers it, without a controller |
| `param.file` | — | rule name | Template path relative to the namespace views dir. It must resolve inside the section's template root. A `:placeholder` in it takes the URL value when it is a segment of the route's `url`, otherwise the query or body value of that name |
| `param.section` | — | — | Auto-promoted to `page.section` for sub-section dispatch — a single template fans out to per-section partials based on the matched route |
| `param.title` | — | rule name | Page title — lands on `page.view.title` (the browser-tab title). Applied verbatim; the stripped route name is the fallback when omitted, and a controller-set `data.page.view.title` wins |
| `param.dto` | — | — | DTO name validating the request payload before the action (422 on failure, coerced payload + `req.dto` on success). See [Route DTOs](./dtos.md) |
| `param.responseDto` | — | — | DTO name shaping 2xx JSON responses (`.exclude()`d fields never serialise). See [Route DTOs](./dtos.md) |
| `middleware` | — | `[]` | Middleware chain to run before the controller action |
| `scopes` | — | `[current scope]` | Scopes where this route is active |
| `queryTimeout` | — | `10s` | Timeout budget for outgoing sub-requests made from this route's controller action via `self.query()`. Accepts a duration string (`"30s"`, `"500ms"`) or milliseconds as a number. Used as a fallback when no timeout is set explicitly in the `query()` call |
| `cache` | — | — | Response cache strategy. See [Caching](./caching.md) for the full field reference. |
| `negotiate` | — | `false` | Serve this route as a layoutless fragment when the request asks for one. See [Content negotiation](#content-negotiation) |
| `culturePrefix` | — | `false` | Take `req.culture` from the URL segment bound to `param.culture` (`"culture": ":culture"`). See [Locale negotiation](/guides/i18n#locale-negotiation--reqculture) |
| `_comment`, `_sample` | — | — | Developer notes, ignored by the framework |

Every route needs a `param` block with `control`. Since 0.7.11 a route whose `param` block is
missing or `null` stops the bundle's boot with an error that names the route, written to
stderr before the process exits with code 1:

```
[about@frontend] Bad routing syntax: the route has no `param` block; `param.control` is required
```

Up to 0.7.10 the boot stopped on an uncaught
`TypeError: Cannot read properties of undefined (reading 'control')` that named neither the
route nor the block.

---

## URL patterns

### Static URL

```json
"about": {
  "url": "/about",
  "param": { "control": "about" }
}
```

### Parameterized URL

Parameters start with `:`, followed by a name of letters, digits and underscores (`:id`, `:lang_code`). Declare the binding in `param` using `"<key>": ":<key>"` — this is what tells the router to capture the URL segment into `req.params.<key>` and into the method's own object (`req.get.<key>` on a GET, `req.delete.<key>` on a DELETE, `req.put.<key>` on a PUT, and so on). `req.params` is set for every method; on a `DELETE` route whose `requirements` put a regex on each placeholder it was left unset before 0.7.6. A query or body key of the same name does not replace it: since 0.7.6 the method's object holds the URL value on every request (see [URL parameters](/guides/controller#url-parameters)).

```json
"invoice": {
  "url": "/invoice/:id",
  "param": {
    "control": "get",
    "id": ":id"
  }
}
```

```js
// In the controller:
this.get = function(req, res, next) {
  var id = req.params.id;  // or req.get.id on GET requests
  // ...
};
```

A parameter's name ends at the first character that is not a letter, a digit or an underscore: `"url": "/:lang-code/home"`
is read as the parameter `:lang`, a binding under `lang-code` is never filled, and the route matches only when `param`
also binds `lang`. Up to 0.7.12 a `DELETE` route with `requirements` read the whole segment as the name instead.
Text after the name in its segment is not compared:
`"url": "/feed/:id.json"` matches `/feed/42` as well as `/feed/42.json`, where `req.params.id` is `42.json`, and a
requirement on `id` tests that whole value. Write `:lang_code` instead. Since 0.7.12 a bundle warns once at boot, in one `[CONFIG][loadBundleConfig]` line,
about each URL segment that holds a parameter followed by such a character; nothing is rewritten for you. Text before a
parameter in its segment is not compared either: see [Inline parameters](#inline-parameters).

A URL segment holds one parameter. A segment with two or more (`"url": "/range/:from-:to"`) never matches a value: a
request matches it only by carrying its text as written. Since 0.7.13 a bundle warns once at boot, in one
`[CONFIG][loadBundleConfig]` line, about each such segment; give each parameter a segment of its own (`"/range/:from/:to"`).

:::note `req.params` vs `req.routing.param`
`req.params.<key>` holds the **actual URL value** captured at request time (e.g. `"abc-123"`).

`req.routing.param` is the **raw routing config** for this request — it contains the placeholder declaration (`":id"`) and static values you set in `routing.json` (e.g. `"code": 302`). Use it to read static routing metadata; never use it to read URL parameter values.

Bind a URL segment under a name gina does not read as configuration. A key such as `code` (the [redirect status](#redirect-routes)) or `section` (see [Section dispatch](#section-dispatch)) keeps the placeholder text in `req.routing.param`, so `"code": ":code"` hands gina `":code"` as its redirect status: since 0.7.11 that answers `301` and logs a warning; up to 0.7.10 every redirect reading that route failed. Bind the segment under another name, such as `"url": "/item/:itemCode"` with `"itemCode": ":itemCode"`.

The keys gina reads as configuration are `control`, `lane`, `dto`, `responseDto`, `requireAuth`, `public`, `roles`, `policy`, `messageValidator`, `wsHandler`, `wsOptions`, `code`, `route`, `url`, `urlIndex`, `keep-params`, `ext`, `section`, `isPopinContext`, `ignoreWebRoot`, `project`, `hostname`, `port` and `method`. A placeholder written in `path`, `namespace`, `title` or `file` takes the URL value, and on a route with `culturePrefix`, `culture` takes the URL value of its segment. Since 0.7.11 a bundle warns once at boot, in one `[CONFIG][loadBundleConfig]` line, listing each route that binds a placeholder under one of those keys; nothing is rewritten for you. A route whose action never redirects is listed too when it binds `code`, so rename that binding as well.
:::

### Multiple URLs

Comma-separate URLs to map several paths to the same controller method:

```json
"help": {
  "url": "/help, /aide",
  "param": { "control": "help" }
}
```

Both `/help` and `/aide` resolve to the same action. `req.routing.url` reflects
the URL that actually matched.

When you build a URL for such a rule with
[`lib.routing.getRoute()`](#reverse-routing--libroutinggetroute), pass
`urlIndex` as its third argument to name the URL to compose (0-based); the
`getUrl` template filter takes no `urlIndex`. Without it, gina composes the
first URL whose placeholders all receive a value,
preferring among those the URL that uses the most values; when no URL is
complete, the URL that receives the most values. Ties go to the first URL, so
`getRoute('help')` composes `/help`. A value whose placeholder is only in
another URL goes to the query string.

```mermaid
flowchart LR
  A["getRoute(rule, params, urlIndex)"] --> B{"urlIndex given?"}
  B -- yes --> C["the URL it names<br/>(an index that names no URL throws)"]
  B -- no --> D{"a URL whose placeholders<br/>all receive a value?"}
  D -- yes --> E["among them, the one that uses<br/>the most values (ties: the first)"]
  D -- no --> F["the URL that receives the<br/>most values (ties: the first)"]
```

Before 0.7.5, `getRoute()` composed the first URL unless `urlIndex` was given and
no placeholder was filled.

### Inline parameters

A parameter takes its whole URL segment: text written next to it in the same segment is
neither compared nor removed. `"url": "/articles/page:number"` reads as `/articles/:number`:
`/articles/page3` gives `number` the value `page3`, `/articles/42` gives it `42`, and a
requirement tests that whole value, so with `"number": "/^[0-9]+$/"` the route answers
`/articles/42` and never `/articles/page3`. On a `DELETE` route with `requirements`, such a
segment is compared as written: the route matches only a request that carries `page:number`
itself, and binds nothing. Write the fixed text as its own segment:

```json
"pagination": {
  "url": "/articles/page/:number",
  "requirements": {
    "number": "/^[0-9]+$/"
  },
  "param": {
    "control": "list",
    "number": ":number"
  }
}
```

`/articles/page/3` sets `req.params.number` (and `req.get.number`) to `"3"`. Since 0.7.12 a bundle
warns once at boot, in one `[CONFIG][loadBundleConfig]` line, about each URL segment that holds
text before a placeholder its route binds; nothing is rewritten for you. Up to 0.7.11 this section
showed `"/articles/page:number"` as a pattern that reads `3` from `/articles/page3`; it never did.

---

## HTTP methods

Set `method` to one or more HTTP verbs (comma-separated). Default is `"GET"`.

```json
"login": {
  "url": "/login",
  "method": "GET, POST",
  "param": { "control": "login" }
}
```

In the controller, the same method handles both verbs. Use `req.method` or the
presence of posted data to branch:

```js
this.login = function(req, res, next) {
  if (req.post && req.post.count() > 0) {
    // Handle form submission
    var credentials = req.post;
    // ...
  } else {
    // Render the login form
    self.render({ title: 'Log in' });
  }
};
```

### Separate routes per method (REST style)

Two routes on the same URL with different methods are fully supported. The router
scans all routes and picks the first one whose URL **and** method both match:

```json
"list-notes": {
  "namespace": "content",
  "method": "GET",
  "url": "/notes",
  "param": { "control": "list" }
},
"create-note": {
  "namespace": "content",
  "method": "POST",
  "url": "/notes",
  "param": { "control": "create" }
}
```

`PUT /notes` gets a **404**, the same answer as an unknown URL: each of the two rules
declares a single method other than `PUT`, and the router skips such a rule before it
compares URLs. A **405** (`Method Not Allowed`) comes only from a rule that declares
several methods (`"method": "GET,POST"`), when its URL matches and the request's method
is not in its list; it carries an `Allow` header naming the methods the URL does serve.
Every rule that serves `GET` also serves `HEAD`, whatever its URL shape. The `GET`
action runs, with `req.get` set to the same object as `req.head`, so it reads the URL
and query parameters as it does for a `GET`; `req.method` stays `HEAD`, and the
response carries the headers without the body.

Since 0.7.14, a request whose method Node's HTTP parser does not accept, one that
[`http.METHODS`](https://nodejs.org/api/http.html#httpmethods) does not list, gets a
**501** (`Not Implemented`) before any rule is compared. Only an HTTP/2 client can send
such a method: over HTTP/1.1, Node answers it with a 400 before the request reaches gina.

:::warning namespace is required
Without `"namespace"`, the router looks in `controller.js` instead of
`controller.content.js`. If your action is defined in a namespace controller,
omitting `namespace` silently routes to the wrong file and you will get a
"control not found" error.
:::

### A `GET` on a `DELETE` route

The [popin](/guides/popin) and link plugins send an anchor's request as a `GET`. So
that a delete link needs no client code, a route declared `"method": "DELETE"` also
serves such a `GET`, and the action sees `req.method` as `DELETE`. The router grants
this only to an XHR (`X-Requested-With: XMLHttpRequest`, which both plugins send) that
is not a browser cross-origin request: the browser's `Sec-Fetch-Site` must be
`same-origin` or `none`, and an `Origin` that differs from the host is refused. Any other
`GET` answers `404` on a URL whose only route is `DELETE`, and `405` on a route whose
method list includes `DELETE`. From your own client code, send a real `DELETE`, for
example `fetch(url, { method: 'DELETE' })`.

The override reaches a static URL, or a parameterised URL whose key carries a
[requirement](#requirements).

---

## Requirements

Requirements validate URL parameter values before the route is considered a match.
A route whose requirements fail is skipped, as if it did not exist — the router
moves on to the next candidate. The values a skipped route bound from the URL do
not stay on the request either: `req.params` and the method's data (`req.get`,
`req.post`, …) are as they were before it was tried, also when
[`lib.routing.getRouteByUrl()`](/api/routing#getRouteByUrl) resolves a URL for
you, as `self.redirect()` does.

### Regex requirements

The value must start with `/` and follow regex literal syntax (pattern between
slashes, flags after the last slash):

```json
"invoice": {
  "url": "/invoice/:id",
  "requirements": {
    "id": "/^[0-9a-f]{8}-[0-9a-f]{4}-[1-5][0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i"
  },
  "param": {
    "control": "get",
    "id": ":id"
  }
}
```

```json
"docs": {
  "url": "/docs/:topic",
  "requirements": {
    "topic": "/^(intro|quickstart|reference)$/i"
  },
  "param": {
    "control": "docs",
    "topic": ":topic"
  }
}
```

`/docs/intro` matches. `/docs/pricing` does not — the router tries the next route.

A route may put a requirement on some of its placeholders only: a placeholder without one
accepts any non-empty segment, as long as `param` binds it. (On a `DELETE` route that was not so
before 0.7.6 — a `DELETE` route whose requirements covered only some of its placeholders never
matched — and from 0.7.6 to 0.7.12 a `DELETE` route accepted such a placeholder without the
binding too.)

A requirement does not replace the binding: a placeholder that `param` does not bind makes the
route match nothing, with or without a requirement. (Up to 0.7.12, on a `DELETE` route, a regular-expression
requirement that accepted the segment let such a placeholder match, and its value reached
`req.delete` only, never `req.params`.)

:::warning A regex requirement is a partial match — anchor it
The pattern is tested against the parameter value with `RegExp#test`, which succeeds when the
value only *contains* a match: `"/[0-9]+/"` accepts `123abc`. Anchor the pattern at both ends —
`"/^[0-9]+$/"` — so it constrains the whole value. With alternatives, anchor each one:
`"/^(draft|[0-9]+)$/"` or `"/(^draft$|^[0-9]+$)/"`, never `"/^draft|[0-9]+$/"`. Write an intended
partial match in full (`"/^pk_.*$/"`), and do not use the `m` flag: it lets `^` and `$` match at a
line break inside the value.

Since 0.7.0 a bundle warns once at boot, in one `[CONFIG][loadBundleConfig]` line, listing its
regex requirements that are not anchored at both ends. Nothing is rewritten for you.
:::

:::note Requirements check incoming requests only
Requirements are applied when a request is matched, not when you build a URL. `lib.routing.getRoute()`,
its `toUrl()` and the `getUrl` template filter put path parameter values into the URL as given — no
encoding and no requirement check. Build URLs from trusted values, or encode them yourself.
:::

### Validator requirements

Use `validator::{ ... }` for semantic validation. Keys are validator rule names;
array values are passed as arguments:

```json
"account-email-update": {
  "url": "/account/email",
  "method": "PUT",
  "requirements": {
    "email": "validator::{ isRequired: true, isEmail: true }"
  },
  "param": { "control": "emailUpdate" }
}
```

Available rule names mirror the gina form-validator `is*` family — including
`isRequired`, `isString`, `isInteger`, `isFloat`, `isNumber`, `isEmail`,
`isBoolean`, `isDate`, and `isInList` (closed-set membership; values that are
not strict-equal to any list member are rejected):

```json
"webhook-event": {
  "url": "/webhook",
  "method": "POST",
  "requirements": {
    "event": "validator::{ isRequired: true, isString: true, isInList: [\"received\", \"processed\", \"failed\"] }"
  },
  "param": { "control": "ingest" }
}
```

If a requirement value starts with neither `/` nor `validator::`, the bundle fails
to start with a configuration error.

:::note Requirements run only on routes whose URL could match
Since 0.7.0 a route whose URL pattern cannot match the request's path is skipped
before its requirements are evaluated, so its `validator::` rules do not run for that
request: a validator that throws no longer answers a request aimed at another route
with a `500`, and a `query` rule no longer calls its backend for it. Every route is
still tested for the root path and for a path ending in `/` or holding `//`; and a
route with two or more requirements that are not bound to a whole `:key` segment of
its `url` is tested for every request.
:::

:::tip Same rules, client and server
The `is*` names here are the same rules that power client-side form validation.
See [Forms and Validation](./forms-and-validation) for the browser side, and the
[Validation rules reference](/reference/validation-rules) for every rule's
signature, arguments, and default message.
:::

---

## Namespaces

The `namespace` field does two things:

1. **Routes to a named controller file.** `"namespace": "account"` loads
   `controllers/controller.account.js` instead of `controllers/controller.js`.
   Dot notation (`"account.settings"`) maps to `controller.account.settings.js`.
2. **Sets the views subdirectory.** Templates are resolved from `templates/<namespace>/`
   by default.

```json
"account-settings": {
  "namespace": "account",
  "url": "/account/settings",
  "param": {
    "control": "settings",
    "file": "settings/index"
  }
}
```

```js
// controllers/controller.account.js
var AccountController = function() {
  var self = this;

  this.settings = function(req, res, next) {
    self.render({ title: 'Account settings' });
    // renders templates/account/settings/index.html
  };
};
module.exports = AccountController;
```

When a namespace controller exists, the inheritance chain is:
`NamespaceController → MainController (controller.js) → SuperController`.
Without a namespace: `Controller (controller.js) → SuperController`.

---

## Section dispatch

When a single template fans out to per-section partials based on the matched route, declare the section in `param.section` — the framework auto-promotes it to `page.section` for the template, so the controller doesn't have to set `data.page.section` itself.

```json title="config/routing.json"
"account-billing": {
  "namespace": "account",
  "url": "/account/billing",
  "param": {
    "control": "get",
    "file": "index",
    "section": "billing"
  }
},
"account-profile": {
  "namespace": "account",
  "url": "/account/profile",
  "param": {
    "control": "get",
    "file": "index",
    "section": "profile"
  }
}
```

The shared `index.html` composes the include path from `page.section`:

```swig title="templates/account/index.html"
{% set t = './includes/' + page.section + '.html' %}
{% include t %}
```

Both routes render `templates/account/index.html`, but include `templates/account/includes/billing.html` for the first and `templates/account/includes/profile.html` for the second.

---

## Webroot

The bundle's webroot is automatically prepended to every URL. Configure it in
`src/<bundle>/config/settings.json`:

```json
{
  "server": {
    "webroot": "/dashboard"
  }
}
```

With this setting, `"url": "/account/settings"` becomes `/dashboard/account/settings`
in the HTTP server. Use `param.ignoreWebRoot: true` to opt out for a specific route:

```json
"healthcheck": {
  "url": "/_health",
  "param": {
    "control": "healthcheck",
    "ignoreWebRoot": true
  }
}
```

---

## Redirect routes

Redirect a URL to another path using `param.path`. An optional `param.code` sets
the status code: `301`, `302`, `303`, `307` or `308` (default: `301`). Since 0.7.11 any other
value answers `301` and logs a warning once per route; up to 0.7.10 it was passed on as it was,
and a value Node refuses as a status answered `500`.

In the `dev` environment and on reverse-proxied requests, redirect responses carry
`Cache-Control: no-cache, no-store, must-revalidate` so browsers never cache them —
see the [controller guide](/guides/controller) for details. On direct production
requests a `301` remains cacheable as usual.

```json
"docs-redirect": {
  "url": "/documentation",
  "param": {
    "control": "redirect",
    "path": "/documentation/",
    "code": 301,
    "keep-params": false
  }
}
```

:::note A rule on a URL that ends with `/` or with a file extension
Static files come first. A URL that ends with `/` (the webroot excepted), or with an extension that Gina knows,
such as `/old.html`, is looked up as a file. When there is none, the answer is `404` and your rule is not reached.
Redirect such an old URL at your proxy.
:::

`param.path` is a path of this bundle: the [webroot](#webroot) is prepended, as it is to `url`.
With the webroot `/dashboard`, the route above redirects to `/dashboard/documentation/`, and
`"path": "documentation/"` does too. A custom action that hands its request to
`self.redirect(req, res, next)` on a route that sets `param.path` gets the same. The path is sent
as written when the route sets `ignoreWebRoot: true` (write it in full, webroot included), under
the webroot `/`, and when it is an absolute URL (`https://…` or `//…`). Every other reader of
`param.path` gets it as written. Up to 0.7.10, under a webroot other than `/`, the path only lost
its first character, so the `Location` was relative (`documentation/`) and the browser resolved it
against the request URL.

To send the caller to another origin, a redirect route sets `param.url` instead of `param.path`, written as an
absolute URL (`"url": "https://example.com/docs/"`). A host written without a scheme (`"url": "example.com/docs/"`)
gets the request's scheme: over HTTP/2 the request's own `:scheme`; over HTTP/1.1, behind a reverse proxy, the
scheme the client used (`X-Forwarded-Proto`, then the proxy scheme), else the bundle's `server.scheme`. Up to
0.7.16 it answered `Location: undefined://example.com/docs/` over HTTP/1.1.

### Redirecting to a route

A redirect route can name its target route with `param.route` instead of a path:

```json
"old-login": {
  "url": "/signin",
  "param": {
    "control": "redirect",
    "route": "login"
  }
}
```

The name is resolved as [`self.redirect()`](/guides/controller#selfredirecturl-ignorewebroot)
resolves a route name in a controller: a name without `@<bundle>` names a route of the current
bundle, the name is matched in lowercase, and `login@account` names the `login` route of the
`account` bundle, which is redirected to on that bundle's hostname; an environment suffix
(`login@account/dev`) is accepted. `param.code` and the method rules below apply as for
`param.path`, and a name that matches no route answers `404`. Up to 0.7.10 the name was looked
up as written, so only `"<route in lowercase>@<bundle>"` worked: a bare name, a name with
capitals or one with an environment suffix answered `404`, and a route of another bundle got a
relative `Location` on the current host.

### Keeping the query string

`param.path` is a fixed target, so by default a redirect drops whatever query the
caller sent: a request to `/documentation?from=search` lands on `/documentation/`
with `from` gone. Set `keep-params` to `true` when the redirect is a path
normalisation and should stay transparent to request state:

```json
"docs-redirect": {
  "url": "/documentation",
  "param": {
    "control": "redirect",
    "path": "/documentation/",
    "code": 301,
    "keep-params": true
  }
}
```

`/documentation?from=search` then redirects to `/documentation/?from=search`. If the
target already carries a query of its own, the incoming one is appended with `&`.

Only a **local** target inherits the query. When the redirect points at another
origin, with an absolute `param.url` or `param.path`, or with a `param.path` that starts
with `//`, the flag is ignored — forwarding the caller's parameters would disclose
whatever they carried (a session token, an account id) to a third party. Up to 0.7.16,
a `param.path` that starts with `//` still received the query.

:::note
The redirect that gina generates for a non-root [webroot](#webroot) sets
`keep-params` itself, so a bare-webroot request such as `/dashboard?token=abc`
redirects to `/dashboard/?token=abc` rather than losing the parameter. Turning
`webrootAutoredirect` off does not change this: that setting only controls whether
the site root `/` also redirects to the webroot.
:::

### Redirects and the request method

`GET` and `HEAD` are **safe** methods, and a redirect answers both the same way: the
status code the route declares (`param.code`, default `301`), and the same `Location`.

An **unsafe** method — `POST`, `PUT`, `DELETE` — is different. Replaying it against the
redirect target would repeat a state-changing operation somewhere the caller did not
choose, so gina logs a warning, switches the request to `GET`, and answers `303`, which
tells the client to retrieve the target with `GET`. Any parameters the request carried
travel to the next route through the session (or, in a session-less bundle, appended to
the URL) so the target action can still see them.

If you want a redirect route to accept only safe methods, declare that on the route
itself with `"method": "GET, HEAD"` rather than relying on the redirect behaviour.

---

## Scopes

Routes can be restricted to specific [scopes](../concepts/scopes). A route with
`"scopes": ["beta"]` is invisible on any other scope — the router skips it entirely.

```json
"beta-dashboard": {
  "url": "/beta",
  "param": { "control": "betaDashboard" },
  "scopes": ["beta"]
}
```

If `scopes` is omitted, the route defaults to the scope that was active when the
bundle started.

---

## Content negotiation

A page and the fragment inside it are usually the same content rendered two ways. Rather than
declaring a second route for the fragment — with its own URL, its own controller action, and a
copy of the same logic — mark the route `negotiate` and let the **request** choose the shape.

```json
"dashboard": {
  "url": "/dashboard",
  "method": "GET",
  "negotiate": true,
  "param": { "control": "index" }
}
```

Requests are unchanged by default. A request that asks for a fragment gets one:

```js
// Full page — exactly as before
fetch('/dashboard');

// Just the content region, no layout
fetch('/dashboard', {
  headers: { 'X-Gina-Navigate': 'fragment', 'X-Requested-With': 'XMLHttpRequest' }
});
```

Send both headers, as Gina's own client does. Without `X-Requested-With`, the content comes back inside a
minimal `<html>` page.

The `fragment` response is the same body the route would produce through
`self.renderWithoutLayout()` — your template's content, without the surrounding layout. Your
controller action does not change: it still calls `self.render(data)`, and the framework decides
the shape.

```mermaid
flowchart LR
    A["GET /dashboard"] --> B{"route declares<br/>negotiate: true ?"}
    B -- no --> C["full page<br/>(unchanged)"]
    B -- yes --> D{"X-Gina-Navigate:<br/>fragment ?"}
    D -- no / other value --> C
    D -- yes --> E["layoutless body"]
    C --> F["Vary: X-Gina-Navigate"]
    E --> F
```

Three behaviours worth knowing:

**Unknown values render the full page.** Only `fragment` changes the shape. Anything else — a
future token, a typo, an empty value — falls through to the normal render, so the vocabulary can
grow later without breaking clients that already send a header.

**`Vary: X-Gina-Navigate` is always sent** on a negotiable route, including on responses that did
*not* vary. That is what tells a shared cache or CDN that the URL has more than one representation;
without it, a proxy could hand a cached full page to a client asking for a fragment. Gina appends
to any existing `Vary` rather than replacing it.

**A negotiable route is never stored in the response cache.** Gina's cache key is built from the
URL, not from the shape, and the cache is consulted before the shape is resolved — so a cached
entry could replay a fragment to a browser asking for a full page. Declaring both `negotiate` and
`cache` therefore keeps the route out of the cache rather than risking the wrong body. If a route
is cache-critical, keep it a normal route and declare a separate fragment route instead.

:::note
The signal is a dedicated header, not `X-Requested-With`. Gina's popin, link and validator plugins
already send `X-Requested-With` and the framework already varies some behaviour on it, so
negotiation uses its own header to avoid changing what those plugins do.
:::

:::warning Nunjucks
On the [nunjucks](/templating/nunjucks) engine a negotiated request currently returns the
**full page** — the layoutless flag only filters assets there. Avoid `negotiate: true` on nunjucks
`{% extends %}` routes for now; swig, the default engine, is the fully working path.
:::

The browser half of this — link interception, the swap region, history, focus and the full-page
fallbacks — is the [SPA Navigation guide](/guides/client-navigation): SPA-style navigation with
zero client-side framework.

---

## Per-route query timeout

By default, outgoing sub-requests made from a controller action via `self.query()` time out
after **10 seconds**. Set `queryTimeout` on a route to raise or lower that budget for a specific
endpoint without touching every call site in the controller.

```json
"report-export": {
  "url": "/reports/:id/export",
  "param": { "control": "export" },
  "queryTimeout": "120s"
}
```

The value is normalised to milliseconds at startup and exposed on `req.routing.queryTimeout`.
It is used as a fallback when no timeout is passed explicitly to `self.query()`:

```js
// routing.json declares "queryTimeout": "120s" on this route

this.export = function(req, res, next) {
  // No explicit timeout — picks up 120 s from the route
  self.query({ hostname: 'coreapi', path: '/heavy-report/' + req.params.id }, function(err, data) {
    if (err) return self.throwError(res, 503, err);
    self.renderJSON(data);
  });
};
```

To override the route timeout for a specific call, pass `requestTimeout` in the options:

```js
// Route queryTimeout is 120 s, but this particular call has a tighter budget
self.query({ hostname: 'coreapi', path: '/ping', requestTimeout: '5s' }, callback);
```

**Priority order** (highest wins):

1. `requestTimeout` in the `self.query()` options object
2. `queryTimeout` on the matched route in `routing.json`
3. Framework default — `10s`

Accepted formats: duration string (`"30s"`, `"500ms"`, `"2m"`, `"1h"`) or an integer in milliseconds (`30000`).

:::note Timeout field naming
`timeout` is reserved for future incoming-request cancellation (the budget for the controller
action itself, enforced with `AbortController`). `requestTimeout` is the consistent name for
outgoing sub-request timeouts — used both in `self.query()` options and in
`app.json::proxy.<service>.requestTimeout`. `queryTimeout` scopes the fallback to a specific
route without touching every call site.
:::

---

## Global routing

`routing.global.json` defines middlewares that apply to **every route**
in the bundle. The file lives at:

- `shared/config/routing.global.json` — shared across all bundles in the project
- `src/<bundle>/config/routing.global.json` — applies to one bundle only

```json
{
  "middleware": [
    "middlewares.global.getProjectVersion",
    "middlewares.maintenance.check"
  ]
}
```

Global middlewares are **prepended** to every route's own middleware list. A route
that declares `"middlewares.passport.authentificate"` will run in this order:

```
getProjectVersion → maintenance.check → passport.authentificate → controller action
```

To add a middleware to every route, put it in `routing.global.json`. To add it to
specific routes only, put it in the individual route's `middleware` array.

:::note One key only
`middleware` is the only key the framework reads from `routing.global.json` — any
other key in the file is ignored. For response caching and `Cache-Control` headers,
use the per-route [`cache` field](./caching.md) in `routing.json`; for a static
header on every response, declare it under `server.response.header` in your
project's `env.json`.
:::

---

## The request object

After route matching, three objects carry the request data.

### `req.routing`

Contains the matched route's resolved metadata:

```js
{
    rule         : "invoice@frontend"   // full rule name (name@bundle)
  , url          : "/invoice/abc-123"   // matched URL with params resolved
  , method       : "GET"                // HTTP method
  , namespace    : "account"            // namespace, if set
  , bundle       : "frontend"           // bundle name
  , param        : {
        control  : "get"               // controller method
      , file     : "invoice/detail"    // template file
      , id       : ":id"               // the binding as declared: the URL value is req.params.id
    }
  , middleware   : ["middlewares.passport.authentificate"]
  , requirements : { id: "/^[-a-f0-9]+$/i" }
  , queryTimeout : 30000               // normalised to ms (set via "queryTimeout": "30s" in routing.json)
}
```

`method` is upper case on every request (`GET`, `HEAD`, `POST`…), including a
request answered from the route cache.

### `req.get` / `req.post` / `req.put` / `req.delete`

The parsed request payload for the corresponding HTTP method. URL parameters and
query strings are merged in automatically; when both carry the same name, the URL
parameter wins (since 0.7.6 on every request; before, the query or body value won on
some requests: see [URL parameters](/guides/controller#url-parameters)).

```js
// GET /invoice/abc-123?page=2
req.get.id    // "abc-123"  — from URL param
req.get.page  // 2          — from query string, auto-cast from "2"
```

```js
// POST /login  { username: "alice", password: "..." }
req.post.username  // "alice"
req.post.password  // "..."
```

All four objects have a `count()` method:

```js
if (req.post.count() > 0) {
  // Form was submitted
}
```

String values `"null"`, `"true"`, and `"false"` are automatically cast to their
JavaScript equivalents. A URL placeholder's segment follows its own rule: `true`, `false`
and `on` become booleans, and `null` stays the string `"null"`.

---

## Reverse routing — `lib.routing.getRoute()`

Build a URL from a rule name in a controller or middleware:

```js
var routing = lib.routing;

// Basic — unresolved URL
var route = routing.getRoute('invoice@frontend');
route.url;       // "/invoice/:id"
route.toUrl();   // "https://app.example.com/invoice/:id"

// With params — params are substituted into the URL
var route = routing.getRoute('invoice@frontend', { id: 'abc-123' });
route.url;       // "/invoice/abc-123"
route.toUrl();   // "https://app.example.com/invoice/abc-123"

// Redirect to a resolved URL
self.redirect(route.toUrl(), true);
```

Extra params not present in the URL pattern are appended as a query string:

```js
var route = routing.getRoute('search@frontend', { q: 'gina', page: 2 });
route.url;  // "/search?q=gina&page=2"
```

A value written into the path is not repeated in the query string, and none is
appended twice. A key the rule declares in `requirements` stays out of the query
string, unless `param` also declares it and the URL composed does not carry it:
neither its placeholder nor, for a fixed value, the value itself appears in that
URL. Since 0.7.11 a fixed value is looked for as written, regex metacharacters included. Up to
0.7.10 it was read as a regular expression, so a value such as `C++` or `(beta` made
`getRoute()` throw a `SyntaxError` whenever it was called with params, and `a.c` was found in
`/abc/`.

For a rule with [several URLs](#multiple-urls), the URL composed depends on the
values you pass, unless you name one with the third argument, `urlIndex`:

```js
// "logout": { "url": "/logout/:timestamp, /logout",
//             "param": { "control": "logout", "timestamp": ":timestamp" } }
routing.getRoute('logout').url;                         // "/logout"
routing.getRoute('logout', { timestamp: '9' }).url;     // "/logout/9"
routing.getRoute('logout', { timestamp: '9' }, 1).url;  // "/logout?timestamp=9"
```

When called from within the same bundle, the `@bundle` suffix can be omitted —
the current bundle is appended automatically:

```js
// Inside the frontend bundle
var route = routing.getRoute('invoice', { id: 'abc-123' });
```

---

## API versioning

**gina has no built-in API-versioning mechanism, deliberately — versioning is the
application's to own.** There is no `version` route field, no version-aware
dispatch, and no framework opinion about URL prefixes versus headers. Nothing is
missing: versioning policy is a product decision (when to cut a version, how long
to support the old one, whether clients opt in), and a framework that picked one
would be making that decision for you.

The routing primitives you already have cover the common shapes:

**URL prefix** — the most common choice. Give each version its own rules, and its
own controller via [`namespace`](#namespaces):

```json
{
  "invoice-v1": {
    "namespace": "v1",
    "url": "/api/v1/invoice/:id",
    "method": "GET",
    "param": { "control": "invoice" }
  },
  "invoice-v2": {
    "namespace": "v2",
    "url": "/api/v2/invoice/:id",
    "method": "GET",
    "param": { "control": "invoice" }
  }
}
```

Each namespace loads its own controller file (`controllers/controller.v1.js`,
`controllers/controller.v2.js`), so the two versions evolve independently
instead of accumulating branches inside one action.

**Separate bundles** — when versions diverge enough to want their own
dependencies, config or release cadence, give each its own bundle. Rule names are
scoped per bundle (`"invoice"` becomes `"invoice@api-v2"` internally), so the
same rule name in two bundles never collides. See
[Multi-bundle projects](./multi-bundle).

**Header or media-type negotiation** — read the header in the controller and
branch, or route through [content negotiation](#content-negotiation). Keep the
version check in one place (a middleware, or a `setup.js` helper) rather than in
each action.

:::tip Pick the boundary before the mechanism
The question that decides this is not URL-versus-header but *what changes
together*. If a version bump changes only a few payloads, namespaced rules in one
bundle stay simple. If it changes dependencies, auth, or deploy cadence, separate
bundles keep the blast radius small.
:::

---

## See also

- [Forms and Validation](./forms-and-validation) — client + server form validation with the same `is*` rules
- [Validation rules reference](/reference/validation-rules) — the full rule, transform, and message catalog
- [Middleware guide](./middleware) — Writing and configuring middlewares
- [Views and templates](./views) — Template rendering from controller actions
- [Routing API reference](/api/routing) — `getRoute()` and `getRouteByUrl()` signatures
