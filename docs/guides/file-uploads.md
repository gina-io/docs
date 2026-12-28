---
title: File uploads
sidebar_label: File uploads
sidebar_position: 3.6
description: Handle file uploads in Gina — multipart requests stream each file to disk and arrive as req.files, you persist them with self.store(), constrain them with upload groups in settings.json, and the data-gina-form-upload-* client layer adds staged uploads with image previews.
level: intermediate
prereqs:
  - '[Controllers](/guides/controller)'
  - '[Forms and Validation](/guides/forms-and-validation)'
  - '[settings.json](/reference/settings)'
---

# File uploads

A file upload in Gina is an ordinary `multipart/form-data` request. The server
streams each uploaded file to a temporary file on disk and hands your controller
an array, `req.files`. From there you decide where the files live by calling
`self.store()`.

There are **two ways** to drive that, and you can use either on its own:

- **A plain multipart form** — a normal `<form enctype="multipart/form-data">`
  posts its files, your controller reads `req.files` and persists them. Nothing
  client-side to wire. This is the whole story for simple uploads.
- **The `data-gina-form-upload-*` client layer** — richer UX: the file uploads
  to a temporary endpoint the moment it is selected, an image preview appears,
  and each file gets its own reset/delete control. It takes several files at
  once on a `multiple` input, and files dropped on an element you choose
  ([drag-and-drop](#drag-and-drop-dropzone)). It is opt-in and needs a
  couple of routes you provide.

The server side (`req.files` + `self.store()` + upload groups) is the same for
both. Start there.

---

## Receiving uploads in a controller

When a request arrives as `multipart/form-data`, Gina parses it with a streaming
parser: every file part is written to a temporary file as it arrives (files are
**not** buffered in memory), and the finished list is attached to the request as
`req.files` before your controller action runs.

```mermaid
flowchart LR
    A["multipart/form-data<br/>request"] --> B["Each file part<br/>streamed to a temp file"]
    B --> C["req.files = [ … ]"]
    C --> D["Controller action runs"]
    D --> E["self.store(dir)<br/>moves files to their home"]
```

`req.files` is an **array**; each entry describes one uploaded file:

| Field | What it is |
|---|---|
| `name` | The form field name the file came from. |
| `originalFilename` | The filename as the client sent it. |
| `type` | The MIME type (e.g. `image/png`). |
| `size` | Size in bytes. |
| `encoding` | The part's transfer encoding. |
| `group` | The upload group the part was tagged with (see [Configuring uploads](#configuring-uploads)). |
| `path` | The absolute path of the **temporary** file on disk. Its basename is server-generated and opaque — read `originalFilename` for anything a person will see. |

A minimal controller that accepts an upload and moves it into place:

```js
// src/myapp/controllers/controller.media.js
this.upload = function(req, res, next) {
  if (!req.files || req.files.length === 0) {
    return self.throwError(res, 400, 'No file uploaded');
  }

  // Move the temp files into a permanent directory, then respond.
  self.store(getPath('myapp') + '/var/uploads').onComplete(function(err, files) {
    if (err) {
      return self.throwError(res, 500, err.message);
    }
    self.renderJSON({ status: 200, files: files });
  });
};
```

:::note Text fields arrive too
Text inputs in the same `multipart/form-data` request land on `req.body` —
and, on POST, PUT and PATCH, on the method slot (`req.post` / `req.put` /
`req.patch`) — alongside `req.files`, for every client (a plain HTML form,
`curl`, the gina client). Values are kept **verbatim** (no url-decoding, no
`"true"`/`"false"`/`"on"`/`"null"` coercion — the same contract as
`application/json` bodies), bracket-notation names are nested
(`item[0][id]` → `{ item: [ { id: "…" } ] }`; a very high index is
[a key, not a list index](/globals/data#how-far-an-index-can-reach)), and a duplicated
plain name keeps its last value. The capture is capped by two `upload` settings —
[`maxTextFields` and `maxTextFieldSize`](#configuring-uploads) — and a request
that breaches either is rejected with **HTTP 400** rather than silently losing
data. *New in 0.5.16 — earlier versions drop non-file parts entirely, leaving
`req.post` and `req.body` empty on multipart routes.*
:::

---

## Persisting files — `self.store()`

Uploaded files start life in a temporary directory, so you must move them
somewhere permanent. `self.store(targetDir)` does that: it creates `targetDir`
if needed, moves every file in `req.files` into it (keeping each file's original
name), and reports back.

### Staged file lifecycle

A multipart request that does not complete (its parse fails, its client goes
away, or it passes `maxFieldsSize`) removes the parts it staged at once, the
finished ones included, and its action does not run. So does a request that
Gina refuses while it parses the body (new in 0.7.9): one carrying
too many files or text fields, a text field past `maxTextFieldSize`, a file for
an upload group that is not configured, or one its group refuses (a disallowed
extension, a second file in a single-file group), or one that meets a server
error during the parse (an upload directory that cannot be created, a write
error, a failure in Gina's own multipart code). Over HTTP/2, its stream is then
closed once the answer has gone out; see
[HTTP/2 security hardening](/guides/http2-native#http2-security-hardening).

*Since 0.7.17*, over HTTP/1.1, Gina answers such a request, then reads and drops
the rest of its body: nothing is stored, and the connection serves its next
request as soon as that body ends. If it has not ended two seconds after the
answer, or once more than 8 MB has been dropped (`maxFieldsSize` when that is
larger), Gina closes the connection. On Bun these limits apply from Bun 1.4.3, to
a kept-alive connection.

*Since 0.7.19*, a request whose content type cannot be read is rejected with **HTTP 400**
(`Malformed multipart/form-data content type`): nothing is staged, and its action does not run.

A staged part of a request
that does complete (a server-generated `.part` file in the landing directory) has
exactly **two** reclaim paths: the move performed when `self.store()` publishes
it, and the `autoTmpCleanupTimeout` deletion timer. A part that never reaches
`store()` — a request refused *after* the multipart parse (authentication,
validation, a quota gate — the parse runs before routing), or an application
that consumes the staged file some other way — is otherwise left on disk.

:::info Orphan reclaim across restarts
The deletion timer is per-upload and in-process, so a restart strands every
part it was holding. When `autoTmpCleanupTimeout` is **armed**, server boot
also sweeps each configured landing directory (the global default plus every
group `path`) for staged-shaped `.part` files older than the configured
timeout plus one hour — the same reclaim policy, applied across process
lifetimes, with an hour's margin for a staging directory that several nodes
share (a clock running ahead, or a cached modification time). Before `0.7.6`
the threshold was the timeout floored at one hour. The sweep is deliberately conservative: exact server-generated name
shape only, regular files only, symlinks never followed, non-recursive; a
client-named file is never touched. A boot that finds nothing to reclaim logs
only at `debug`; at the default `info` level a silent boot means no staged part
was older than the gate, not that the sweep did not run. A **disabled** timer
(the shipped default) arms no sweep — removing staged files then remains your own job (a cron, a
tmpfiles policy, or application code).
:::

An application may also remove `req.files[].path` itself after consuming the
staged bytes — the publish path tolerates a vanished source by design (the
deletion timer already requires that tolerance), so an early unlink is safe
and supported.

Two call shapes:

```js
// 1) Fluent — store everything currently in req.files:
self.store(targetDir).onComplete(function(err, files) {
  // err is false on success; files is the stored list (see below)
});

// 2) Explicit — pass the file list and a node-style callback:
self.store(targetDir, req.files, function(err, files) { /* … */ });
```

`null` counts as omitted: `self.store(targetDir, req.files, null)` returns the same
`{ onComplete }` handle as shape 1 and starts the upload when you chain `.onComplete()`
— it no longer starts an upload whose result is delivered to nobody. Passing anything
other than a function to `.onComplete()` throws a `TypeError` synchronously at the
call site, so a wiring mistake surfaces on your line rather than inside a filesystem
callback.

On success `err` is `false` and `files` is an array describing what was stored:

| Field | What it is |
|---|---|
| `file` | The stored file's name. |
| `filename` | The absolute path of the stored file. |
| `size` | Size in bytes. |
| `type` | The MIME type. |
| `encoding` | The part's transfer encoding. |

:::tip Files can go to a storage driver instead
If a file's upload group declares a `driver`, `store()` publishes it through the
[storage](./storage) layer rather than moving it to `targetDir` — and that entry
comes back with an opaque `key` (plus `group` and `driver`) and **no**
`filename`. One call can mix both kinds. See
[Routing a group to a storage driver](#routing-a-group-to-a-storage-driver).
:::

On failure `err` is the real filesystem `Error` with its `code` intact (`EACCES`,
`ENOSPC`, `ENOENT`, …); the literal `No file to upload` message is reserved for the
genuinely-empty case — calling `store()` with nothing to store. Each file is published
atomically: the content streams to a temporary sibling and is renamed into place, so a
concurrent reader never observes a partially-written file under the final name, and a
failed move leaves both the staged source file and any pre-existing destination intact.
(Before 0.6.3, every failure surfaced as `No file to upload` and files were written
directly to their final name.)

Concurrent uploads that share a filename are safe on the way **in**: each upload
streams to its own server-generated staging file, so two requests can never write to
one path, whatever their clients called the file. They are not automatically distinct
on the way **out** — `store()` publishes each file under its original name, so two
uploads of `invoice.pdf` into the same target directory resolve to the same
destination and the second replaces the first. That replacement is atomic (a reader
never sees a torn file), but it is still a replacement: if you need to keep both, give
`store()` a different target per upload, or rename the file before storing it.

:::note `store()` moves; it does not validate
`self.store()` does no size, extension, or count checking — it just relocates
the temp files. Those constraints are enforced earlier, at parse time, from your
upload-group configuration (next section). Validate anything else (ownership,
business rules) in your action before or after the move.
:::

---

## Configuring uploads

Upload behaviour is configured in your bundle's `settings.json`, under the
`upload` key:

```json title="config/settings.json"
"upload": {
  "maxFieldsSize": "2MB",
  "groups": {
    "avatars": {
      "allowedExtensions": ["jpg", "jpeg", "png", "svg"],
      "isMultipleAllowed": false
    },
    "documents": {
      "allowedExtensions": ["pdf"],
      "isMultipleAllowed": true
    }
  }
}
```

| Key | Effect |
|---|---|
| `tmpPath` | Directory each uploaded file streams to. The default resolves to `<project>/tmp`; a per-group `path` overrides it. A configured directory is created automatically if it does not exist. |
| `uploadDir` | Alternative global landing directory. When both are set, `uploadDir` wins over `tmpPath`. |
| `maxFieldsSize` | Maximum size of the **whole request**. Accepts a unit suffix — `B`, `KB`, `MB`, `GB` (a bare number is read as MB, e.g. `"2MB"`). A request whose `content-length` is larger is rejected with **HTTP 431** before any file is read. One that sends no `content-length` (a chunked or an HTTP/2 request) is rejected with **HTTP 431** once the bytes received pass it: the files it had staged are removed and the upload stops. Over HTTP/1.1, the rest of the body is then read and dropped, for a bounded time; see [Staged file lifecycle](#staged-file-lifecycle) (new in 0.7.17; the connection used to close at once, and a client still writing could read the close instead of the answer). Over HTTP/2, the answer to a request rejected either way goes out whole, then the request's stream is closed with `RST_STREAM(NO_ERROR)` while the session keeps serving its other streams (new in 0.7.9). On Bun the rest of the request's body is discarded too, so a client that never reads the answer cannot make the bundle hold what it keeps sending (new in 0.7.9). |
| `maxFields` | Maximum number of files accepted in a single request. A request carrying more is rejected with **HTTP 400**. Set `0` (or omit) to disable the cap. |
| `maxTextFields` | Maximum number of **text (non-file) fields** accepted in a multipart request. Defaults to `1000`; a request carrying more is rejected with **HTTP 400**. Set `0` to disable the cap. *New in 0.5.16.* |
| `maxTextFieldSize` | Size cap for **each text field's value**. Same unit suffixes as `maxFieldsSize` (a bare number is read as MB); defaults to `"1MB"`. A field exceeding it is rejected with **HTTP 400**. Set `0` to disable the cap. *New in 0.5.16.* |
| `autoTmpCleanupTimeout` | Arms a deletion timer on each landed temp file (e.g. `"30s"`, `"10m"`, `"1h"`; a bare number is milliseconds). `false`, `0` or omitted disables it — the shipped default, in which case removing temp files is your own job. When armed, a boot-time sweep also reclaims staged `.part` files a previous process stranded, logging at `info` only when it removed something — see [Staged file lifecycle](#staged-file-lifecycle). |
| `groups` | Named upload groups. A file is checked against its group's rules at parse time. |
| `groups.<name>.path` | Parse-time landing (staging) directory for this group's files, overriding the global `tmpPath`. Created automatically if missing. Files do not **live** here — `self.store(targetDir)` or the group's storage `driver` owns final placement; see [Staged file lifecycle](#staged-file-lifecycle). |
| `groups.<name>.allowedExtensions` | An array of permitted extensions (e.g. `["jpg","png"]`), or `"*"` for any. A disallowed extension is rejected with **HTTP 400**. |
| `groups.<name>.isMultipleAllowed` | When `false`, a request carrying more than one file for that group is rejected with **HTTP 400**. Omitting it allows multiple files. |
| `groups.<name>.driver` | Routes this group's `self.store()` step through the named [storage](./storage) driver instead of moving files to the call's target directory. See [Routing a group to a storage driver](#routing-a-group-to-a-storage-driver). |

A file is tagged with a group on the client via
`data-gina-form-upload-group` (see below); on the wire the group travels in each
multipart part. **Every file must map to a configured group:** a file with no
group falls back to the default `untagged` group, and a group that is not declared
in `groups` is rejected with **HTTP 400**. Declared means one of the keys written in
`groups`: a name such as `__proto__` or `constructor`, which an object resolves through
`Object.prototype`, is not one (since 0.7.9; up to 0.7.8 such a name passed the check and
the group's rules were skipped). Each group's `allowedExtensions` and
`isMultipleAllowed` are then enforced — `untagged` included.

```mermaid
flowchart TD
    A["File part arrives<br/>(group, or none → untagged)"] --> B{"Request size ><br/>maxFieldsSize?"}
    B -->|yes| C["HTTP 431"]
    B -->|no| D{"Group configured<br/>in settings groups?"}
    D -->|no| X["HTTP 400<br/>(unconfigured group)"]
    D -->|yes| E{"Extension allowed?"}
    E -->|no| F["HTTP 400"]
    E -->|yes| G{"Multiple ok<br/>for this group?"}
    G -->|no| F
    G -->|yes| H["Streamed to temp"]
```

### Routing a group to a storage driver

By default `self.store()` moves uploaded files into the target directory you
pass it. Give a group a `driver`, and that group's files are instead published
through the named [storage](./storage) driver — you get back an opaque storage
key rather than a path, and the driver owns where the bytes actually live.

```json title="config/settings.json"
"storage": {
  "default": "assets",
  "drivers": {
    "assets": {
      "adapter": "local",
      "strategy": "sharded",
      "root": "/var/data/assets",
      "maxObjectSize": "50MB"
    }
  }
},
"upload": {
  "groups": {
    "avatars": {
      "allowedExtensions": ["jpg", "jpeg", "png"],
      "isMultipleAllowed": false,
      "driver": "assets"
    },
    "scratch": {
      "allowedExtensions": "*"
    }
  }
}
```

Nothing changes about how you call `store()`:

```js
self.store(targetDir, req.files, function(err, files) {
  if (err) { return self.throwError(500, err); }

  // files[i] for a MOVED file   → { file, filename, size, type, encoding }
  // files[i] for a ROUTED file  → { file, group, driver, key, size, type, encoding }
  self.renderJSON({ files: files });
});
```

A routed entry carries **`key` and no `filename`** — there is no path to hand
back. Persist the key exactly as given (never parse or rebuild one) and read the
object through the driver:

```js
// the protocol — conditional GET, Range, content-type — handled for you
self.serveFromStorage('assets', savedKey);
```

Stream it yourself only for custom protocol handling, using the action's **own
`res` argument** (the controller keeps `res` private and publishes no
`self.res`):

```js
// inside an action: function (req, res, next) { … }
gina.storage('assets').get(savedKey, function(err, stream) {
  if (err) { return self.throwError(404); }
  stream.pipe(res);
});
```

Points worth knowing before you turn this on:

- **Mixing is fine.** One `store()` call can contain both routed and moved
  files; result slots stay aligned 1:1 with the input array, so `files[i]`
  always corresponds to `req.files[i]`.
- **Files in groups without a `driver` are completely unaffected** — same entry
  shape, same behaviour as before.
- **`target` may be `null`** when *every* file in the call routes to a driver.
  If any file is still on the move path, a target is required and omitting it
  errors, naming the offending file and its group. The target directory is
  created only when a move-path file actually exists.
- **`size` on a routed entry is the storage layer's on-disk measurement**, taken
  after publication — not the parse-time byte count.
- **Files publish one at a time and stop at the first failure.** Objects already
  published are *not* rolled back, matching how the move path has always behaved
  on a partial failure.
- **Group rules still apply first.** `allowedExtensions`, `isMultipleAllowed`
  and the request-level caps are enforced at parse time exactly as before; the
  driver's own `maxObjectSize` is a second, later check applied at publish time.

Two things the boot checks for you, so a misconfiguration fails immediately
rather than at the first upload:

- A group naming a driver that is **not declared** in `storage.drivers` refuses
  the boot — as does any `driver` binding when there is no `storage` block at
  all.
- A group may keep its `path` alongside `driver`: for a routed group `path` only
  sets the parse-time staging directory, and the driver still owns final
  placement. Pointing that staging path **inside the driver's own root** earns a
  boot warning, because files staged there are left behind with no storage key
  referencing them.

### Probing the write-error crash-guard

If a file's write stream fails mid-stream — a full disk, a revoked permission — Gina
answers a guarded **HTTP 500** for that one request and keeps the bundle running. To
re-confirm this on your own upload surface after an upgrade (without engineering a real
disk-full or an unwritable directory, both of which affect your real uploads), add a
`simulateWriteError` flag to a throwaway group:

```json title="config/settings.json"
"upload": {
  "groups": {
    "_probe_fail": {
      "path": "${tmpPath}",
      "allowedExtensions": "*",
      "isMultipleAllowed": true,
      "simulateWriteError": true
    }
  }
}
```

Load the new group before probing: a **dev** bundle picks it up on restart, but a
**built** bundle reads its config from the release tree — run `gina bundle:build`
(then restart) so the new group takes effect.

Every upload tagged with that group now fails with the guarded 500 — no full disk or
unwritable directory needed, and nothing about your real uploads changes. The flag is
**honoured outside production scope only**: in `production` scope it is ignored, and a
boot warning names it either way so it can never ship silently.

:::note The group tag rides a Content-Disposition parameter
The `group="…"` tag travels as a **Content-Disposition parameter**, which `curl -F` and
browser `FormData` cannot set — so a faithful probe has to hand-build the multipart
body. For example:

```
------gina-probe
Content-Disposition: form-data; name="files"; group="_probe_fail"; filename="probe.bin"
Content-Type: application/octet-stream

any bytes here
------gina-probe--
```

Send that body with `Content-Type: multipart/form-data; boundary=----gina-probe` and
expect a `500` response. Because the write stream is opened before the simulated
failure, a probe may leave a 0-byte temp file — point the probe group's `path` at a
temp directory.
:::

Remove the probe group before shipping to production; if you forget, the flag stays
inert there and the boot warning flags it.

---

## The client upload layer

The `data-gina-form-upload-*` attributes turn a plain `<input type="file">` into
a staged uploader: the file is sent to a temporary endpoint **as soon as it is
chosen**, a preview appears, and hidden metadata fields are written into your
real form so its eventual submit carries only lightweight references — not the
binary, and not the file input's own value either (*since 0.7.2*: the browser's
`C:\fakepath\<name>` placeholder is left out of the payload; *since 0.7.9* a rule
on the input judges the files it holds, see
[Rules on a staged input](#rules-on-a-staged-input)). (Before 0.5.16 this was also the only way to keep text fields alongside
an upload, because multipart requests dropped non-file parts. Those fields are
[captured now](#receiving-uploads-in-a-controller), so the staging layer is
about UX — previews, per-file removal, a lightweight final submit — not field
survival.)

A `multiple` input stages several files in one request, and files dropped on
a zone take the same path: see [Drag-and-drop (dropzone)](#drag-and-drop-dropzone).

*Since 0.7.11* the input checks what it is given before sending anything: a file
its `accept` excludes, a file over its `data-gina-form-upload-max-size`, or any
file when it has no staging action, refuses the selection before any request (see
[Refused before staging](#refused-before-staging)).

```mermaid
flowchart TD
    A["User picks a file"] --> B["Client builds a virtual<br/>multipart form, POSTs the file<br/>to data-gina-form-upload-action"]
    B --> C["Your staging route stores it<br/>and returns JSON metadata"]
    C --> D["Preview rendered from the<br/>returned tmpUri"]
    C --> E["Hidden metadata fields written<br/>into your real form"]
    E --> F["User submits the real form<br/>(ordinary request, no binary)"]
```

The hidden fields go into **the form the file input belongs to**, and the virtual
form that carries the staging request lives with it — inside the popin that form
is rendered in, or on the page when it is inside none. Which popin, if any, is
decided by **containment** at selection time, never by whichever popin happens to
be open — the same rule that routes a form's HTML answer (see
[Forms inside popins](/guides/popin#forms-inside-popins)). In dev mode the console
says so when the older rule would have placed a page form's upload elsewhere.

### Wire it up

Mark the file input with the attributes you need. At minimum, an upload action
and a preview container:

```html
<form id="profile" data-gina-form-rule="profile" method="POST" action="/profile">
  <input
    type="file"
    name="avatar"
    data-gina-form-upload-action="/media/stage"
    data-gina-form-upload-group="avatars"
    data-gina-form-upload-preview="avatar-preview">

  <ul id="avatar-preview"></ul>

  <button type="submit">Save</button>
</form>
```

### You provide the staging routes

The client posts the file to `data-gina-form-upload-action` and posts removals to
`data-gina-form-upload-reset-action` / `-delete-action`. **Gina does not ship
these endpoints** — you define them in your bundle. If you omit the attributes,
the client falls back to the route names `upload-to-tmp-xml` (stage) and
`upload-delete-from-tmp-xml` (remove), so you can either name your routes that or
point the attributes at routes of your own.

*Changed in 0.7.11.* Without the attribute and without an `upload-to-tmp-xml`
route to fall back on, the input refuses a chosen or dropped file before any
request, with *"photo.png was not uploaded"* (see
[Refused before staging](#refused-before-staging)). It used to post the file to
`/null`, and the 404 that answered was reported as a failed staging.

Your staging action receives the file as an ordinary multipart request
(`req.files`), stores it somewhere temporary with `self.store()`, and responds
with JSON the client understands:

```json
{
  "files": [
    {
      "originalFilename": "me.png",
      "mime": "image/png",
      "ext": "png",
      "size": 20480,
      "encoding": "7bit",
      "location": "/var/tmp/uploads/me.png",
      "tmpUri": "/media/tmp/me.png"
    }
  ]
}
```

The client uses each entry to render the preview (`tmpUri`, for `image/*` MIME
types) and to populate the hidden fields it injects into your real form
(`name`, `group`, `originalFilename`, `ext`, `encoding`, `size`, `location`,
`mime`, and `height`/`width` for images — never `preview`, whose object is
written only into sub-fields you declare; see
[Persisting the preview](#persisting-the-preview)). Note the field names the client
expects — `mime` and `tmpUri` — differ from what `self.store()` returns
(`type`, `filename`); your staging action maps between them and supplies a
browse-able `tmpUri` for the preview.

### Attributes

| Attribute | Effect |
|---|---|
| `data-gina-form-upload-action` | URL (or route name) the chosen file is POSTed to for staging. Defaults to the route `upload-to-tmp-xml`. |
| `data-gina-form-upload-group` | The upload group tagged onto the file (drives the server-side extension/count checks). Defaults to `untagged`. |
| `accept` | The standard attribute. *Since 0.7.11* the client also applies it to the files it is given (a choice in the picker, which only filters what it shows, and a drop): a file of a type it excludes refuses the selection before any request. See [Refused before staging](#refused-before-staging). |
| `data-gina-form-upload-max-size` | The largest file the client sends, per file: a number with an optional `b`, `kb`/`k`, `mb`/`m` or `gb`/`g` (1024-based), a bare number in megabytes, as `upload.maxFieldsSize` reads. A larger file refuses the selection before any request; `0` or an empty value sets no limit. *New in 0.7.11.* See [Refused before staging](#refused-before-staging). |
| `data-gina-form-upload-preview` | Id of the element that receives image previews. Defaults to `<fieldId>-preview`. |
| `data-gina-form-upload-error` | Id of the element that displays staging errors and (*since 0.7.11*) refusals. Defaults to `<fieldId>-error`. Optional — see [When staging fails](#when-staging-fails). |
| `data-gina-form-upload-progress` | Id of the element that displays staging transfer progress. Defaults to `<fieldId>-progress`; active only when the element exists. *New in 0.5.24.* |
| `data-gina-form-upload-dropzone` | Id of an element to bind as a drag-and-drop target for this input. **Explicit id only — no default**; without the attribute the feature is inactive. *New in 0.5.24.* |
| `data-gina-form-upload-prefix` | Field-name prefix for the generated hidden fields. Defaults to the input's `name`. |
| `data-gina-form-upload-on-success` | Bare name of a `window` callback run when staging succeeds. |
| `data-gina-form-upload-on-error` | Bare name of a `window` callback run when staging fails, or (*since 0.7.11*) when a selection is [refused before staging](#refused-before-staging). |
| `data-gina-form-upload-on-progress` | Bare name of a `window` callback run on each staging transfer-progress frame. *New in 0.5.24.* |
| `data-gina-form-upload-on-reset` / `-on-delete` | Bare name of a `window` callback run after a *staged* (reset) or *saved* (delete) file's removal. *New in 0.5.15.* |
| `data-gina-form-upload-reset-label` | Visible text of the auto-generated reset control, and the prefix of its accessible name (`<label> <filename>`). Defaults to `Reset`. |
| `data-gina-form-upload-reset-action` | URL/route for removing a *staged* (not-yet-saved) file. Defaults to the route `upload-delete-from-tmp-xml`. |
| `data-gina-form-upload-delete-action` | URL/route for removing an *already-saved* file. **No framework default** (unlike `-reset-action`) — removing an already-saved file needs an application-specific endpoint Gina cannot supply, so the URL is required only when a delete is actually triggered, not at bind. Omitting the attribute is quiet at bind time. *Quiet-at-bind since 0.5.25.* |
| `data-gina-form-upload-reset-trigger` / `-delete-trigger` | Id override for the reset/delete trigger element. |
| `data-gina-form-upload-hidden-class` | Class name the add-affordance restore removes from the file input *and its parent* after a removal — set it when your markup hides the input with a CSS class instead of an inline style. *New in 0.5.15.* |
| `data-gina-form-upload-is-locked` | When set on a generated hidden field, that field is kept even if its file is removed. |

### Previews and removal

If the staging response describes an image (`mime` starting with `image/`) and a
preview container exists, the client builds an `<img>` from the returned `tmpUri`
and appends it to the container — wrapped in an `<li>` when the container is a
`<ul>`. Cap the rendered width with a `data-preview-max-width` attribute on the
container.

The image carries an `alt` set to the file's original filename, so assistive
technology announces which file is staged instead of reading the temporary URI
aloud. When the response describes a separate preview variant, the `alt` still
names the file the user chose rather than the server-generated variant. If no
original name is available the `alt` is empty, which marks the image decorative
rather than announcing a placeholder.

Each staged file gets a **Reset** control in the preview container, whether or
not it has a preview image. Activating it sends a removal request to the reset
(staged) or delete (saved) action URL, then removes the preview image, the
control itself, and the file's hidden fields — the generated ones and any you
declared under its index, which come back with the next file staged (see
[Persisting the preview](#persisting-the-preview)) — and restores the file
input's add-affordance. If your markup hides the input (or its wrapper) with a
CSS class rather than an inline style, name that class in
`data-gina-form-upload-hidden-class` — the restore removes it from the input
and its parent; without the attribute, the inline `display` restore applies.

A reset or a delete removes **every** file of its input, whichever of the
input's controls is activated, in one request naming them all. A file input that
holds several files cannot drop just one of them.

A new selection replaces the files the input holds once its staging succeeds.
*Changed in 0.7.9:* when it holds fewer files, the hidden fields of the indices it
no longer has are taken out of the form, as a reset takes them out: a field marked
`data-gina-form-upload-is-locked` stays, and the fields you declared at those
indices come back with a later, larger selection. Before, they stayed: three files
staged, then one, and the save posted the two replaced files beside the new one
while the page showed one.

By default the reset request is a `POST` of `{ "files": [ … ] }` to the reset
action. It names each staged file by the `originalFilename` your staging answer
returned, followed by its preview's `originalFilename` when the answer described
a preview. A staging action that stores files with `self.store()` finds them
under those names, since `store()` publishes each file under its original name.
One that stores them under other names, a generated one for instance, has to map
each `originalFilename` back to the file it stored. When the answer gives no
`originalFilename` for a preview, the request leaves that preview out; when it
gives none for a file, the request names the file by the name of the file the
user chose.

*Changed in 0.7.8.* A file or a preview whose staging answer carried no
`originalFilename` was named « undefined », in the reset request and in the
`files` the removal callback receives.

*Changed in 0.7.6.* A `change` on the input that carries no file (an emptied
selection) leaves the input's files as they were, so their reset or delete control
still removes them. Before, it emptied the input's record of its files while their
previews and hidden fields stayed, and the controls then sent nothing and removed
nothing (a console warning named the mismatch).

*Changed in 0.7.4.* The reset and the delete act on the input's files. They used
to act only on the `<img>` elements of the preview container, so a file shown
without an image kept its hidden fields and was submitted after its reset, an
image inside the `<li>` of a `<ul>` container was not reached, and a reset on a
multi-file input threw. A file chosen after a reset is now submitted like the
first one: its hidden fields used to be missing.

*Changed in 0.6.4.* Gina generates that control as an `<a>`, so it now carries
`role="button"` and answers **Space** as well as Enter — an anchor natively
responds to Enter only, and a control announced as a button has to behave like
one. Its accessible name is the visible label followed by the file name
(`Reset avatar.png`), because otherwise every staged file contributes an
identical "Reset" to the page. The visible label stays the prefix, so the name
still contains what is on screen. If you supply your own control through
`data-gina-form-upload-reset-trigger` and it is a real `<button>`, Gina leaves
its semantics alone.

Because the control is removed from the page as part of the removal, focus would
otherwise fall to the document and the keyboard user would lose their place —
so Gina moves focus to the file input first, and announces the removal through
the same live region it uses for form status (`fileRemoved`, see
[Translating the status announcements](/guides/forms-and-validation#translating-the-status-announcements)).
If something else has already claimed focus, Gina leaves it alone.

To run your own logic after a removal, set `data-gina-form-upload-on-reset`
and/or `data-gina-form-upload-on-delete` to the bare name of a function
registered on `window` — the same convention as
`data-gina-form-upload-on-success` (a function-call shape like `"myCb()"` is
not supported and logs a warning). The callback fires once per removal action,
after the removal request has gone out and the preview has been cleaned up,
and receives one argument:

```html
<input type="file" id="avatar" name="avatar"
       data-gina-form-upload-hidden-class="is-hidden"
       data-gina-form-upload-on-reset="onAvatarReset">
```

```js
window.onAvatarReset = function (payload) {
    // payload.$upload      — the file <input> element
    // payload.bindingType  — 'reset' or 'delete'
    // payload.files        — the removed files' original filenames
};
```

An exception thrown inside your callback is logged and contained — it never
interrupts the removal. *The removal callbacks and
`data-gina-form-upload-hidden-class` are new in 0.5.15.*

### Saved files in an edit form

An edit form can show the files already saved, each with a delete link. When the
form is bound, gina reads them from the container `<input id>-preview`:

- an `<img>` child of the container, or of one of its `<li>`, is a saved file
  named by the last segment of its `src`;
- any element carrying `data-upload-original-filename` is a saved file named by
  that attribute — the way to show a file without an image (*new in 0.7.4*:
  before, such a file could not be deleted).

Give each file a delete link `<input id>-<index>-delete-trigger`, `<index>`
counting those files from `0`, and keep its hidden fields under the same index so
the form submits them unchanged until the file is deleted:

```html
<input type="file" id="contract" name="contract"
       data-gina-form-upload-action="/media/stage"
       data-gina-form-upload-delete-action="/media/contract">
<input type="hidden" name="contract[0][name]" value="contract.pdf">
<input type="hidden" name="contract[0][location]" value="/media/contract.pdf">

<div id="contract-preview">
  <a href="/media/contract.pdf" data-upload-original-filename="contract.pdf">contract.pdf</a>
</div>
<a href="#" id="contract-0-delete-trigger">Delete</a>
```

If a file has no delete link, Gina names the id it looked for in a browser-console
warning when it binds the form. *Since 0.7.6* it no longer warns about a missing reset
control, which it adds itself, unless you declared that control's id with
`data-gina-form-upload-reset-trigger` and no element has that id.

Activating a delete link sends the removal request to
`data-gina-form-upload-delete-action`, then removes the files' nodes, their
delete links and their `contract[<index>][…]` fields. With one file to delete and
no `data-gina-form-upload-delete-method`, the request is a `DELETE` with no body,
so its URL must name the file; otherwise it is a `POST` of `{ "files": [ … ] }`.

Choosing a new file in such a form replaces the saved file: the staged file takes
its index, its fields and its preview container. Since `0.7.6` the saved file's
delete link goes away too, once the staging succeeds, wherever the link sits.
Before, a link placed after the preview container stayed on the page and did
nothing when activated (a console warning named the mismatch).

*Changed in 0.7.9.* A selection of fewer files than the saved ones also takes out
the fields of the saved files at the indices it does not reach, so the form posts
the new files only, as the page shows. No delete request goes out for those saved
files (their delete links went with the staging): what becomes of them is for your
action to decide when it saves the form. Before, their fields stayed and the form
posted them beside the new files.

*Changed in 0.7.6.* The saved file is replaced when the staging succeeds, not when
the new file is chosen. If the staging fails, the saved file keeps its preview, its
delete link and its fields, and the form submits it unchanged. While the new file
is uploading, the saved file's delete link still deletes it. Before, a failed
staging took the saved file's preview off the page, and its delete link with it
when the link sat inside the preview container; a link after the container stayed
but did nothing. The form then submitted empty fields beside the saved file's own,
and during the upload the delete link did nothing either.

*Changed in 0.7.6.* The staged file's `name` replaces the saved file's when your
staging answer carries a `name`, as the answer's other keys replace theirs. Before,
the field kept the saved file's name, so the form submitted it beside the new
file's location and original filename; a second file chosen on the same input
likewise submitted the first file's `name`. A key your answer leaves out, `name`
included, leaves its field as it is: keep a value that a replacement must not
change, a record id for instance, in a field whose name the answer does not return.

*Changed in 0.7.8.* Re-binding the form — `$forms[id].reBind()`, `.bind()`, or `destroy()`
followed by `validateFormById()` — keeps the files an input has staged. Gina reads
`<input id>-preview` for saved files again only once none of the input's staged files still has
its reset control `<input id>-<index>-reset-trigger` on the page, as after your page replaces the
container to show the saved file. Before, a re-bind after a staging read the staged previews as
saved files: a file shown without an image could no longer be reset and the form still saved it,
and an image logged a warning for a delete link the page never had.

### Persisting the preview

Your staging route may describe a separate preview variant — a thumbnail it
generated — as a nested `preview` object alongside the file's own metadata:

```json
{
  "files": [
    {
      "originalFilename": "me.png",
      "mime": "image/png",
      "ext": "png",
      "size": 20480,
      "encoding": "7bit",
      "location": "/var/tmp/uploads/me.png",
      "tmpUri": "/media/tmp/me.png",
      "preview": {
        "location": "/var/tmp/uploads/me-preview.png",
        "uri": "/media/previews/me-preview.png",
        "tmpUri": "/media/tmp/me-preview.png",
        "width": 320,
        "height": 240
      }
    }
  ]
}
```

When it does, the thumbnail is rendered from `preview.tmpUri` rather than the
file's own `tmpUri`. The preview's metadata is **not** written into your form by
default — the generated field set stays the flat list above. To persist it,
declare the sub-fields you want as hidden inputs under the same prefix; the
client fills each one from the nested object and the form posts them as a real
nested structure:

```html
<input type="hidden" name="avatar[0][preview][location]">
<input type="hidden" name="avatar[0][preview][uri]">
<input type="hidden" name="avatar[0][preview][width]">
<input type="hidden" name="avatar[0][preview][height]">
```

Declare only the keys your route returns; a declared sub-field the response does
not carry is left empty.

A reset or a delete takes the declared sub-fields out of the form with their
file, and the next successful staging puts them back and fills them. *Changed in
0.7.6:* the next selection put them back, empty, before its staging answered, so
a failed staging left them in the form, empty. *Changed in 0.7.4:* they used to
stay out of the form, so the next file's preview was not submitted.

*Changed in 0.6.29.* A form that declared no `[preview][...]` sub-fields used to
receive a flat `<prefix>[0][preview]` field holding the literal text
`[object Object]` whenever the response carried a `preview` object; it now posts
no `preview` field at all. If your server keyed on that field's presence, key on
its value instead.

---

### Upload progress

*New in 0.5.24.* The staging POST reports real transfer progress
(`xhr.upload.onprogress` under the hood). Three opt-in surfaces:

**Declarative indicator.** Point `data-gina-form-upload-progress` at an element
id, or simply add an element with the default id `<fieldId>-progress` next to
your input — the indicator activates only when the element exists. A native
`<progress>` element tracks uploaded/total bytes (and shows the browser's
indeterminate animation while the length is unknown); any other element gets the
integer percentage as text. Every target also carries two attributes you can
style against — `data-gina-upload-progress` (the percent, absent while
indeterminate) and `data-gina-upload-progress-state` (`preparing`, `uploading`,
`indeterminate`, `processing`, `complete`, `error`). Visible wording on the
indicator itself is yours, via CSS on the state attribute.

*Changed in 0.6.4.* An indicator that is **not** a native `<progress>` now also
carries `role="progressbar"` with `aria-valuemin="0"`, `aria-valuemax="100"` and
`aria-valuenow` — without them it is unlabelled text to assistive technology.
`aria-valuenow` tracks `data-gina-upload-progress` exactly, which means it is
**absent** while the upload is indeterminate and on error: an absent value is
how a progressbar reports "unknown", whereas a stale or zeroed one would be read
as real progress that has stalled. A native `<progress>` is left untouched — it
already exposes all of this, and an explicit role could override the implicit
one.

:::note
A progressbar is generally only read when it is focused or polled, so the role
alone does not tell a screen-reader user that anything happened. Gina therefore
also announces the **transitions** — once when staging begins and once when it
succeeds — through the live region described in
[Translating the status announcements](/guides/forms-and-validation#translating-the-status-announcements).
Per-frame progress is deliberately never announced: a polite live region
coalesces but does not throttle, so announcing every frame would bury everything
else on the page. A failed upload announces the server's own error message
instead of a generic one.
:::

```html
<input
  type="file"
  id="avatar"
  name="avatar"
  data-gina-form-upload-action="/media/stage"
  data-gina-form-upload-on-progress="onAvatarProgress">
<progress id="avatar-progress"></progress>
```

**Window callback.** `data-gina-form-upload-on-progress` names a function
registered on `window` (a bare identifier, same convention as `-on-success`).
It receives `(event, result)` where `result` is:

```json
{
  "status": 100,
  "progress": 42,
  "loaded": 1048576,
  "total": 2485760,
  "lengthComputable": true,
  "files": ["photo1.jpg", "photo2.jpg"]
}
```

`progress` is `null` while the browser cannot compute the length. One staging
request carries **every file of a selection**, so progress is per-request — the
`files` array tells you which files the numbers cover.

**Form event.** The same payload rides the registered `uploadProgress` form
event on the virtual upload form, for code that holds the form instance.

The indicator's lifecycle is managed end-to-end: `preparing` from the moment a
file is selected (file reading and body assembly happen before the first network
frame), `processing` once the browser has finished sending the bytes, `complete`
fills the bar on success, a staging error empties it (state `error` — the error
message renders in the `-error` element as usual, see
[When staging fails](#when-staging-fails)), and removing a staged file
(reset/delete) clears the indicator entirely.

*The `processing` state is new in 0.5.25.* It covers the server post-processing
window — the seconds a server can spend rendering a preview, transcoding or
scanning after the last byte lands. It advances the state attribute **only**:
value, max and `data-gina-upload-progress` are left untouched, so a determinate
bar stays visually full (and an indeterminate one keeps animating) rather than
appearing frozen. Style it like any other state:

```css
#avatar-progress[data-gina-upload-progress-state="processing"] {
    opacity: .6;
}
```

### When staging fails

The server's error message shows in the input's error element
(`data-gina-form-upload-error`, default `<fieldId>-error`) and is announced
through the form's live region. *Changed in 0.7.2:* it is always written as
**text** — a reverse proxy's HTML error page, or a message that echoes the file
name, shows as characters, never as markup.

*Changed in 0.7.2:* the error element is optional. Without one, the message is
announced through the form's live region, the `data-gina-form-upload-on-error`
callback still runs, and in dev mode a console warning names the missing
element. Before 0.7.2 a missing element made the client throw before the
callback, which then never ran. The element is the one the **file input**
names: the attribute used to be read from the form's last input, so a custom
`data-gina-form-upload-error` was honoured only when the file input came last.

A request that ends without an answer (XHR status `0`) — a dropped connection, a
reverse proxy refusing an oversized body while the browser is still sending it,
a navigation away from the page — shows
*"Transport failure: the request did not complete"*. Translate it through
`gina.config.a11y.transportError` (see
[Translating the status announcements](/guides/forms-and-validation#translating-the-status-announcements)).
The result passed to `data-gina-form-upload-on-error` carries `transportError: true`
and a `reason`: `'unload'` when the page was being navigated away from,
`'transport'` otherwise. *Changed in 0.7.2* — the text used to say the request
"did not reach the server", which is false for the proxy and navigation cases,
and could not be translated.

*Changed in 0.7.6.* A failed staging leaves the files the input held as they were.
They keep their previews, their reset or delete links and their hidden fields,
and the form submits them as before; the file that failed is not submitted.
Before, the failure emptied the preview container, taking its previews and any
link inside it off the page; the links outside it then did nothing, and the
hidden fields the failed file had added were submitted empty.

*Changed in 0.7.9.* A failed staging also empties the file input, so the same file
can be chosen again. Before, the input still named the file that failed, and
Chromium answers a pick of the file an input already holds with a `cancel` event,
not a `change`, so choosing it again staged nothing, even once the network was
back. The files the input held before keep their previews, links and hidden
fields. A staging that a newer selection
[cancelled](#choosing-another-file-while-one-is-uploading) does not fail, so the
newer selection stays on the input while it uploads.

### Refused before staging

*New in 0.7.11.* A staged input checks the files it is given, chosen in the
picker or dropped on its [zone](#drag-and-drop-dropzone), before it sends
anything, and refuses the whole selection when one of them cannot or should not
be sent:

- **no staging action**: the input has no `data-gina-form-upload-action` and the
  page has no `upload-to-tmp-xml` route to fall back on (see
  [You provide the staging routes](#you-provide-the-staging-routes)); every file
  is refused, with *"photo.png was not uploaded"*;
- **a type the input's `accept` excludes**: *"photo.png was not uploaded: this
  type of file is not accepted"*;
- **a file over `data-gina-form-upload-max-size`**: *"scan.pdf was not uploaded:
  the file is too large"*.

```html
<input type="file" id="proof" name="proof" multiple
    accept=".pdf, image/*"
    data-gina-form-upload-max-size="8MB"
    data-gina-form-upload-action="/media/stage"
    data-gina-form-upload-on-error="onProofError">
<p id="proof-error"></p>
```

`accept` is read as the browser reads it: tokens separated by commas, each
trimmed and case-insensitive. A `.ext` token matches the end of the file name
(`.pdf` matches `SCAN.PDF`), a `type/*` token the start of the file's type
(`image/*` matches `image/png`), `*/*` any file, and any other `type/subtype`
token the type exactly. The type is the one the browser gives the file, so a file
it gives no type matches only an extension token or `*/*`. A token of another
shape, such as `pdf` without its dot or a type with parameters like
`image/png;q=1`, is ignored, with a console warning in dev mode, and an `accept`
that holds no valid token checks no type.

`data-gina-form-upload-max-size` reads as
[`upload.maxFieldsSize`](#configuring-uploads) does: a number with an optional
`b`, `kb`/`k`, `mb`/`m` or `gb`/`g` (1024-based), a bare number in megabytes. It
applies to each file: a file the size of the limit passes, `0` or an empty value
sets no limit, and a value that does not parse checks no size, with a console
warning in dev mode.
The type is checked first, so a file refused for its type is not checked for its
size.

A refused selection sends nothing, and none of its files is staged, not even
those that passed. The message names the refused files, one line per reason (the
type, then the size), as text in the input's error element, and the form's live
region announces it. The `data-gina-form-upload-on-error` callback runs with
`(event, result)`; for a selection refused for both reasons, `result` is:

```js
{
  refused: true,
  reason: 'type',
  files: ['notes.txt', 'big.pdf'],
  error: 'notes.txt was not uploaded: this type of file is not accepted. big.pdf was not uploaded: the file is too large',
  transportError: false
}
```

`reason` is `'action'`, `'type'` (when a file was refused for its type) or
`'size'`, and `files` names every refused file. No `error.<id>` event is
dispatched, since no staging request exists. The input is emptied once its
`change` event is over; its zone goes back to `idle`; the files the input already
held keep their previews, links and hidden fields; and a staging of its earlier
selection still in flight finishes and takes the input over. In dev mode a
console error names the attribute that refused the files. The three messages
translate through `gina.config.a11y` (`uploadNotSent`, `uploadTypeRefused`,
`uploadSizeRefused`; see
[Translating the status announcements](/guides/forms-and-validation#translating-the-status-announcements)).

These checks only spare a request: the server stays the authority and enforces
the [upload group's](#configuring-uploads) `allowedExtensions` and
`upload.maxFieldsSize` whatever the client does. Keep `accept` in step with the
group: an `accept` that names fewer types than the group allows refuses the
others.

This is **browser-bundled**: rebuild your bundles (re-bake) to pick it up.

### Choosing another file while one is uploading

*Changed in 0.7.2.* Choosing another file while the input's previous file is
still being sent stages the new one. The earlier staging request is cancelled
and ends quietly — no error message, no `data-gina-form-upload-on-error`
callback — as a
[superseded request](/guides/forms-and-validation#a-superseded-request-is-not-an-error)
does. A submit already
[waiting for the upload](#submitting-while-an-upload-is-in-flight) waits for the
new request and sends its metadata. Before 0.7.2 the new selection was dropped
without a word while the input showed it, and the first upload then filled the
form with the metadata of the file the user had just replaced.

Cancelling the client's wait does not undo the server's work: the cancelled
request may have reached your staging action, which can see a request that ends
early, or store the file just before the cancel. No submitted form ever claims
that file — like one staged by a user who then left the page — so clean it up
the same way.

*Changed in 0.7.6.* While a file is uploading, the files shown keep working: their
reset or delete link removes them, as it did before the new file was chosen. The
new file takes the input over when its staging succeeds, and its preview, its
reset link and its hidden fields appear then. Before, the input already held the
new file during the upload: a saved file's delete link did nothing (a console
warning named the mismatch), and a staged file's reset also took the new file's
hidden fields out of the form, so the form submitted no file while the page
showed one.

### Submitting while an upload is in flight

*New in 0.7.2.* A submit made while one of the form's staged uploads is still
being sent **waits for it**. Nothing is posted yet: the submit control keeps its
[loading state](/guides/forms-and-validation#loading-state), and the form's live
region announces the wait once (`uploadPending`, default
*"Waiting for the upload to finish…"*, translatable through
[`gina.config.a11y`](/guides/forms-and-validation#translating-the-status-announcements)).
When the last upload of the form settles:

- **every upload succeeded** — the submit runs again the way it came in (the
  submit control, Enter, `requestSubmit()` or `$forms[id].submit()`), so the
  fields are collected afresh, with the metadata the uploads just wrote, then
  validated and sent once;
- **an upload failed** — the waiting submit is cancelled: nothing is sent, the
  loading state is released, and the upload's error shows as usual. The user
  submits again once the file is dealt with;
- **the form is reset** (*since 0.7.9*) — `form.reset()`, a reset button or
  `.resetFields()` cancel the waiting submit at once: the loading state is
  released and nothing is sent when the upload settles. A submit made after the
  reset, while the upload is still in flight, waits for it again. Before 0.7.9
  the waiting submit survived the reset and was sent with the restored values.

```mermaid
stateDiagram-v2
    [*] --> Waiting: submit while an upload is in flight
    Waiting --> Waiting: another upload of the form is still in flight
    Waiting --> Sent: every upload succeeded (fields collected again)
    Waiting --> Cancelled: an upload failed, the form was reset, or the form left the page
```

A second activation while the submit is already waiting adds nothing. A direct
`gina.validator.$forms[id].send(data)` call carries its own payload and is not
held. Before 0.7.2 the submit went out at once and posted the upload's hidden
fields empty.

### Rules on a staged input

*Changed in 0.7.9.* A rule declared under a staged input's name in the form's rule
file judges the files the input holds: the files it staged, a selection still
staging, and the saved files an [edit form](#saved-files-in-an-edit-form) shows.
The rules see the names of those files, joined with `, `, or `''` when the input
holds none. So `"isRequired": true` refuses a submit made while the input holds no
file, and marks the input `aria-invalid="true"`:

```json title="src/myapp/forms/rules/profile.json"
{
  "avatar": { "isRequired": true }
}
```

That value is for the rules only. The input's own value, the browser's
`C:\fakepath\<name>` placeholder, is never sent: the files reach your action through
their hidden fields. A staged input without a rule is collected as before, with no
value.

On a form with [live checking](/guides/forms-and-validation#live-checking), the
[submit control](/guides/forms-and-validation#the-submit-control) follows the
input's files: a required staged input keeps it gated until a file is chosen, and
gates it again when a reset, or a failed staging, leaves the input with no file.

*Changed in 0.7.11.* A rule that a
[`_case_` condition](/guides/forms-and-validation#conditional-rules) gives a staged
input judges its files the same way, also when the input has no rule of its own,
and the submit control follows the input's files when the form's rules hold a
`_case_` key. Before 0.7.11 such a rule was not applied when the rule file held one
`_case_` key, so a required staged input refused nothing; with two or more, the
condition of a key that was not the last one judged the input's own value, so an
edit form showing a saved file was refused, and a file just staged passed on the
browser's placeholder. A top-level key written as a regular expression that
matches the input's name is a rule of its own, as a rule under its name is.

One limit:

- **The server sees no field for an input with no file.** With the default prefix
  (the input's name), the same rules passed to
  `gina.plugins.Validator(rules, data, formId)` see the input's files as the array
  their `<prefix>[<index>][…]` fields make: `isRequired` passes with a file and
  refuses an empty array. An input that holds no file sends none of the fields gina
  writes for its files, and the validator checks only the fields present in the data
  it is given, so give it `''` under the input's name when the body has none, or
  check for the files in your action (see
  [Validating a submitted body in the controller](/guides/forms-and-validation#validating-a-submitted-body-in-the-controller)).

In 0.7.9, a staged input that had a rule of its own and that a matching `_case_`
condition named too also sent its own value (the names of its files, or an empty
string) with the form's data: when fields of its files came before it, that value
replaced their list under a top-level name or ended it under a nested one. From
0.7.10 it is left out, whichever rule judges the input.

From 0.7.2 to 0.7.8 no rule ran on a staged input, so `isRequired` let the form be
sent with no file. Before 0.7.2 the rules judged the input's own value, which the
form also sent.

## Drag-and-drop (dropzone)

*New in 0.5.24.* Any element can act as a drop target for a staged file input.
Point the input at it:

```html
<input type="file" id="avatar" name="avatar"
    data-gina-form-upload-action="/upload/tmp"
    data-gina-form-upload-dropzone="avatar-dropzone">

<div id="avatar-dropzone">Drop a picture here</div>
```

Files dropped on the zone go through the **exact same staging pipeline** as a
native picker selection — the [checks before staging](#refused-before-staging)
(*since 0.7.11*), group tagging, the staging POST, previews, hidden metadata
fields, reset/delete, and upload progress all behave identically.

Unlike the other target attributes, `data-gina-form-upload-dropzone` has **no
default id**: the attribute must name an element explicitly, and the feature
stays inactive without it (a named-but-missing element logs a console warning).
A dropzone serves exactly one input — the first input that claims it wins.

The layer stamps two attributes on the zone for CSS styling (no wording is
ever written — labels are yours):

- `data-gina-upload-dropzone` — set at bind time to the owner input's id.
- `data-gina-upload-dropzone-state` — `idle` (bound, nothing dragged), `over`
  (a file drag is hovering), `dropped` (files dropped, upload in flight), then
  back to `idle` when the upload completes or fails, and when a staged file is
  removed.

```css
#avatar-dropzone[data-gina-upload-dropzone-state="over"] {
    outline: 2px dashed #4a90d9;
}
```

Only **file** drags react: dragging text or a link over the zone does nothing,
so native behaviour is preserved. Dropping several files on an input without
the `multiple` attribute keeps the **first file only** (with a console
warning) — the server-side group rules (`isMultipleAllowed`) still apply
regardless.

A bare file input already accepts a file dropped directly **on the input
itself** in every modern browser — that native path runs the same staging
pipeline with no attribute needed. The dropzone attribute exists to delegate a
larger, styled element.

This is **browser-bundled**: rebuild your bundles (re-bake) to pick it up.

### A zone that also opens the picker

The `<div>` zone above takes drops only: a click on it does nothing. To let a
click open the file picker too, make the zone a `<label>` and put the input
inside it, visually hidden:

```html
<label id="avatar-dropzone" class="dropzone">
    Drop a picture here, or click to choose one
    <input type="file" id="avatar" name="avatar" class="visually-hidden"
        data-gina-form-upload-action="/upload/tmp"
        data-gina-form-upload-dropzone="avatar-dropzone">
</label>
```

```css
.visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    overflow: hidden;
    clip: rect(0 0 0 0);
}
.dropzone:focus-within {
    outline: 2px solid #4a90d9;
}
```

A click anywhere on the label opens the picker, because a label activates the
input it holds, and a drop on it stages the files as above. The input stays in
the keyboard's tab order, and the `:focus-within` rule outlines the zone while
the input has the focus, since the input itself cannot be seen. Hide it this
way rather than with `display: none`: a click on the label still opens the
picker, but the Tab key skips a `display: none` input, so the upload cannot be
reached from the keyboard. Give the input the other attributes it needs (a
preview container, a group) as in [Wire it up](#wire-it-up).

## Limitations and gotchas

- **Multipart text fields are capped.** Text (non-file) fields are captured
  onto `req.body` / `req.post` since 0.5.16, subject to `upload.maxTextFields`
  (default `1000`) and `upload.maxTextFieldSize` (default `"1MB"`) — a request
  breaching either is rejected with HTTP 400. On earlier versions those fields
  are dropped entirely. See the [note above](#receiving-uploads-in-a-controller).
- **`untagged` is the permissive default — restrict it if you need to.** A file
  with no group is treated as `untagged`, which ships with `allowedExtensions: "*"`
  (any extension) and `isMultipleAllowed: true`. A group that is *not* configured is
  rejected (HTTP 400), and every configured group's rules — `untagged` included —
  are enforced. But because untagged accepts any extension by default, a client can
  still sidestep a restrictive *named* group by tagging its file `untagged`: if you
  rely on an allow-list, give `untagged` its own `allowedExtensions`, or require an
  explicit group.
- **The client checks only what you declare; the server stays the authority.**
  *Since 0.7.11* a staged input refuses a file its `accept` excludes, or one over
  its `data-gina-form-upload-max-size`, before sending it (see
  [Refused before staging](#refused-before-staging)); without those attributes it
  checks neither, and before 0.7.11 it checked nothing. Either way the checks
  that count are the server's (the upload-group rules and `upload.maxFieldsSize`):
  a client can skip the page's script, so do not assume the browser blocked
  anything.
- **A staging request that never answers keeps a waiting submit waiting.** The
  client sets no timeout on staging requests, so a submit
  [waiting for an upload](#submitting-while-an-upload-is-in-flight) stays waiting
  until that request settles. Make sure the staging route — and any proxy in
  front of it — always answers.

---

## See also

- [Controllers](/guides/controller) — `self.store()`, `self.renderJSON()`,
  `self.throwError()`, and reading the request.
- [Forms and Validation](/guides/forms-and-validation) — the
  `data-gina-form-*` form layer the upload attributes extend.
- [Storage](/guides/storage) — where uploaded files can go instead of a plain
  directory: content-addressed and sharded layouts, deduplication, size tiering,
  resumable streams, and HTTP Range serving. Its
  [Performance, stated plainly](/guides/storage#performance-stated-plainly)
  section carries the measured tuning guidance — the 64KB size-tiering knee and
  the `fsync` throughput crossover — and says which defaults are benchmarked and
  which are merely reasoned. The upload parser itself exposes only limits, not
  tuning knobs.
- [settings.json](/reference/settings) — the `upload` configuration block.
