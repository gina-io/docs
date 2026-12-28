---
title: Forms and Validation
sidebar_label: Forms & Validation
sidebar_position: 3.5
description: Validate forms with Gina's shared rule engine — one rule set that runs live in the browser for UX and again on the server for trust. Covers rule files, the data-gina-form-* attributes, live checking, submit gating, AJAX submission, CSRF, error display, and the server-side routing validator.
level: intermediate
prereqs:
  - '[Routing](/guides/routing)'
  - '[Controllers](/guides/controller)'
  - '[Views and templates](/guides/views)'
---

# Forms and Validation

Gina ships a form validator built on a single rule engine that runs in **two
places from one definition**:

- **In the browser**, the validator self-runs at page load. It binds your forms,
  checks fields live as the user types, gates the submit button, renders error
  messages, and submits over AJAX — no JavaScript to write.
- **On the server**, the same rule grammar validates incoming URL parameters
  through a route's `requirements`, so a request that fails validation never
  reaches your controller.

You write the rules once, as JSON. The browser uses them for fast feedback; the
server uses them to keep bad input out. The two halves never disagree, because
they execute the same code.

:::tip Where to go for the rule catalog
This guide is the how-to. For the full list of rules, transforms, signatures,
default messages, and chaining gotchas, see the
[Validation rules reference](/reference/validation-rules).
:::

---

## How live validation works

When the page loads, the validator scans every `<form>`, matches it to a rule
set, and wires the events below. Each keystroke or change runs a two-stage pass:
the touched field updates its own error display, then the whole form is
re-checked to enable or disable the submit button.

```mermaid
flowchart TD
    A["Page load"] --> B["Validator scans every &lt;form&gt;<br/>resolves its rule set"]
    B --> C["Bind fields + submit control"]
    C --> D{"User edits a field"}
    D --> E["Validate the touched field"]
    E --> F["Render error / warning<br/>on that field only"]
    E --> G["Re-validate the whole form"]
    G --> H{"All fields valid?"}
    H -->|yes| I["Enable submit button"]
    H -->|no| J["Disable submit button"]
    I --> K{"User submits"}
    K --> L["Cancel native submit<br/>collect + validate all fields"]
    L --> M{"Form valid?"}
    M -->|yes| N["Send over AJAX<br/>(+ CSRF header)"]
    M -->|no| O["Focus the first invalid field"]
    N --> P["success / error callback"]
```

---

## Step 1 — Define a rule set

Rule sets are JSON files under your bundle's `forms/rules/` directory:

```
src/<bundle>/forms/rules/<name>.json
```

Each top-level key is a **field name** (matching the `name` attribute of an
input). Its value is an object of `ruleName: argument` pairs:

```json title="src/myapp/forms/rules/signup.json"
{
  "email": {
    "isRequired": true,
    "isEmail": true
  },
  "password": {
    "isRequired": true,
    "isString": [8, 72]
  },
  "age": {
    "isInteger": true
  }
}
```

The argument shape depends on the rule:

| Value in JSON | Passed to the rule as | Example |
|---|---|---|
| `true` | a single `true` argument | `"isRequired": true` |
| a number | one scalar argument | `"isString": 8` (minimum length 8) |
| a string | one scalar argument | `"isDate": "dd/mm/yyyy"` |
| an array | spread as positional arguments | `"isString": [8, 72]` → min 8, max 72 |

:::note Order matters
Rules run in the order they appear. `isRequired` must come **first** — the
"optional fields may be left blank" behaviour keys off whether `isRequired`
already recorded an error. See
[Chaining and ordering](/reference/validation-rules#chaining-and-ordering) in
the reference.
:::

A key can also be a regular expression written `/pattern/flags`: its rules
apply, in the browser, to every field whose `name` it matches. `[` and `]`
match themselves, so `"/^items[/"` covers `items[0][qty]` and `items[1][qty]`.
A field that has a key of its own keeps that key's rules, and the first
regular expression that matches a field wins. A `$` is part of the pattern; it
is never replaced by a field's value.

Sub-directories become dotted paths: `forms/rules/account/signin.json` is the
rule set `account/signin`. The full catalog of rules lives in the
[Validation rules reference](/reference/validation-rules).

### Conditional rules

A `_case_<field>` key gives other fields rules only while `<field>`, the
driving field, has a given value. It holds a list of `conditions`, and each
condition names a `case` and the `rules` it applies:

```json title="src/myapp/forms/rules/account.json"
{
  "kind": { "isRequired": true },
  "_case_kind": {
    "conditions": [
      { "case": "pro", "rules": { "company": { "isRequired": true } } },
      { "case": ["pro", "association"], "rules": { "registration": { "isRequired": true } } },
      { "case": "/^(individual|student)$/i", "rules": { "company": { "exclude": true } } }
    ]
  }
}
```

A `case` takes one of three forms:

| `case` | The condition applies when the driving field's value |
|---|---|
| a value: `"pro"`, `true` | equals it |
| an Array: `["pro", "association"]` | equals one of its items |
| a string written `/pattern/flags`: `"/^(individual\|student)$/i"` | matches that regular expression (*since 0.7.5*) |

Every condition whose `case` matches applies. A regular expression is read as
written, so `[ab]` is a character class. To compare with a value that itself
starts and ends with a slash, put it in an Array (`["/fr/"]`).

A key of a condition's `rules` can be a regular expression too, read as a
top-level one is — unlike a `case`, it reads `[` and `]` literally — and the
condition gives its rules to every field the key matches, the driving field
aside (*since 0.7.5*; before, such a key applied only when its `_case_` block
was not the last one of the rule set, and only to fields already collected):

```json
{ "case": true, "rules": { "/^items[/": { "isRequired": true } } }
```

A field the condition also names by its own key keeps that key's rules.
Checkboxes required this way must be ticked: at least one of several that share
a name, each one of several with distinct names.

---

## Step 2 — Bind a form to its rules

Point a form at a rule set with `data-gina-form-rule`. The value is the rule-set
name (a `/`- or `.`-separated path resolved against `forms/rules/`):

```html
<form id="signup" data-gina-form-rule="signup" method="POST" action="/signup">
  <label>
    Email
    <input type="email" name="email" data-gina-form-field-label="Email">
  </label>

  <label>
    Password
    <input type="password" name="password" data-gina-form-field-label="Password">
  </label>

  <label>
    Age
    <input type="text" name="age" data-gina-form-field-label="Age">
  </label>

  <button type="submit">Create account</button>
</form>
```

That is the entire integration. No script tag, no initialisation call. When the
page loads, Gina:

1. finds the form, resolves the `signup` rule set, and binds each named field;
2. turns **live checking on** (it is on by default for any rule-bound form);
3. tracks the `<button type="submit">` as the form's **submit control** and
   marks it `data-gina-form-submit-gated` while the form is invalid;
4. publishes the running instance as `window.gina.validator`.

:::note Binding by form id
If you omit `data-gina-form-rule`, Gina also matches the **form's `id`**
(with `-` treated as `.`) against your rule-set names. A `<form id="signup">`
with no `data-gina-form-rule` still picks up `forms/rules/signup.json`.
A form with neither a matching rule set nor any `data-gina-form-*` attribute is
left untouched — it keeps its native submit, even on a page that declares rules
for other forms.
:::

---

## Live checking

Live checking is **on by default** for every rule-bound form. As the user
interacts with a field, Gina validates it and updates its display; it also
re-checks the whole form to enable or disable the submit control.

To turn it off for a specific form, set the attribute explicitly to `false`:

```html
<form id="signup" data-gina-form-rule="signup" data-gina-form-live-check-enabled="false">
```

:::note
On versions before 0.6.1 the explicit `"false"` was ignored for rule-bound
forms — the form got live checking anyway. Fixed in 0.6.1; see the
[migration notes](/migration).
:::

A few behaviours worth knowing:

- **Only the touched field shows its error.** The whole-form pass controls the
  submit button, but error messages appear for fields the user has actually
  interacted with — untouched invalid fields stay quiet until submit.
- **A value your script writes is not a touch (since 0.7.8).** `el.value = …` from a script re-checks
  the form: the submit control opens or closes, and the error is stored, so a click on a gated submit
  control reveals it. It paints nothing new: no message, no `aria-invalid`, nothing in the live region.
  If the field already shows a message, that message changes or clears. To show the error at once,
  dispatch a real `change` after the write:
  `el.dispatchEvent(new Event('change', { bubbles: true }))`. Before 0.7.8 the write painted the error
  on a field nobody had touched. A write to a `<textarea>`, or to a `tel`, `url`, `search`, `time`,
  `datetime-local`, `month` or `week` input, re-checks nothing, as before: dispatch `change` after it.
- **A reset runs no live check (since 0.7.8).** `form.reset()`, a reset button and the handle's
  `.resetFields()` restore the values, clear the error display and re-read the submit control. Nothing
  is painted or announced, and a `query` answer that comes back afterwards is dropped. Before 0.7.8 each
  field ran its own check: the live region announced an error and kept it, a required checkbox or radio
  stayed in error, and `.resetFields()` alone left every empty required field in error.
- **A reset also restores custom elements and cancels a waiting submit (since 0.7.9).** A
  [form-associated custom element](#form-associated-custom-elements) runs its own
  `formResetCallback`, and a submit waiting for a staged upload is cancelled (see
  [Submitting while an upload is in flight](/guides/file-uploads#submitting-while-an-upload-is-in-flight)).
  Before 0.7.9 a custom element kept its last value, and the waiting submit was sent once the upload
  succeeded.
- **A destroyed form runs no pending check (since 0.7.9).** A field's check waits for a pause in the
  typing, a radio or checkbox pick's runs just after the pick, and a `query` rule's waits for its
  answer. When the form is destroyed meanwhile (`.destroy()`, which a popin also runs on the forms of
  the content it replaces) or the field is moved out of its form, that check now stops with it and
  paints nothing. Before 0.7.9 it threw an uncaught `TypeError` (« Cannot set properties of undefined
  (setting 'isValidating') »), which reached the console and any handler you attach to uncaught errors.
- **Give each control its own `id`.** Live checking keys its listeners on the control's `id`. Of two
  controls that share one, in one form or in two, only the first is live-checked: the second shows no
  error, and its form's submit control stays gated while the user types. Duplicate ids are invalid HTML,
  and since 0.7.8 the bind says so in the console, once per form and id. A reset now works on the form's
  own controls; before 0.7.8 the second form's reset wrote to the first form's field and painted its
  error.
- **Warnings vs. errors.** While a field is still being edited it shows only a
  soft *warning* border (`form-item-warning`) — the error message itself stays
  hidden. Once the field is committed (blur, or submit), it becomes a hard
  *error* (`form-item-error`) and its message is revealed. Style these two
  classes to taste.
- **Field labels.** `data-gina-form-field-label` provides the human label used
  in messages — the `%l` placeholder in a message resolves to it.
- **Autofilled fields are live-checked too (since 0.6.27).** A browser or
  password-manager fill lands without a keystroke, so nothing used to re-check
  the form: the submit control kept the gated look it was given at bind time
  while the user looked at a completed form. Gina's stylesheet now gives every
  autofilled control (`:autofill` / `:-webkit-autofill`) a 1ms keyframe named
  `gina-autofill-start`, and the validator treats the resulting
  `animationstart` as that field's own live check: a readable value is
  validated like a typed one, so the gate opens or the field shows its error.
  Chrome keeps an autofilled value away from script until your first click or
  keystroke on the page; such a field no longer counts against the gate and
  shows no false "required" error, and the submit-time check still refuses to
  post it while it is withheld. The hook is an un-layered rule, so a project
  reset such as `input { animation: none }` does not disable it — but a rule of
  your own on the same pseudo-class that sets `animation-name` would replace
  it; keep `gina-autofill-start` there if you restyle autofilled inputs.
  Submitting while the browser still withholds the value rejects that field
  with the **`isRequiredAutofill`** label (*Filled in by your browser: click
  the field to confirm it*) instead of the plain required one, and marks the
  control `data-gina-form-autofill-withheld="true"` while it is in that state
  — a hook for your own styling. The key localizes like any other built-in
  label (see [Localizing built-in error labels](#localizing-built-in-error-labels)).
- **On Safari, a field with `autocomplete="off"` is `readonly` until it has
  focus.** Safari ignores `autocomplete="off"` but its form fill skips a readonly
  control, so on a live-check form the validator marks an `<input>` with that
  value (or `"false"`) `readonly` when it binds, lifts that on `focusin` and
  restores it on `focusout`. Every key is native (*changed in 0.7.8*, see the
  [migration notes](/migration)), and Safari's own list of suggestions can still
  show. The attribute reads `readonly="gina"`, and only that value is lifted: a
  `readonly` you write, in the markup or from a script at any time, stays. A
  field that already has focus when it binds takes it on blur, and `.destroy()`
  and `.unbind()` remove gina's. The check reads the user agent, a `Safari` token with no `Chrome` or `Chromium` token, so it covers
  Safari and the iOS browsers that run its engine; a `<textarea>` or a custom
  element is left alone. A test driver meets this state: Playwright's WebKit
  carries such a user agent, and its `fill()` requires an editable element
  before it focuses, so it waits until the test times out
  (`element is not editable`). Call `focus()` first.
- **A field made required by a conditional rule is live-checked (since
  0.7.5).** A `_case_<field>` block gives a field rules only once another field
  takes a given value, for example `company` required only when `kind` is
  `pro`. Before 0.7.5 only a field with rules of its own got a live listener,
  so once its condition applied, typing into such a field never re-checked the
  form: the submit control kept its gated mark and a click on it was refused.
  A field that a `_case_` condition names is now wired when the form is bound;
  until its condition applies, only the whole-form check runs for it.
- **A conditional rule stops applying when its condition no longer holds
  (since 0.7.5).** Before 0.7.5, once a `_case_<field>` condition had applied,
  its rules stayed applied after the driving field changed back: the submit
  control kept its gated mark and the click on it was refused, although the
  form was valid. Two forms bound to the same rule set could gate each other
  the same way. Each check now starts from the rules you declared and applies
  only the conditions that hold for the current values. A rule set with a `$`
  reference was not affected.
- **`tel`, `url`, `search` and the date and time inputs are live-checked
  (since 0.7.5).** `tel`, `url`, `search`, `time`, `datetime-local`, `month`
  and `week` fields now get the same live check as `text`, `email`,
  `password`, `number` and `date` fields. Before 0.7.5 typing into one never
  re-checked the form, so the submit control kept the gated mark it had at
  bind time and a click on it was refused. `range` and `color` inputs are still
  not live-checked.

### Accessibility

Error rendering is wired for assistive technology out of the box:

- committed errors set `aria-invalid="true"` on the field (mirroring the native
  `:user-invalid` state);
- each error message is linked to its field with `aria-errormessage` (Gina does
  not override an `aria-errormessage` you set yourself);
- a visually-hidden `role="status" aria-live="polite"` region announces
  blur-time errors. Gina appends this region to the `<form>` when the form is
  bound, so it is already in the page before any error occurs — a live region
  that is created and filled in the same moment is often skipped by screen
  readers, which is why it is not created on demand. It stays inside the form
  on purpose: a form shown in a popin lives inside a modal `<dialog>`, and
  everything outside that dialog is inert, so a region placed elsewhere in the
  page would go unannounced there. Expect one extra hidden `<div>` per bound
  form if you inspect the DOM or write structural CSS selectors;
- on a failed submit, focus moves to the **first invalid field in document
  order**, so screen readers announce it immediately. A field that cannot
  actually take focus — a custom element with neither `tabindex` nor
  `delegatesFocus`, whose `focus()` does nothing — is skipped rather than
  ending the search;
- while a field is being edited, its committed error message is hidden from
  view but **not** from assistive technology. The message keeps
  `aria-invalid="true"` pointing at it, so returning to the field still
  announces the reason. If you write structural CSS, note that such a message
  carries the `hidden` class *and* inline positioning that keeps it rendered
  at 1×1 rather than `display: none`;
- re-triggering the **same** error announces it again. A polite live region is
  only announced when its content changes, so Gina appends a no-break space to
  an otherwise identical message; the announced text is unchanged.

#### While a form is submitting

Gina disables the submit control for the duration of the request. Because a
disabled control cannot hold focus, the browser moves focus to the document
body — so Gina returns focus to that control once the request settles. It does
this only if nothing else claimed focus in the meantime, so if your response
opens a popin, redirects, or focuses a field of its own, that decision wins.

While the request is in flight the trigger carries `aria-busy="true"`, and the
live region announces the start once. Completion is deliberately silent: an
errored response already announces its field errors, and a second announcement
in the same moment can cut those off. A submit rejected by client-side
validation never announces anything, because no request was made.

:::note
`aria-busy` is set on the **trigger**, not on the `<form>`. The live region lives
inside the form, and an ancestor marked busy *may* be treated by assistive
technology as a reason to defer announcements in that subtree — which would
silence the very region used to announce. ARIA does not specify this either way,
so the placement is a precaution rather than a requirement; VoiceOver on Chrome
was measured announcing normally from inside a busy ancestor.
:::

#### Translating the status announcements

The strings Gina announces on its own behalf default to English and are
overridden through `gina.config.a11y`:

```javascript
// once at boot, typically keyed off the negotiated culture
gina.config.a11y = {
    submitting     : 'Envoi…',
    // staged uploads — see the File uploads guide
    uploadStarted  : 'Envoi du fichier commencé',
    uploadComplete : 'Fichier envoyé',
    uploadPending  : 'En attente de la fin de l’envoi…',
    fileRemoved    : '%s supprimé',
    // a selection a staged input refuses before staging (since 0.7.11)
    uploadNotSent     : '%s n’a pas été envoyé',
    uploadTypeRefused : '%s n’a pas été envoyé : ce type de fichier n’est pas accepté',
    uploadSizeRefused : '%s n’a pas été envoyé : le fichier est trop lourd',
    // a request that ends without an answer
    transportError : 'Échec du transfert : la requête n’a pas abouti'
};
```

Anything you do not translate keeps its English default. These are separate
from rule error labels, which are keyed by rule name and set with
[`setErrorLabels`](#overriding-a-label-at-runtime).

`fileRemoved` takes a `%s` placeholder, replaced with the file name, and the
three upload refusals take one replaced with the names of the refused files,
joined with `, ` — keep it in your translation, and put it wherever the sentence
needs it.

| Key | Default | Announced when |
| --- | --- | --- |
| `submitting` | `Submitting…` | a form submit request starts |
| `uploadStarted` | `Upload started` | files are selected and staging begins |
| `uploadComplete` | `Upload complete` | the staging request succeeds |
| `uploadPending` | `Waiting for the upload to finish…` | a submit waits for one of the form's staged uploads ([details](/guides/file-uploads#submitting-while-an-upload-is-in-flight)) |
| `fileRemoved` | `%s removed` | a staged file's reset/delete control removes it |
| `transportError` | `Transport failure: the request did not complete` | a request ends without an answer (status `0`): it is the failure's `data.error`, which a staged upload shows in its error element and announces |
| `uploadNotSent` | `%s was not uploaded` | a staged input with no staging action refuses a selection before any request; shown in its error element and announced ([details](/guides/file-uploads#refused-before-staging)) |
| `uploadTypeRefused` | `%s was not uploaded: this type of file is not accepted` | a staged input's `accept` refuses a file before staging |
| `uploadSizeRefused` | `%s was not uploaded: the file is too large` | a file over the input's `data-gina-form-upload-max-size` is refused before staging |

*The `uploadStarted`, `uploadComplete` and `fileRemoved` keys are new in 0.6.4;
`uploadPending` and `transportError` are new in 0.7.2; `uploadNotSent`,
`uploadTypeRefused` and `uploadSizeRefused` are new in 0.7.11.*

---

## Checkboxes

*Changed in 0.5.18.*

A checkbox follows the HTML standard: the **`checked` attribute decides its
initial state**, and the **live checked state decides what is posted**. The
`value` attribute never drives the rendering.

```html
<label>
  <input type="checkbox" name="remember" {% if user.remember %}checked{% endif %}>
  Remember me
</label>
```

### What gets posted

Gina classifies a checkbox as **boolean** when any of these hold:

- it has **no `value` attribute**, or
- its `value` reads `true` or `false`, or
- its validation rule declares `isBoolean`.

A boolean checkbox always posts a real JSON boolean — `true` when checked,
`false` when not — derived from its live checked state. Anything else is a
**value-carrying** checkbox (ids, emails, any payload): it posts its `value`
string when checked and is absent from the payload when not, exactly like a
plain HTML form.

A value-carrying checkbox whose rule says `"isRequired": true` must be
**ticked**: unticked, it is collected as an empty value and the required check
refuses the submit — several boxes under one name: at least one ticked; boxes
with distinct names: each one (*since 0.7.5* — before, no rule judged an
unticked one and the form posted without it). A disabled box is left out as
before, and a box with no rule or with `"isRequired": false` stays absent when
unticked. On a boolean checkbox, `isRequired` accepts `false`: the box posts
its state either way.

Two consequences worth naming when migrating a server: a value-less checkbox
used to post the string `"on"` when checked and nothing when unchecked — it
now posts `true`/`false` in both states, so read the boolean rather than
testing for `"on"` or for the field's mere presence. And a `FormData` you
build yourself and hand to `.send()` is posted with native multipart semantics
(entries verbatim, unchecked boxes omitted) — the classification above applies
to the fields gina collects from the form.

Before 0.7.5, a checkbox whose rule says `"isRequired": false` and that was
unticked when a check ran was left out of the posted data, even after the user
ticked it. Since 0.7.5 a ticked checkbox is posted whatever ran before.

```json
{ "remember": { "isBoolean": true } }
```

### Migrating from value-driven state

Before 0.5.18, a checkbox whose `value` read `true` was ticked at bind time by
the framework (a value-less one was ticked on form *reset*, through the cached
default state), `value="false"` un-ticked it, and the posted boolean was
derived from the `value` string. If your markup relied on that — e.g.
`value="{{ flag }}"` with no `checked` attribute — it renders unticked under
the corrected model. Two ways forward:

- **Migrate the markup** (recommended): render the state as the standard
  attribute — `{% if flag %}checked{% endif %}` — and keep or drop `value` as
  you wish.
- **Opt the form into the legacy behavior** while you migrate: set
  `data-gina-form-checkbox-value-as-state="true"` on the `<form>`. The opt-in
  is **deprecated** and kept as a transitional aid only.

In the default mode, a console warning flags the markup whose meaning changed,
in both directions: a checkbox whose `value` reads `true`/`on` without a
`checked` attribute (it used to render ticked), and a checkbox carrying the
`checked` attribute whose `value` — or `data-value` — reads `false` or empty
(it used to render unticked, and now stays ticked). Each field warns once.

---

## Radio groups

*Changed in 0.6.3.*

A radio group is **one field**: the members share a `name`, the rule set keys
the group by that name, and the **checked member decides what is posted**.

```html
<fieldset>
  <legend>Plan</legend>
  <label><input type="radio" name="plan" value="starter"> Starter</label>
  <label><input type="radio" name="plan" value="team"> Team</label>
  <label><input type="radio" name="plan" value="enterprise"> Enterprise</label>
</fieldset>
```

```json
{ "plan": { "isRequired": true } }
```

### What gets posted

- The **checked member's `value`** string — `{ "plan": "team" }` here.
- A **boolean pair** — members whose `value` reads `true`/`false`, or whose
  rule declares `isBoolean` — posts a real JSON boolean instead, following the
  same classification as a [boolean checkbox](#checkboxes).
- **Nothing checked → the group is absent** from the payload, exactly like a
  plain HTML form — unless the rule declares `isRequired`, below.

### Required groups gate the submit

Before 0.6.3, `isRequired` on a radio group was never enforced in the browser:
an unchecked group was not collected at all, so no rule ever ran against it —
and a form whose only named controls were radio groups skipped client-side
validation entirely and submitted an empty payload. Since 0.6.3, an unchecked
**non-boolean** group whose rule declares `"isRequired": true` is collected as
an **empty value**, and the standard required check adjudicates it:

- at page load the form reads invalid, so under default-on
  [live checking](#live-checking) the [submit control](#the-submit-control)
  starts out marked `data-gina-form-submit-gated` with the
  `gina-form-submit-disabled` class;
- an attempted submit renders the group's error message and sends nothing —
  write a friendly message with
  [`setFlash`](/reference/validation-rules#setflash), or
  [translate](#localizing-built-in-error-labels) the built-in `isRequired`
  label;
- picking a member clears the error state, re-enables the submit control, and
  the submit posts the picked value.

A group that only a `_case_` condition makes required (no rule of its own,
`"isRequired": true` in the matching condition) is checked the same way once
the condition applies, from the first submit on (since 0.7.5). Before 0.7.5 the
first submit after the condition applied could go out without the group. See
[Live checking](#live-checking) for conditional rules.

A value-carrying [checkbox](#checkboxes) whose own rule says
`"isRequired": true` follows the same rule since 0.7.5: unticked, it is
collected as an empty value and refused until it is ticked (several boxes under
one name: at least one). Before 0.7.5 no rule judged an unticked one, so the
form posted without it.

Groups with **no rule**, **`isRequired: false`**, or an **`isBoolean`**
declaration are untouched by the 0.6.3 change — they keep their previous
shapes byte-identical. If a form of yours has been relying on the silent empty
submit, see the [migration notes](/migration).

### Group scoping

Membership follows **form ownership**, not the whole page: a group is the
form's own controls sharing a `name` — children of the `<form>`, plus any
control tied to it with the HTML `form` attribute. Two forms can each carry a
group of the same name without interfering; each form validates and posts only
its own members.

Each form also holds its **own copy of the rule set** it is bound to (*since
0.7.5*). What a binding derives from the form's own markup and writes into its
rules — the exclusion of its grouped fields, the boolean classification of its
checkboxes — and what its checks write never reach another form bound to the
same rule set, whether the two forms share a page, a popin, or a form id across
an in-dialog swap. Before 0.7.5 every such form shared one object, and the
submit and click checks read that object: a form could post without its ticked
value-carrying checkbox because another form had bound a hidden field of that
name first, or post `true` in place of a value because the other form's
same-name checkbox was boolean. To keep two forms' rules apart on an older
release, bind them to two rule sets.

---

## Fields that depend on a radio or checkbox

A field carrying `data-gina-form-element-group` follows the radio or checkbox
whose `id` it names, its **master**. While the master is checked, the field is
enabled and sent with the form; otherwise it is disabled, and left out of the
posted data as a disabled control is in a plain HTML form. Name the master's
`id`, not its `name`: the `name` is what groups the radios.

```html
<form id="subscribe" data-gina-form-rule="subscribe">
  <label><input type="radio" id="plan-monthly" name="plan" value="monthly" checked> Monthly</label>
  <label><input type="radio" id="plan-annual" name="plan" value="annual"> Annual</label>

  <!-- sent only while "Annual" is chosen -->
  <input type="text" name="discountCode" data-gina-form-element-group="plan-annual">
</form>
```

```mermaid
flowchart LR
    A["A radio or checkbox changes"] --> B{"Does the field name its id?"}
    B -- yes --> C{"Is it checked?"}
    C -- yes --> D["Field enabled and sent"]
    C -- no --> E["Field disabled and left out"]
    B -- no --> F["Field unchanged"]
```

- **At page load** each master's fields follow its `checked` attribute, wherever
  the master sits in the form.
- **A radio changes only the fields that name it.** Choosing a member of a group
  unchecks the others, so their fields are disabled; a radio of another group
  leaves them alone.
- **A checkbox can be a master** too: its fields follow its ticked state.
- **A checkbox under a master.** A checkbox can itself name a master, and a field
  can name both, separated by a space. The field is sent only while the master
  is checked and the checkbox ticked: a checkbox disabled because its own master
  is off counts as unticked.

  ```html
  <input type="checkbox" id="coupon-opt-in" name="couponOptIn" value="yes" data-gina-form-element-group="plan-annual">
  <input type="text" name="couponCode" data-gina-form-element-group="plan-annual coupon-opt-in">
  ```

- **A field whose group names no element** of its form is left as the HTML
  renders it.
- **Each id is matched whole** (*since 0.7.5*). A field's group is a list of ids
  separated by spaces, and a master drives the field only when its `id` is one of
  them: with masters `plan` and `plan-annual`, the radio `plan` drives the fields
  whose group names `plan`, never those naming `plan-annual`. The id is read as
  written, whatever characters it holds (`plan+1`, `opt*2`).

---

## The submit control

Gina deliberately does **not** disable the submit control while the form is
invalid. Disabling it until the form validates is the most widespread approach
in the wild, but it tells the user *no* without telling them *why* and offers
no route to find out — which is why the accessibility literature now treats
disable-until-valid as an anti-pattern: a natively disabled control is skipped
in the tab order, so a keyboard or screen-reader user can lose track of it
entirely, and disabled styling routinely fails contrast. Gina keeps the control
operable and answers an activation by revealing every invalid field and moving
focus to the first one — the pattern that literature recommends instead.

Further reading:
[Don't Disable Form Controls](https://adrianroselli.com/2024/02/dont-disable-form-controls.html)
(Adrian Roselli),
[Disabled Buttons UX](https://smart-interface-design-patterns.com/articles/disabled-buttons/)
(Smart Interface Design Patterns), and
[Making Disabled Buttons More Inclusive](https://css-tricks.com/making-disabled-buttons-more-inclusive/)
(CSS-Tricks).

The form's submit control is the element Gina marks while the form is invalid.
Gina discovers it automatically:

- a `<button type="submit">` owned by the form, or
- an `<a data-gina-form-submit="true">` acting as a submit link (anchors are not
  native form controls, so this attribute opts them in).

You do not need to give the button an `id` — Gina assigns one if it is missing.

While the form is invalid and live checking is on, Gina sets
`data-gina-form-submit-gated="true"` on the control and adds the class
`gina-form-submit-disabled`; both are removed as soon as the form validates. It
deliberately sets **neither** the native `disabled` property — a natively
disabled button emits no click event, so clicking it would give the user no
feedback at all — **nor** `aria-disabled`, which announces the control as not
operable to assistive technology while Gina deliberately answers a click here:
validation runs, every invalid field is revealed, and focus moves to the first
one, while the send stays blocked — or, since 0.6.7, when the only blocker is
an async `query` verdict still on the wire, the click instead starts a submit
cycle that waits for it (see the warning below). Before 0.6.5 this state was expressed with
`aria-disabled="true"`; if your CSS or tests select on that attribute, see the
[migration notes](/migration).

Since 0.6.5 the framework ships a modest default look for the state —
`cursor: not-allowed` plus `opacity: 0.7` on
`[data-gina-form-submit-gated="true"]` — deliberately without
`pointer-events: none`, which would swallow the very click the error reveal
answers. The default lives in the `gina` cascade layer, so **any rule of your
own overrides it** — whatever its specificity, wherever your stylesheet loads
(see [the default look](#the-default-look-and-how-to-replace-it) for the full
contract):

```css
[data-gina-form-submit-gated="true"] {
    opacity: .55;
}

/* or the class hook, unchanged across versions */
.gina-form-submit-disabled {
    outline: 2px dashed currentColor;
}
```

Because the trigger is genuinely operable (not `aria-disabled`),
disabled-control contrast exemptions do **not** apply — keep the dimmed style
readable.

:::warning The marker gates trusted gestures; the validity check gates everything else
Since 0.6.4 these markers are no longer purely presentational: Gina refuses a
click on a marked submit control outright — the invalid fields are revealed and
the first is focused, but the send is never reached. Since 0.6.7 that refusal
happens only when there is a settled verdict to show: when the **only** blocker
is an async `query` verdict still on the wire (no settled field carries a
committed error), the gesture proceeds instead — the submit cycle starts, the
loading state arms, and the pass waits for the verdict, sending exactly once
after a passing settle or rendering the errors and releasing the form on a
failing one. Since 0.6.5 the same gate
covers every **trusted gesture** into submit, read off the form's live
registered trigger: Enter inside a field, and a click that lands on markup
nested inside the button, such as
`<button type="submit"><span>Save</span></button>`, are refused the same way
while the trigger is marked — with the same 0.6.7 pending-verdict exception.

`gina.validator.$forms[formId].submit()` is not a gesture and is deliberately not
gated by the marker. What blocks it is Gina's validity check at submit time, and
that check runs whether or not a submit control was ever discovered.
`form.requestSubmit()` is refused like a gesture while the control is marked: the
browser sends the same trusted `submit` event for both.
Since 0.6.7 a programmatic submit issued while a `query` verdict is
on the wire also waits for it and completes — previously it could stall
silently.

The gate also honours a disabled state you author yourself: a submit control
you mark `aria-disabled="true"` (or natively `disabled`, where the browser does
not already enforce it) is refused the same way — and since 0.6.5 Gina never
auto-clears an `aria-disabled` you authored. It is yours until you remove it,
and the pending-verdict exception never overrides an authored mark.

So treat the markers as the affordance and the validity check as the guarantee.
There is no "block submit" data attribute. If a form has no discoverable submit
control Gina logs a console warning and you lose the invalid-state affordance,
but the form is still gated — so give every validated form a
`<button type="submit">` or an `<a data-gina-form-submit="true">` for the
affordance, not for the gate.
:::

To override the HTTP method a submit link uses, add
`data-gina-form-submit-method` (e.g. `"PUT"`).

### Automated testing: a gated submit trigger and click delivery

The not-ready state described above is expressed with
`data-gina-form-submit-gated="true"` and `.gina-form-submit-disabled` — never
with the native `disabled` property, and since 0.6.5 never with
`aria-disabled`. For automated tests that is good news: driver actionability
models key on native `disabled` and on `aria-disabled`, so a not-ready trigger
is as clickable to Playwright, Selenium or Cypress as it is to a user — the
click is delivered and answered with the error reveal, which is exactly the
shipped behaviour a test wants to exercise. (Before 0.6.5 this state carried
`aria-disabled="true"` and a driver could refuse the click as "not enabled";
if a test of yours works around that with `force: true` or an in-page
dispatch, the workaround is no longer needed here — it is harmless, but it
also bypasses the actionability signal that would catch a genuinely stuck
control.)

One window still refuses clicks: **while a submit is in flight**, the trigger
is genuinely locked — an `<a data-gina-form-submit="true">` carries
`aria-disabled="true"` for the request's duration, other controls are natively
`disabled`, and `data-gina-loading="true"` is set alongside. A driver that
clicks inside that window waits for actionability and fails the step,
**without ever dispatching a click** — Playwright's `locator.click()` is a
measured instance; Selenium and Cypress apply their own interactability rules.
Nothing in the page runs. There is no console error, no request, no state
change — and the driver's own message names the element you targeted, which
reads as though the element were at fault.

The reason this is worth a note rather than a footnote: "I clicked it and
nothing happened" and "the click was never delivered" produce identical
evidence, and only the second is a fact about the harness. The first is the
more interesting-sounding of the two, so it tends to win by default — and it
is the reading that gets reported as a validator or binding defect.

Confirm the click was dispatched before concluding anything about the
framework. Any of these will deliver it:

```js
// (a) in-page click, with the event observed — proves a click existed
//     rather than assuming
var delivered = await page.evaluate(function () {
    var el = document.getElementById('my-submit-trigger');
    var seen = false;
    function spy() { seen = true; }
    el.addEventListener('click', spy, true);
    el.click();
    el.removeEventListener('click', spy, true);
    return seen;
});

// (b) bypass the driver's actionability check
await page.locator('#my-submit-trigger').click({ force: true });

// (c) dispatch the event directly, in page context
await page.evaluate(function () {
    document.getElementById('my-submit-trigger')
        .dispatchEvent(new MouseEvent('click', { bubbles: true, cancelable: true }));
});
```

Prefer (a) when the question you are asking is "did the handler run?" — (b)
and (c) deliver the click, but (a) is the only one that reports back whether
an event actually existed, which is precisely the thing you were unsure
about.

Then assert the state change, not the absence of an error. A run in which
nothing was ever triggered looks exactly like a run in which everything
passed: both are quiet. If your test depends on the submit path having
executed, measure that it did — read the form's state off its handle
(`gina.validator.$forms[formId]`, see
[Programmatic API and events](#programmatic-api-and-events)), or count the
validation requests that followed a keystroke — and treat that measurement as
a precondition of the test rather than as part of its result.

If you read the handle, capture its state before the action as well as
after: a submit that ran and was released and one that never happened can
settle to the same resting state, so only the before/after transition is
conclusive. The request count needs no such care — it is the internals-free
route.

:::warning
Do not work around a refused in-flight click by stripping `aria-disabled` or
`disabled` from the locked trigger — a trigger with the lock removed is not
the control your users get. Wait for the release instead:
`data-gina-loading` flips to `"false"` the moment the request settles, and the
lock attributes are removed with it.
:::

---

## Loading state

While an action is running, Gina marks the control that started it with
`data-gina-loading="true"`, and flips it to `"false"` the moment that action
settles or is interrupted. Style the attribute to show a busy affordance.

It is written on:

- the form's submit control, for a validated submit;
- an `<a data-gina-link>`, for a link-plugin request;
- the control that opened a popin, for a popin load.

:::note A popin marks two different elements
The popin container also carries its own `data-gina-popin-loading` while it
fills. That is not the same signal and neither replaces the other: the container
attribute says *this popin is filling*, `data-gina-loading` on the trigger says
*this control is busy*. Style whichever you mean — the trigger attribute is the
one shared with submits and links, so a single rule covers every busy control on
the page.

A popin opened from a hover or focus preload that is still in flight arms its
trigger for that wait exactly like a cold load — `aria-disabled` on a link,
native `disabled` on other controls, plus `data-gina-loading="true"` — and
releases it when the preload settles, success or failure alike. An open served
instantly from an already-cached preload never flashes a busy state: there is
no wait to show.

The popin side of all this — preloading, modal modes and the full attribute
reference — is the [Popins and Dialogs guide](/guides/popin).
:::

:::note Link anchors need the link plugin activated
Unlike validated forms and popin triggers, `<a data-gina-link>` anchors are not
bound automatically on page load — the link plugin has no auto-boot. The
attribute stays inert until the page activates the handler once:

```js
require(['gina/link'], function (LinkHandler) {
    new LinkHandler({}).on('ready', function () {});
});
```

On a page that never activates it, clicking such an anchor starts no request —
and no `data-gina-loading` is ever written on it.
:::

### Match the value, never the presence

On release Gina writes the string `"false"` rather than removing the attribute.
A presence selector therefore also matches a control that has already finished,
and pins the busy style on permanently:

```css
/* correct */
[data-gina-loading="true"] { /* ... */ }

/* wrong — also matches a released control, which still carries "false" */
[data-gina-loading] { /* ... */ }
```

Read it the same way in JavaScript: compare against `"true"` rather than testing
whether the attribute is there.

### When it is released

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Loading: click, or a programmatic call
    Loading --> Idle: settled (any status)
    Loading --> Idle: network failure
    Loading --> Idle: superseded or aborted
    Loading --> Idle: a staged upload it waited for failed
    Loading --> Idle: validation refused the submit
    Loading --> Idle: refused by the send rate limit
```

The last two are the reason this exists. A submit refused by validation, or by
the send rate limit, never reaches the network at all — so nothing in the
request lifecycle can release it, and only the framework knows the submit was
refused. That is the case that used to leave a project's own loading state stuck
on indefinitely. A submit
[waiting for a staged upload](/guides/file-uploads#submitting-while-an-upload-is-in-flight)
that then fails is released the same way: it never sends (*since 0.7.2*).

:::warning Without a time limit, a hanging link request never releases
A link request has no time limit unless you set one (see below), so a request
that never ends keeps its anchor in the loading state. Every other outcome —
success, error, abort, network failure — releases it.
:::

### A link request that never answers

*Added in 0.7.17.* Give the links of a handler a time limit, in milliseconds, and
one link a limit of its own:

```js
new LinkHandler({ timeout: 15000 }).on('ready', function () {});
```

```html
<a data-gina-link href="/reports/42">Open</a>                                   <!-- 15 seconds -->
<a data-gina-link href="/exports/all.zip" data-gina-link-timeout="120000">Export</a>  <!-- 2 minutes -->
<a data-gina-link href="/exports/live" data-gina-link-timeout="0">Live</a>      <!-- no limit -->
```

A request still running at its limit is stopped and reported like any other failure:
`error` fires with `{ status: 408, error: 'Request Timeout' }`, the function named in
`data-gina-link-event-on-error` receives the same object, and the link is released.

- The limit covers the **whole request, the download included**. Give a link to a large
  file a limit of its own, long enough for a slow connection.
- A link's own value wins over the handler's. `0` means no limit.
- A value that is not a number of milliseconds (`"15s"`) is ignored, with a console
  warning in dev mode.

There is no limit unless you set one. The link plugin is part of the browser bundle, so
a bundle picks this up when it is rebuilt.

### The default look, and how to replace it

Gina ships a deliberately minimal default: a `progress` cursor plus a gentle
opacity pulse, with the pulse gated on `prefers-reduced-motion: no-preference`
and a static dim for anyone who has asked for reduced motion.

Every default look — this one and the
[submit-gated look](#the-submit-control) — ships inside a CSS cascade layer
named `gina`, and that is the override contract: **any rule of your own that is
not itself in a layer beats Gina's, regardless of selector specificity or of
which stylesheet loads first.** Framework defaults sit below your CSS the same
way user-agent defaults sit below author CSS. You do not need to know Gina's
selectors, out-specificity them, or control the `<link>` order:

```css
/* any of these wins over the default, as-is */
button { cursor: wait; }

.btn[data-gina-loading="true"] {
    animation: none;   /* drop just the motion */
    opacity: 1;
}
```

If your project organises its own CSS in cascade layers, order yourself against
Gina explicitly — declare `@layer gina, app;` early in your first stylesheet so
your layer outranks Gina's. In a browser without cascade-layer support the
default look simply drops out: the attributes are still written, and your own
CSS keyed on them still applies.

Two things it deliberately does not do. It injects no spinner pseudo-element —
that would stack with a spinner you already ship, and would force
`position: relative` onto a control Gina does not own. And it does not set
`pointer-events: none`, because a link accepts a second click while a request is
in flight and supersedes the first; blocking clicks would change that behaviour.

### Already using `data-loading`?

Rename the attribute instead of migrating your CSS:

```js
gina.setOptions({ loadingAttribute: 'data-loading' });
```

Gina then writes `data-loading`. There is no auto-detection — the attribute only
exists while something is running, so there is nothing to sniff at rest — and
renaming also opts you out of the default stylesheet above, which is keyed on
the default name.

---

## Submission is always AJAX

For a validator-bound form, Gina **always cancels the native submit** and sends
the request over `XMLHttpRequest` instead — the browser never navigates away.
On submit it re-collects the fields, validates them once more, and:

- **if valid**, sends the data to the form's `action` (merging in any
  [inherited data](#inheriting-data-into-the-payload) first);
- **if invalid**, moves focus to the first invalid field and shows the errors.

### What goes on the wire

The payload is **JSON**, not URL-encoded — this catches people out, because
URL-encoded is the native HTML default:

| Form contains | Body | `Content-Type` |
| --- | --- | --- |
| no file input with a selected file | `JSON.stringify` of the field map | `application/json; charset=UTF-8` |
| a selected `File` | `multipart/form-data` body Gina assembles itself | `multipart/form-data; boundary=…` |

Two consequences worth knowing:

- **Do not set `enctype` on a validator-bound form.** An explicit `enctype`
  attribute overrides the header *while the body is still JSON*, so the server
  URL-decodes a JSON string and corrupts values — an email `+alias` becomes a
  space. Leave the attribute off and let Gina choose.
- **Set `method`.** Without a `method` attribute the submit goes out as `GET`,
  which also means no CSRF header (see below).

Your action reads the result exactly as it would any JSON body: `req.post` for a
`POST`, parsed verbatim, with no URL-decoding or type coercion.

### CSRF

On mutating methods (`POST` / `PUT` / `PATCH` / `DELETE`), Gina automatically
attaches an `X-Gina-CSRF-Token` request header, read from the `gina-csrf-token`
cookie. This is the header the [CSRF plugin](/guides/csrf) verifies — register
`gina.plugins.Csrf` and the token round-trips with no extra work. If the cookie
is absent (the CSRF plugin is not active), the header is simply omitted.

### Inheriting data into the payload

`data-gina-form-inherits-data` holds URL-encoded JSON that Gina merges into the
payload just before sending — useful for carrying context that is not a visible
field:

```html
<form id="signup" data-gina-form-rule="signup"
      data-gina-form-inherits-data="%7B%22source%22%3A%22landing%22%7D">
```

:::caution Treat inherited data as untrusted
Because it lives in the DOM, the client can read **and edit** this attribute, and
the merged values reach the server indistinguishable from regular form fields.
Validate and authorize them exactly as you would any other submitted input — never
put secrets or authorization scope here, and never trust a value because Gina
merged it in.
:::

---

## Reacting to the result

### Declarative callbacks

The simplest way to react to a submission is to name a callback on `window`:

```html
<form id="signup" data-gina-form-rule="signup"
      data-gina-form-event-on-submit-success="onSignupSuccess"
      data-gina-form-event-on-submit-error="onSignupError">
```

```js
// Registered on window — bare identifier, not a call expression.
window.onSignupSuccess = function (event, data) {
  // the XHR succeeded
};

window.onSignupError = function (event, data) {
  // the submit did not succeed — see the payload shape below
};
```

`data` carries the outcome. Two shapes reach the error callback:

| Failure | `data.status` | `data.transportError` | `data.contentType` |
|---|---|---|---|
| The server answered with an error status | that status (`500`, `422`, …) | `false` | the answer's `Content-Type` |
| The request ended without an answer — network down, connection refused, DNS failure, server restarting, a proxy refusing the body while it is still being sent, a navigation away from the page | `408` | `true` | — |

The second row is why matching on `status >= 400` alone is enough for the common
case: a transport failure is reported as `408` so existing range checks keep
working. Branch on `transportError` when you need to tell "the server rejected
this" apart from "no answer came back" — for example to offer a retry rather than
surfacing a validation message.

*Since 0.7.2* such a failure also carries `data.reason`: `'unload'` when the page
was being navigated away from — the browser aborts its requests, and the server may
well have completed this one — `'transport'` otherwise. Its `data.error` text,
*"Transport failure: the request did not complete"*, can be translated through
[`gina.config.a11y.transportError`](#translating-the-status-announcements). (It used
to say the request "did not reach the server", which is false for a proxy refusal
and for a navigation abort.)

```js
window.onSignupError = function (event, data) {
  if (data && data.transportError) {
    if (data.reason === 'unload') return; // the page is going away
    showRetryBanner('The request did not complete. Check your connection and try again.');
    return;
  }
  showServerErrors(data);
};
```

:::note A genuine request timeout is also `408`
`transportError` is what separates the two: a timeout reports `408` without it.
:::

*Since 0.7.9* the first shape always carries those two keys: `transportError: false`, and
`contentType`, the answer's `Content-Type` as the browser reads it (`null` when there is
none; a JSON error body that carries its own `contentType` keeps it, except in an answer
sent as an attachment). Before, the key was
missing, so a check `data.transportError === false` never matched. An answer that is not
JSON, such as a reverse proxy's `502` page or a plain-text body, arrives whole in
`data.message`, as does one sent as an attachment: look at `data.contentType` before you
show it. A `2xx` answer that cannot be handled, such as a JSON body that does not parse,
is reported the same way, as a `422` with an `error` text.

```js
window.onSignupError = function (event, data) {
  if (data && data.transportError) {
    showRetryBanner('The request did not complete. Check your connection and try again.');
    return;
  }
  if (data && !/json/.test(data.contentType || '')) {
    // a gateway's or a proxy's page, not a message your application wrote
    showGenericError(data.status);
    return;
  }
  showServerErrors(data);
};
```

:::warning Use a bare identifier
The attribute value must be the **name** of a `window` function
(`"onSignupSuccess"`), not a call expression (`"onSignupSuccess()"`). The
call-expression form is rejected with a console warning and the handler is
not registered.
:::

### An answer sent as a file

An answer sent with `Content-Disposition: attachment` (bare or with parameters,
in any letter case) is saved as a file whatever its type: the browser saves it
under the header's `filename*` or `filename` (it derives a name when there is
none), and the success callback receives the file's summary, never its body:

| Key | Value |
|---|---|
| `status`, `statusText` | the answer's |
| `type` | the file's `Content-Type` (`application/octet-stream` when there is none); `responseType` holds the same value |
| `size` | the file's length in bytes |

A link's answer (`data-gina-link`) is saved the same way. An answer that is not
an attachment is read as before: a JSON answer is parsed, and an HTML answer is
handled as described below.

*Fixed in 0.7.15:* a bare `attachment` (or `attachment ;`, or another letter
case) was read as the page's answer, and an attachment typed JSON or HTML was
saved and then reported to the error callback as a `422`.

### HTML answers and popins

A `text/html` answer reaches the success callback as `{ contentType, content, status }`
— the raw markup, inserted nowhere: what to do with it is yours. Two cases are handled
for you. The first is a form rendered **inside a popin** whose action answers with
`renderWithoutLayout()`: that popin's content is replaced by the answer, and its callback
receives the **parsed xhr-data** (the object the action rendered) instead of the raw
markup. The second is a form that declares where its answer goes — see
[Swapping the answer into the page](#swapping-the-answer-into-the-page) below, which
takes precedence over the popin.

Which popin, if any, is decided by **containment**: the popin the submitting form is
inside, captured at submit and honoured only while that popin is still open and still
contains the form. A form that is not inside a popin keeps its answer, whatever popins
are open at the time — in dev mode the console says so when an older rule would have
routed it elsewhere. A JSON answer is never routed to a popin.

The popin writes the answer only when it comes from the page's site, read on the URL
it came from after any redirect (the rule of
[Popins → Links inside popins](/guides/popin#links-inside-popins)). An answer from
another site is not written and swaps nothing out of band: `error` fires on the form
with status `0`, and in dev mode a console warning names the popin and the URL.
*Changed in 0.7.15:* such an answer was written into the popin, where it ran in the
page.

:::note The parsed xhr-data is a dev-mode convenience
The two hidden inputs the popin branch reads are spliced into a layoutless render
**only in development**. On any other boot they are absent and the callback receives
`{ status }` instead — the popin still loads. Production data belongs in a JSON answer
(`renderJSON()`) or in the markup itself.
:::

### Swapping the answer into the page

A form can put its own `text/html` answer into any element of the page — no callback,
no `innerHTML` by hand. Three attributes on the `<form>`, resolved **at submit, from the
form**:

```html
<form id="add-row" data-gina-form-rule="add-row"
      data-gina-form-target="#rows"
      data-gina-form-swap="beforeend">
```

| Attribute | Value | Default |
|---|---|---|
| `data-gina-form-target` | `this` (the form) · `closest <selector>` (nearest ancestor **or the form itself**) · `find <selector>` (first descendant) · any CSS selector (first match in the document) | absent — no swap: the raw answer goes to the callback, or into the containing popin |
| `data-gina-form-swap` | `innerHTML` · `outerHTML` · `textContent` · `beforebegin` · `afterbegin` · `beforeend` · `afterend` · `delete` · `none` | `innerHTML` |
| `data-gina-form-select` | a CSS selector applied to the parsed answer; **every** match is swapped, in document order | absent — the whole answer |

`next` and `previous` are **reserved** and refused today, so adding them later cannot
change the meaning of markup that works now.

A declared target **wins over the popin** the form sits in: a form inside a popin that
declares a target swaps into that target — inside the popin or outside it — and the
popin's own content is left alone.

#### A target that cannot be honoured refuses the submit

If the target matches nothing, the selector is invalid, or the swap strategy is unknown,
**nothing is sent**. The error callback runs instead, the submit control is released, and
the form is submittable again:

```js
{ status: 422, reason: 'targetError', transportError: false,
  attribute: 'data-gina-form-target', value: '#nowhere',
  error: 'data-gina-form-target: no element matches `#nowhere`' }
```

This is deliberately the opposite of the popin's
[`data-gina-dialog-target`](/guides/popin#partial-swaps), which falls back to a full
replace silently. A form submit has side effects on the server; failing loudly **before**
the request is the safer default.

#### What the callback receives

On a swap the success payload keeps its existing keys and adds five:

| Key | Value |
|---|---|
| `contentType`, `content`, `status` | unchanged — the raw answer and its status |
| `target` | the element that was swapped |
| `swap` | the strategy applied |
| `swapped` | `true` when the DOM was written; `false` when it was not — `swap="none"`, a `select` that matched nothing, or a target that left the document while the request was in flight |
| `data`, `view` | the action's data when the answer carries the dev-mode hidden inputs, `null` otherwise (see the note above) |

A `swapped: false` is never an error: the request succeeded, and the callback still runs.

#### Two events

| Event | When | Detail |
|---|---|---|
| `beforeswap` | before the DOM is written | `{ target, content, strategy, select }` — **cancelable**: `preventDefault()` skips the swap (`swapped: false`), and rewriting `detail.content` changes what lands |
| `afterswap` | after the region is bound | `{ target, strategy, swapped }` |

```js
gina.validator.$forms['add-row'].on('beforeswap', function (event) {
  event.detail.content = decorate(event.detail.content);
});
```

`afterswap` also has a declarative form, like the submit callbacks:

```html
<form … data-gina-form-event-on-swap="onRowsSwapped">
```

#### The swapped region is live

Swapped content goes through the same region policy as
[fragment navigation](/guides/client-navigation#after-a-swap): `src`-bearing scripts the
document does not already have are re-created once, forms that **opt in** are bound, and
`data-gina-link` anchors are registered. Inline scripts never execute — the `innerHTML`
contract.

*Fixed in 0.7.15:* on a page with a link handler, the region's `data-gina-link` anchors
were not registered and the first one did nothing when clicked: the region binding
called `gina.link.bindLinks(root)` with one argument, which threw. With one argument
`bindLinks(root)` now uses the link instance's own options.

:::note A swap that replaces the submitting form
With `outerHTML` or `delete` on a target containing the form itself, the form's own
listeners are kept until its `success` callback has run; the replacement is bound
immediately afterwards. A same-id replacement therefore works on the next submit.
:::

#### Out-of-band swaps

An answer can also update elements **anywhere else in the page**, independently of
where the answer itself goes. Any element of the answer carrying
`data-gina-swap-oob` is swapped into the page element with the same `id`:

```html
<!-- the answer to "add a row" -->
<tr id="row-42"><td>Ada</td><td>42</td></tr>
<span id="rows-total" data-gina-swap-oob="true">18 rows</span>
```

The `<tr>` goes where `data-gina-form-target` says; the `<span>` replaces
`#rows-total` on its own. This is htmx's `hx-swap-oob`, with the same meaning.

| Value | What happens to the page element with that `id` |
|---|---|
| `true`, or empty | it is **replaced** by the out-of-band element (`outerHTML`); the attribute is stripped on landing |
| a strategy name — `innerHTML` · `textContent` · `beforebegin` · `afterbegin` · `beforeend` · `afterend` · `delete` · `none` | applied with the out-of-band element's **content**; the wrapper is dropped, so `innerHTML` cannot nest a duplicate `id` |
| `<strategy>:<selector>` | **reserved** — refused today, so adding it later cannot change the meaning of markup that works now |

Rules worth knowing:

- **They never stay in the answer.** Every out-of-band element is removed whether
  or not it swapped, so it can never land a second time through the main swap.
- **They run before `data-gina-form-select`**, so an element outside the selection
  still lands. Where both address the same element, the main swap wins.
- **They work on all three answer paths** — a declared target, a form inside a
  popin, and a form with neither. An answer carrying *nothing but* out-of-band
  elements still updates the page.
- **A refusal is never an error.** A missing `id`, no matching element, a reserved
  or unknown value: the element is dropped, reported, and named in a dev-mode
  console notice. The submit still succeeds.
- **A `<template>` wrapper is honoured**, and one emptied of its out-of-band
  elements is dropped with them.

The success payload gains two keys, both **absent** when the answer carried no
out-of-band element:

| Key | Value |
|---|---|
| `oob` | one entry per element — `{ id, strategy, swapped }`, plus `reason` when it did not swap (`noId`, `noTarget`, `reserved`, `unknownStrategy`, `cancelled`) |
| `remainder` | the answer **without** the out-of-band elements — what to insert yourself, since `content` stays the raw answer and would land them twice |

And two events, fired **per element**, mirroring the main pair:

| Event | When | Detail |
|---|---|---|
| `oobbeforeswap` | before that element is written | `{ target, content, strategy, oob: true, oobId }` — **cancelable**, and `detail.content` may be rewritten |
| `oobafterswap` | after its region is bound | `{ target, strategy, swapped, oob: true, oobId }` |

:::note A form inside a popin
A contained form updates the page **behind** the dialog this way. When the answer
addressed nothing but out-of-band elements, the dialog keeps its own content
rather than being blanked — the dialog analogue of htmx's `hx-swap="none"`.
:::

#### Server-driven overrides

The server can have the last word on where a `text/html` answer goes and how, with
three response headers — htmx's `HX-Retarget`, `HX-Reswap` and `HX-Reselect`:

| Header | Value | Effect |
|---|---|---|
| `X-Gina-Retarget` | the `data-gina-form-target` grammar — `this`, `closest <selector>`, `find <selector>`, a CSS selector | becomes the target, whether or not the form declared one; a form inside a popin is retargeted onto the page and the popin is left alone |
| `X-Gina-Reswap` | one of the nine strategies | replaces the declared strategy |
| `X-Gina-Reselect` | a CSS selector | replaces `data-gina-form-select` |

They are read once the answer is known to be HTML — a JSON answer is never swapped —
and **before** `beforeswap`, whose listener sees the final `target` and `strategy` and
keeps the last word. From an action, set them on the response object:

```js
self.getResponseObject().setHeader('X-Gina-Retarget', '#totals');
self.renderWithoutLayout(data);
```

The invalid-value rule is deliberately asymmetric:

- A `Retarget` that matches nothing (or names a reserved keyword) means **no swap at
  all** — not into the declared target, not into the popin. The server plainly meant
  somewhere else, and writing the answer into the wrong place is worse than writing it
  nowhere. The success callback still runs, with `swapped: false` and
  `reason: 'retargetError'`; there is no error callback, because the request succeeded.
- A `Reswap` or `Reselect` that fails validation is **ignored** and the declared value
  kept: it is a modifier on a known target, and the declared value is a safe default.
  Either one without any target — declared or retargeted — is ignored the same way.

Every refused or ignored value is named in a dev-mode console notice, and the success
payload carries an `overrides` key, present only when the answer carried at least one
of the headers: one entry per header, `{ value, applied }`, plus `reason` when it was
not applied (`noTarget`, an unknown strategy, an invalid selector, or why the target did
not resolve). `beforeswap`'s detail carries the same `overrides` object. A form inside a
popin whose answer stays in the popin receives its parsed data verbatim, as before, so an
ignored override there is reported in the console only.

:::note Same origin only
The three headers are honoured only from a response whose origin is the page's own — the
transport's `responseURL` (the URL after redirects) against `location.origin`. A responder
elsewhere may neither choose the element its answer lands in nor reshape or trim the swap
the form declared: a cross-origin `Retarget` is refused exactly like an unresolvable one (no
swap, `reason: 'crossOrigin'`), a cross-origin `Reswap` or `Reselect` is ignored and the
declared value kept, and a transport that cannot say where the answer came from reads as
not-same-origin. Exposing the headers through `Access-Control-Expose-Headers` therefore
changes nothing for these three. htmx has no such read because `selfRequestsOnly` refuses
the cross-origin request itself; a Gina form posts to its raw `action`, so the gate lives
where the headers are read.
:::

#### When two submits race for one region

Two forms whose answers land in the same region will race: whichever reply arrives last
wins, and that is not necessarily the one submitted last.

**Gina settles that on its own, with nothing to declare.** A form already says, at submit
time, where its answer goes and what it does when it gets there — and that is the whole
of what the decision needs:

| What `data-gina-form-swap` does to the region | What a second submit into the same target does |
|---|---|
| **replaces** it — `innerHTML` (the default), `outerHTML`, `textContent`, `delete` | the request still in flight is **superseded**. Its answer was about to be overwritten, so it is moot, and the region ends up showing the server's latest render |
| **adds** to it — `beforebegin`, `afterbegin`, `beforeend`, `afterend` — or writes nothing (`none`) | **both land.** Every row the server wrote appears, and their order is the server's to decide |

A form that declares no `data-gina-form-target` has no region to conflict over, and keeps
the module-wide one-request-at-a-time rule it has always had.

This is the decision neither htmx nor Turbo is in a position to make for you. htmx knows
nothing about the answer until it arrives, so it asks you to declare the coordination on
each element; Turbo treats every submit as a navigation, so the newest one always wins —
including over an unrelated form elsewhere on the page.

##### Saying it yourself

`data-gina-form-sync` on the `<form>` takes that decision over, on the same key:

| Value | What a submit does while the region is already owned |
|---|---|
| `replace` | the running request is aborted and this one takes its place — the derived default, written out |
| `drop` | nothing is sent |
| `queue` | the submit waits, and is re-sent once the running request settles. One waits per region: a later submit replaces the one already waiting |

```html
<form id="add-row" data-gina-form-rule="add-row"
      data-gina-form-target="#rows"
      data-gina-form-swap="beforeend"
      data-gina-form-sync="queue">
```

That one is an override with real work to do: an insertion coordinates on nothing by
default, and `queue` makes these appends arrive in the order they were submitted.

Three htmx spellings are **refused**, each with a message naming what to write instead —
the same fail-loud treatment a target that cannot be honoured gets:

| Refused | Why |
|---|---|
| `abort` | in htmx it means *anything that comes next may cancel me* — the idiom for a disposable GET, like a live search on an input. A Gina submit is a validated POST with side effects; `replace` and `drop` cover both halves of the intent |
| `queue first` · `queue last` · `queue all` | htmx has the modifiers because its trigger spec has `queue:` modifiers too. Gina has no trigger spec, and one submit waiting per region is the only thing that region can act on |
| `<selector>:<strategy>` | it names the element to coordinate on. Gina already knows it — the resolved swap target |

:::note It replaces the global one-at-a-time rule, for that form
Without the attribute, a form is limited to one request at a time by the module-wide
`withRateLimit` option (set through `gina.setOptions()`). That option is global — there is
no per-form version of it — so `replace` and `queue` would be unreachable underneath it:
when `data-gina-form-sync` is declared it owns that form's decision and the global rule
yields. The derived default sits *after* the global rule, so a form that declares nothing
keeps it for its own re-submits and gains coordination only against **other** forms.
:::

##### Writing the value from a route parameter

The attribute is read off the markup at submit time, so a template can decide it — but
it has to write the attribute **or nothing at all**, never an empty one:

```html
<form id="add-row" data-gina-form-rule="add-row"
      data-gina-form-target="#rows"
      data-gina-form-swap="beforeend"
      {% if page.view.params and page.view.params.sync %} data-gina-form-sync="{{ page.view.params.sync }}"{% endif %}>
```

Both halves of that guard earn their place:

- **An empty attribute is refused, not ignored.** The gate that hands a form its own
  overlap decision tests whether the attribute is *absent*, and `""` is not absent — so
  `data-gina-form-sync=""` reaches the parser, is rejected as an empty value, and
  **refuses the submit before anything is sent**, exactly like any other value Gina will
  not honour. Writing the whole attribute conditionally is what keeps a parameterless
  request on the derived default.
- **`page.view.params` does not exist on a bare route.** It is set only when the route
  resolved at least one parameter, so testing `page.view.params.sync` on its own fails on
  any request that arrives without parameters. Test the object first, as above.

##### A superseded request is not an error

When a submit takes the region over — derived or declared — the request it replaced
releases everything it held (its submit control, its loading state, its accessibility
state) and then stops. It fires an `abort` event on the form and goes no further:

```js
gina.validator.$forms['add-row'].on('abort', function (e, detail) {
  // { status: 0, reason: 'superseded', sync: 'replace', derived: true }
});
```

`derived` says where the rule came from: `true` when it was read from the swap strategy,
`false` when the form declared `data-gina-form-sync`. It is there because the default
needs no attribute — so a page seeing this event may find nothing in its own markup that
asked for it.

It deliberately never reaches the `error` channel, and `data-gina-form-event-on-submit-error`
never sees it: an aborted transport settles the same way a connection failure does, and
reporting a deliberate supersede as a failed submit would be a lie. There is no declarative
hook for `abort` for the same reason — nothing went wrong. `drop` and `queue` decisions are
reported in a dev-mode console notice only — as is a supersede the default decided on its
own, which names the swap strategy it read.

:::caution A superseded request may already have been saved
Superseding cancels the **client's wait**, not the **server's work**. The request was already
in flight, so it may have reached the server — and if it did, its side effects stand. Never
read `abort` / `superseded` as *"it was not saved"* and resubmit: on a feature whose premise
is that a submit is a POST with side effects, that is a duplicate write. A page that must know
the outcome of a submit it may supersede has to ask the server for it, not infer it from the
event.
:::

The [loading state](#loading-state) follows the same logic. A submit **turned away** by
`drop` releases the `data-gina-loading` its own click armed, because it will never reach a
request whose settle could release it. A **queued** submit keeps it: it is pending, not
abandoned, and the state carries through to the settle of the request it eventually becomes.

#### Disabling controls while a request runs

`data-gina-form-disabled-elt` holds elements disabled for the life of a request, so a user
cannot act on what the answer is about to change. It takes a comma-separated list, each part
in the [`data-gina-form-target` grammar](#swapping-the-answer-into-the-page):

```html
<form … data-gina-form-disabled-elt="closest fieldset, #delete-all">
```

The elements are disabled before the request is opened and released at the single settle that
covers **success, server error, abort and timeout** alike. Each is refcounted, so two
overlapping requests naming the same element release it once, and each carries
`data-gina-disabled-by="<form id>"` while held. An element the page had *already* disabled is
left alone and never cleared — only what Gina set is ever removed.

`this` resolves to the form, which is inert: a `<form>` is not a disableable element in HTML.
Use `closest fieldset` or `find …` to reach the controls.

:::note A part that resolves to nothing refuses the submit
Unlike htmx, which skips an unmatched `hx-disabled-elt` silently, an unresolvable part —
and a `data-gina-form-sync` value Gina will not honour — refuses the submit before anything is sent,
through the same pre-send refusal a bad `data-gina-form-target` gets: the error callback runs
with `{ status: 422, reason: 'targetError' }` and an `attribute` key naming which attribute
was at fault. The attribute exists so a user cannot act twice; a typo that quietly disables
nothing is the failure it was added to prevent.
:::

### Programmatic API and events

For finer control, the live instance is published as `window.gina.validator`
once a form is ready. Each form has a handle at `gina.validator.$forms[formId]`
exposing:

| Method | Effect |
|---|---|
| `.submit()` | trigger validation + submit programmatically |
| `.send(data)` | send a payload over AJAX (skips re-validation); with no `data`, the request has an empty body |
| `.reBind()` | re-scan the form after you have changed its DOM: what the previous bind attached is detached, then attached again — your `.on()` handlers and the declarative `data-gina-form-event-on-*` callbacks stay |
| `.destroy()` | unbind the form, remove its listeners — your `.on()` handlers included — and forget its handle; a live check still on its way stops with it (since 0.7.9) |
| `.resetFields()` | restore fields to their initial values, clear the error display and re-read the submit control; nothing is painted or announced (since 0.7.8); a form-associated custom element runs its `formResetCallback`, and a submit waiting for a staged upload is cancelled (since 0.7.9) |
| `.resetErrorsDisplay()` | clear rendered error/warning state |

Events are attached with `.on(eventName, handler)`:

```js
// gina is the global; the form id here is "signup".
gina.validator.$forms['signup'].on('submit', function (event, result) {
  // Runs after the validation, in place of Gina's own AJAX send. A click on a
  // <button type="submit"> does NOT come here: see the end of this section.
  if (result.isValid()) {
    gina.validator.$forms['signup'].send(result.data);
  }
});
```

A `ready.<formId>` event fires once a form is wired, in case you need to run
setup after binding. Binding `submit` replaces Gina's own send for some submits
only: see [Which submits call your handler](#which-submits-call-your-handler).

*Changed in 0.7.4:* `.reBind()` detaches exactly what the previous bind attached
before binding the form again, so calling it repeatedly no longer stacks
listeners (on Safari, a re-bound `autocomplete="off"` field used to insert one
character per re-bind on each keystroke), and the handlers you registered with
`.on()` — the declarative `data-gina-form-event-on-*` callbacks included —
survive it: a `submit` handler is still consulted after a re-bind, and
registering the same event again is ignored rather than added twice.
`.destroy()` removes those handlers too, so a form you destroy and bind again
(`gina.validator.validateFormById(id)`) starts clean and its submit button
works; a form destroyed after it left the document — a popin replacing its
content — keeps them until the element is gone, so an answer still on its way
reaches your callback. Code that restored the form's `gina.events` keys around
`.reBind()` to work around the stacking is no longer needed.

*Fixed in 0.7.5:* a form whose `id` names no rule set keeps the rule set it
names with `data-gina-form-rule` across `.reBind()` (and `.bind()`). In 0.7.4
such a form was re-bound with no rules, so its submit control stayed gated while
the user typed and the first click on a valid form was refused.

*Fixed in 0.7.5:* `.reBind(formId, rules)` binds the form with the `rules` you
pass, a rule-set name such as `'account/signin'` or a rule object, every time.
Called on a handle it ignores `formId`, so `.reBind(null, rules)` is enough.
Before 0.7.5 the `rules` argument was used only after a validation on the page
had found an error, and ignored until then: the check read a global `rule`
variable that the validator leaked, and the first validation that found an
error set `window.rule`, overwriting any page variable of that name. The
validator no longer writes to `window.rule`.

:::note You don't construct the validator to make it run
The validator **boots itself at page load**, so a rule-bound form
(`data-gina-form-rule` + a rule set) validates with no bundle code at all — the
`window.gina.validator` instance shown above is constructed and published for
you. Bundle code constructs it explicitly —
`new (require('gina/validator'))(gina.forms.rules).on('ready', fn)` — only to
attach a lifecycle handler (`ready` / `submit`) as forms are wired, or to hand
the instance to another plugin. That explicit construction is **idempotent**
with the auto-boot: its `ready` handler still fires and forms already bound at
page load are not re-scanned — so a bundle that constructed the validator before
auto-boot keeps working unchanged.
:::

#### Which submits call your handler

Your `submit` handler replaces Gina's own send, but only for a submit that
reaches the form as a `submit` event. Gina answers a click on the submit control
itself: it validates, then sends, and does not call your handler.

| How the form is submitted | Your handler |
|---|---|
| A click on a `<button type="submit">` | not called, Gina sends |
| A click on an `<a data-gina-form-submit="true">` | not called, Gina sends |
| Enter in a field, when the form's first submit button is a `<button type="submit">` (the browser clicks it) | not called, Gina sends |
| A click on markup inside that button or link, such as the `<span>` of `<button type="submit"><span>Save</span></button>` | called |
| A click on an `<input type="submit">` | called |
| Enter in a form with no submit button (browsers do this only when the form has a single text field) | called |
| `form.requestSubmit()` | called |
| `gina.validator.$forms[formId].submit()` | called |

While the submit control is [marked as gated](#the-submit-control), Gina refuses
the submit before it calls your handler. Only `$forms[formId].submit()` is not
refused.

To take over every submit, use a `type="button"` in place of the submit button,
and submit the form from its click:

```html
<button type="button" id="signup-save">Create account</button>
```

```js
document.getElementById('signup-save').addEventListener('click', function () {
  gina.validator.$forms['signup'].submit();
});
```

Every click then calls your handler. Three things change:

- **Your handler receives invalid forms too.** `result.isValid()` is then `false`
  and `result.error` holds the errors by field. Gina does not reveal them for you.
- **The button is not a submit control.** Gina does not mark it while the form is
  invalid, and gives it no [loading state](#loading-state).
- **Enter submits nothing** when the form has more than one text field.

`form.requestSubmit()` works in that listener too, but the browser first runs its
own checks (`required`, `type="email"`, …). If one fails, there is no `submit`
event and your handler is not called.

---

## Localizing built-in error labels

Gina's built-in rule error messages (`Cannot be left empty`, `A valid email is
required`, …) default to English. They localize **per culture** from the same
per-bundle catalog as the rest of [i18n](/guides/i18n) — Gina ships no
translations of its own, and both the server engine and the client validator read
that one file.

### Translate them in the catalog

Add a `_validator` block to the bundle's catalog, keyed by rule name:

```json title="locales/fr.json"
{
  "greeting": "Bonjour",
  "_validator": {
    "isRequired": "Ce champ est requis",
    "isEmail": "Une adresse e-mail valide est requise",
    "isStringMinLength": "Doit contenir au moins %s caractères"
  }
}
```

That is the whole setup — no `setErrorLabels()` call and no page bootstrap. Gina
resolves the negotiated culture's `_validator` subset server-side and whispers it
to the browser as `gina.config.validatorLabels`, so the client validator renders
localized labels too.

- **English fills the gaps, per key.** Any built-in rule you do not translate
  keeps its English default, so a partial block is fine.
- **Culture fallback.** Lookup is exact culture (`fr_FR`) → base language (`fr`)
  → English. Ship `fr.json` to cover every French variant, or `fr_FR.json` for a
  region-specific set.
- **Your custom rules are already localized.** A rule's own message (the rule
  set's `error` key, or `setFlash`) always wins over the built-in label.
- **Translate the key you can observe.** *Changed in 0.6.1.* A few rules render
  their message from a more specific label key than the one they report in the
  field's `errors` object — `toFloat` failing on a non-numeric value renders the
  `toFloatNAN` label, and a length bound on `isNumber` / `isInteger` / `isString`
  renders the `…MinLength` / `…MaxLength` variant while reporting the generic
  `…Length` key. From 0.6.1, translating the **observable** key covers those
  variants automatically (a specific key you supply still wins). On earlier
  versions, translate the specific keys directly — `toFloatNAN`,
  `isNumberMinLength`, and so on.
- **`isRequiredAutofill` is a label key, not a rule.** *New in 0.6.27.* When the
  browser autofilled a field but still withholds its value at submit time,
  `isRequired` renders this label instead of its own. Translate it to keep the
  honest wording in your language; until you do, your translated `isRequired` is
  used in its place, so the English default never mixes into a localized page.
- **Numbered `is` aliases share the `is` label.** *Changed in 0.6.1.* A failing
  `is1` / `is2` rule that supplies no text of its own renders the `is` label
  (`Condition not satisfied`) — translate `_validator.is` once to cover every
  alias. Before 0.6.1 such a rule rendered an **empty** message.
- **Custom-validator keys are translatable.** *Changed in 0.6.1.* A
  `_validator.<yourValidatorName>` catalog entry (or a `setErrorLabels()` key)
  now sets the default message for a
  [custom validator](/reference/validation-rules#custom-validators);
  earlier versions overwrote it with the English default at setup.

:::caution Keep the `%` placeholders — and mind a bare `%`
A label may contain `%l` (the field label), `%n` (the field name) and `%s` (the
size — a length bound, or the allowed-values list). Gina substitutes them wherever
they appear, **including in your translations**, so a rule like `isStringMinLength`
must keep its `%s` or the bound vanishes from the message. This matters more than
it looks: length bounds are declared as array arguments (`"isString": [5]`), so
`isStringMinLength` applies to rule sets that never name it.

Those three are the **only** tokens, and the lookup is case-sensitive. Any other
`%` immediately followed by letters is read as a placeholder and renders as the
literal text `undefined` — including an innocent `20%sur le prix`, which matches
`%sur`. Write `20 % sur le prix`, or reword. Gina warns at bundle boot when it
spots one, naming the offending rule and catalog file.
:::

### Overriding a label at runtime

`gina.validator.setErrorLabels(labels[, culture])` overlays the catalog **per key**
— it is not a wholesale replacement:

```js
// Overrides isEmail only; every other label still comes from the catalog.
gina.validator.setErrorLabels({ isEmail: 'Adresse e-mail invalide' }, 'fr');
```

Resolution order, lowest to highest:

```text
English defaults  <  bundle catalog  <  setErrorLabels()  <  per-field message
```

Culture lookup for an override is exact culture (`fr_FR`) → base language (`fr`).
Pass an explicit second argument to target a culture other than the current one:
`setErrorLabels(labels, 'de_DE')`.

Labels are **late-bound**: the validator re-reads them on every validation pass, so
a `setErrorLabels()` call made *after* the validator is constructed — inside a
`ready` handler, say — applies from the next pass onward. It does not retroactively
change a validation already in flight.

### A label must be a string

Every label — in the catalog, in `setErrorLabels()`, as a rule's `errorMessage`
argument, or as a per-field `error` — must be a **string**. Anything else (an
object, a number, an array) is discarded: the validator warns once in the browser
console, naming the rule, and renders that rule's English default instead.

```js
// locales/fr.json  ->  { "_validator": { "isRequired": { "message": "Requis" } } }
//                                                       ^^^^^^^^^^^^^^^^^^^^^^^ object, not a string
//
// console: [FormValidator] error label for rule `isRequired` must be a string —
//          got object. Falling back to `Cannot be left empty`. …
//
// The field still fails validation; only the message falls back.
```

Only the *other* labels degrade — a sibling rule with a valid label keeps it, and a
bad `errorMessage` still renders the rule's translated catalog label if one exists.
The bundle also warns at boot for the catalog case, naming the file:

```text
[i18n] `_validator.isRequired` in …/locales/fr.json must be a string
       — the validator discards it and renders the English default
```

:::caution Before 0.5.14 this was fatal, not cosmetic
A non-string label threw, and nothing on the path caught it. The validation pass
aborted, so no error message appeared, the form never submitted through gina, and —
because the check also runs when forms are first bound — **every form further down
the page was left unbound**, silently reverting to a plain browser submit with no
client-side validation at all. If you are on an older version, treat the boot
warning above as a build-breaking error.
:::

:::note Where the catalog is read from
Catalogs are eager-loaded once at bundle boot from the bundle's `locales/`
directory, which is optional — a bundle without one is skipped silently. Two
consequences worth knowing:

- **Editing a catalog needs a bundle restart.** There is no hot reload.
- **If your build emits a release tree separate from your sources**, make sure
  `locales/` lands where the bundle is actually served from, or the block quietly
  does nothing.

The load-bearing check is the browser: `gina.config.validatorLabels` should hold
your `_validator` keys. If the server resolves the catalog but the browser still
shows English, suspect a stale client bundle rather than the catalog.
:::

:::note Server-side labels
The same catalog localizes the built-in labels in the server engine when the
negotiated `req.culture` reaches the validator. Two things stay English by design:
**route-requirement labels** (`validator::{}` in `routing.json`), because those
validators run while the route is still being matched — before the culture has
been negotiated — and any message you write yourself in a controller check.
:::

---

## Form-associated custom elements

A [custom element](/guides/client-components) can act as a form control. When it
opts into form association — `static formAssociated = true` plus
`this.internals_ = this.attachInternals()` and `internals.setFormValue(value)` on
commit — it appears in the form's `elements` collection like a native `<input>`.
FormValidator picks it up automatically: give it a `name`, reference that name in a
rule set, and the element is collected, validated, serialized into the AJAX
payload, and error-rendered exactly like a native field. Live checking runs on the
element's own **composed, bubbling `change`** event, so dispatch one whenever the
component commits a new value.

```html
<form id="review" data-gina-form-rule="review" method="POST" action="/reviews">
  <x-rating name="score" data-gina-form-field-label="Rating"></x-rating>
  <button type="submit">Submit</button>
</form>
```

```json title="src/myapp/forms/rules/review.json"
{
  "score": {
    "isRequired": true
  }
}
```

To participate, a component must:

- declare `static formAssociated = true`;
- carry a `name` attribute — the key its rule set and the submitted payload use;
- expose a `.value` getter returning the current value (a string, like every other
  field);
- dispatch a **composed, bubbling** `change` event on commit, so the form-level
  listener sees it — Gina proxies `change`, not `input`, so a component that only
  emits `input` is never live-checked;
- reflect validity through `ElementInternals` — `internals.setValidity(...)` and
  `internals.ariaInvalid` — so screen readers get the same feedback native controls
  give (see [Accessibility](#accessibility)).

**Reset** (*since 0.7.9*). Gina handles a form's reset itself (`form.reset()`, a reset
button or `.resetFields()`) and calls the component's `formResetCallback()` once every
other control is restored, as a native reset does: restore the component's default value
there; a callback that reads another field of the form sees its restored value. A
component without that callback keeps its value, as it would under a native reset. A
callback that throws is reported as an uncaught error, and the rest of the form is still
reset, the other components' callbacks included. Gina resets the components it found
when it bound the form: one added to the form, or defined, after that is reset only once
the handle's `.reBind()` has re-scanned the form, and one moved into another form since
then is left to that form. Before 0.7.9 the callback never ran under Gina, so the
component kept its last value.

:::caution A named element rides the payload — validate it server-side
A form-associated element with a `name` is serialized into the submission **even
without a rule**, exactly like [inherited data](#inheriting-data-into-the-payload):
its value lives in the DOM, so the client can read and edit it, and it reaches the
server indistinguishable from a regular field. A client-side rule is UX, not a trust
boundary. Validate and authorize every named element on the server — with or without
a rule — just as you would any other submitted input.
:::

---

## Server-side validation

**Client-side validation is for user experience, not trust.** Anyone can bypass
the browser and post directly to your endpoint, so the server must validate
independently. Gina gives you two automatic server-side layers, the route's
`requirements` and a DTO, and leaves the rest to your controller.

### Route requirements (automatic)

A route's `requirements` validate incoming values **before the route is
considered a match**, using the same `is*` rule grammar. A route whose
requirements fail is skipped — the router moves on as if it did not exist.

```json title="config/routing.json"
"account-email-update": {
  "url": "/account/email",
  "method": "PUT",
  "requirements": {
    "email": "validator::{ isRequired: true, isEmail: true }"
  },
  "param": { "control": "emailUpdate" }
}
```

Requirements see both **URL parameters** and the **merged request body**, so on
a `POST`/`PUT` route a requirement keyed on a posted field name is checked too.

```mermaid
flowchart LR
    A["Request"] --> B["Router tries each route"]
    B --> C{"URL + method match?"}
    C -->|no| B
    C -->|yes| D["Check validator:: requirements<br/>(URL params + merged body)"]
    D --> E{"All requirements pass?"}
    E -->|yes| F["Route matches →<br/>controller action runs"]
    E -->|no| G["Route skipped →<br/>try next route"]
    G --> B
    B -.->|no route left| H["404 / 405"]
```

:::warning Requirements gate routing, not form errors
A failed requirement makes the route **not match** — the eventual response is a
`404`/`405` if no other route matches, not a per-field validation message. Use
requirements to keep malformed requests out (the trust gate), not to produce a
friendly "this field is wrong" response. See
[Routing → Validator requirements](/guides/routing#validator-requirements) for
the full requirements syntax.
:::

### A DTO for the request body (automatic)

A route that declares a DTO has its body checked **before the action runs**, by
the same rule engine:

```json title="config/routing.json"
"user-create": {
  "url": "/users",
  "method": "POST",
  "param": { "control": "createUser", "dto": "CreateUser" }
}
```

A body that does not match is answered `422` with the errors per field, and the
action does not run; a required field that the client left out fails too. The
rules are the ones of `dtos/CreateUser.js`, not those of the form's
`forms/rules/` file. See [DTOs](/guides/dtos).

### Validating a submitted body in the controller

Use a DTO first. This section is for a check that a DTO cannot express, or for
an error answer of your own shape.

There is **no built-in controller method that re-runs the rule engine against a
submitted body and hands you field-level errors.** When you need to re-validate
a posted body for trust and respond with your own error shape, do it explicitly
in the action by reading the parsed body and checking the values you care about:

```js
this.emailUpdate = function(req, res, next) {
  var email = req.put.email;

  if (!email || !/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(email)) {
    return self.throwError(res, 422, 'A valid email is required');
  }

  // ... trusted from here
};
```

This keeps the trust decision in your hands. The client-side rules already gave
the user fast feedback; the route `requirements` already rejected the most
malformed requests; the controller check is the final, explicit gate for
anything that must be true before you act on the data.

---

## Attribute reference

### Form-level

| Attribute | Effect |
|---|---|
| `data-gina-form-rule` | Name of the rule set (a `/`- or `.`-path under `forms/rules/`). |
| `data-gina-form-live-check-enabled` | Toggle live checking. **On by default** for a rule-bound form; set `"false"` to disable. |
| `data-gina-form-inherits-data` | URL-encoded JSON merged into the payload before sending. |
| `data-gina-form-event-on-submit-success` | Bare name of a `window` callback run when the AJAX submit succeeds. |
| `data-gina-form-event-on-submit-error` | Bare name of a `window` callback run when the submit does not succeed — both a server error status and a transport failure that never reached the server. See [Reacting to the result](#declarative-callbacks) for the payload shape. |
| `data-gina-form-target` | Where the `text/html` answer is swapped: `this`, `closest <selector>`, `find <selector>`, or a CSS selector. A target that cannot be resolved refuses the submit. See [Swapping the answer into the page](#swapping-the-answer-into-the-page). |
| `data-gina-form-swap` | How the answer is written into the target — `innerHTML` (default), `outerHTML`, `textContent`, `beforebegin`, `afterbegin`, `beforeend`, `afterend`, `delete`, `none`. |
| `data-gina-form-select` | CSS selector picking the part of the answer to swap; every match is used, in document order. Defaults to the whole answer. |
| `data-gina-form-event-on-swap` | Bare name of a `window` callback run after a swap, once the swapped region is bound. |
| `data-gina-form-sync` | Overrides what a submit does when another request already owns the region its answer is bound for: `replace`, `drop`, `queue`. Rarely needed — the default is derived from `data-gina-form-swap`. See [When two submits race for one region](#when-two-submits-race-for-one-region). |
| `data-gina-form-disabled-elt` | Comma-separated list of elements — in the `data-gina-form-target` grammar — held disabled for the life of the request. A part that resolves to nothing refuses the submit. See [Disabling controls while a request runs](#disabling-controls-while-a-request-runs). |
| `data-gina-form-checkbox-value-as-state` | **Deprecated, transitional.** Set `"true"` to restore the pre-0.5.18 behavior where a checkbox's `value` decides its checked state. See [Checkboxes](#checkboxes). |

### Field-level

| Attribute | Effect |
|---|---|
| `data-gina-form-field-label` | Human label for the field, used by the `%l` message placeholder. |
| `data-gina-form-element-group` | Ties the field to the radio or checkbox whose `id` it names: the field is enabled and sent only while that control is checked. See [Fields that depend on a radio or checkbox](#fields-that-depend-on-a-radio-or-checkbox). |

### Submit control

| Attribute | Effect |
|---|---|
| `data-gina-form-submit` | Marks an `<a>` as a submit control (anchors are not native form controls). |
| `data-gina-form-submit-method` | Overrides the HTTP method a submit link uses. |
| `data-gina-form-submit-gated` | Written by Gina on the submit control: `"true"` while the form is invalid under live checking, removed when it validates. Pairs with the `gina-form-submit-disabled` class; carries a default look since 0.6.5. Style `[data-gina-form-submit-gated="true"]`. See [The submit control](#the-submit-control). |

### Loading

| Attribute | Effect |
|---|---|
| `data-gina-loading` | Written by Gina on the control that started an action: `"true"` while it runs, `"false"` once it settles. Style `[data-gina-loading="true"]`, never the bare attribute. Rename it with `gina.setOptions({ loadingAttribute: '…' })`. See [Loading state](#loading-state). |

---

## Not covered here

File uploads use a separate set of `data-gina-form-upload-*` attributes and a
different submission path (multipart, staged previews). That subsystem is
documented in its own chapter — see [File uploads](/guides/file-uploads).

---

## See also

- [Validation rules reference](/reference/validation-rules) — every rule,
  transform, signature, default message, and chaining gotcha.
- [Routing → Validator requirements](/guides/routing#validator-requirements) —
  the server-side `validator::{ ... }` syntax.
- [DTOs](/guides/dtos) — the body of a request checked before the action runs.
- [CSRF Protection](/guides/csrf) — the plugin behind the automatic
  `X-Gina-CSRF-Token` header.
- [Controllers](/guides/controller) — reading `req.post` / `req.put` and
  responding with `self.throwError()`.
- [Client-side components](/guides/client-components) — the custom-element
  authoring model that form-associated elements build on.
- [Popins](/guides/popin) — the dialog a contained form answers into, and its own
  `data-gina-dialog-target` partial swap.
- [SPA navigation](/guides/client-navigation) — GET navigation over the same region
  policy a form swap binds its content through.
