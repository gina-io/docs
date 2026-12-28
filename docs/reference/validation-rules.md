---
title: Validation Rules
sidebar_label: Validation Rules
sidebar_position: 3.5
description: The complete catalog of Gina form-validator rules, transforms, and meta methods — signatures, JSON forms, default messages, return values, and the chaining and ordering rules that govern how they combine.
level: intermediate
prereqs:
  - '[Forms and Validation](/guides/forms-and-validation)'
  - '[Routing → Validator requirements](/guides/routing#validator-requirements)'
---

# Validation Rules

These rules are the shared grammar used in two places:

- **Rule files** — `src/<bundle>/forms/rules/<name>.json`, where each field maps
  to an object of `ruleName: argument` pairs (see
  [Forms and Validation](/guides/forms-and-validation)).
- **Route requirements** — `validator::{ ... }` constraints in `routing.json`
  (see [Routing → Validator requirements](/guides/routing#validator-requirements)).

The same engine runs in the browser (for live feedback) and on the server (for
trust), so a **built-in** rule behaves identically in both.
[Custom validators](#custom-validators) are the exception — they apply in the
browser only.

How the resulting valid/invalid state is *presented* — the submit control's
`data-gina-form-submit-gated` marker, the `.gina-form-submit-disabled` class,
and why Gina does not disable the control while the form is invalid — is not a
rule concern and lives in
[Forms and Validation → The submit control](/guides/forms-and-validation#the-submit-control).

## Reading this page

Most rules are used **declaratively** in JSON — you name the rule and give it an
argument:

| Value in JSON | Passed to the rule as |
|---|---|
| `true` | a single `true` argument |
| a number / string | one scalar argument |
| an array | spread as positional arguments |

Each entry below shows the **JSON form** (what you write in a rule file or
requirement) and the **fluent signature** (how the rule is called when you write
a [custom validator](#custom-validators) or chain rules by hand). Inputs reach
every rule as **strings** on the declarative paths (browser field values and
URL-encoded bodies are always strings), so rules coerce as needed.

:::note Not every path delivers a string
Two paths hand a rule a **real JavaScript value** rather than a string, so a
rule must be correct for both:

- **JSON request bodies** keep their parsed types — a numeric field arrives as a
  `Number`, including when a `validator::{}` [routing requirement](/guides/routing)
  validates it, since the parsed body is merged into the validated data.
- **A preceding transform** — [`toInteger`](#tointeger) and
  [`toFloat`](#tofloat) leave a real number on the value, so every rule chained
  *after* one of them receives a number even in the browser.
:::

On the server, a rule reaches a field of a nested object (`address[city]`) at most 64 levels
below its top-level field, and under a dotted name of at most 1,024 characters. A rule on any other
nested field has no effect (since 0.7.18; before, there was
no limit). The data itself is not cut: your action receives it whole.

---

## Data rules

Data rules check a value and record an error if it fails.

### isRequired

`isRequired(isApplicable)` · JSON: `"isRequired": true`

Requires a non-empty value. Fails on `undefined`, `null`, `""`, and
whitespace-only values — `"   "` fails; `" john"` passes (before 0.6.5 any
*leading* whitespace failed too). Pair it with [`trim`](#trim) to clean stray
padding off the stored value. Passing `false` (`"isRequired": false`) marks the
field optional and short-circuits the check.

- **Default message:** *Cannot be left empty*
- **Autofill variant:** *Filled in by your browser: click the field to confirm it*
  — rendered instead of the default when the browser autofilled the control but
  still withholds its value from script at submit time (label key
  `isRequiredAutofill`; the control also carries
  `data-gina-form-autofill-withheld="true"` while in that state). *Since 0.6.27.*
- **Must come first** — see [Chaining and ordering](#chaining-and-ordering).

```json
"email": { "isRequired": true, "isEmail": true }
```

### isEmail

`isEmail()` · JSON: `"isEmail": true`

Checks a syntactically valid email address. A string value is lowercased first.

- **Default message:** *A valid email is required*
- An empty value is left to [`isRequired`](#isrequired) alone — `isEmail` adds no
  message of its own to a blank field, whether or not the field is required.
- A **non-string** value (a `123` or `true` arriving from a JSON body, say) is
  left untouched and simply fails the check, recording the normal message. It is
  never silently accepted.

```json
"email": { "isRequired": true, "isEmail": true }
```

### isString

`isString(minLength, maxLength)` · JSON: `"isString": true | N | [min, max]`

Checks that the value is a string, with optional length bounds.

| JSON | Meaning |
|---|---|
| `true` | any string |
| `8` | at least 8 characters |
| `[8]` | at least 8 characters — a one-element array supplies only the minimum, so this is identical to `8` |
| `[8, 72]` | between 8 and 72 characters |
| `[8, 8]` | exactly 8 characters — an exact length needs both bounds |

- **Default messages:** *Must be a string* · *Should be at least %s characters*
  · *Should not be more than %s characters* · *Must have %s characters* (exact).

```json
"password": { "isRequired": true, "isString": [8, 72] }
```

An object or a list is refused (*Must be a string*), since 0.7.18. A number or a boolean is not
refused, and no length bound applies to it: when the type matters, check it in the action. An empty
string, `null` and an absent field are left to [`isRequired`](#isrequired).

### isInteger

`isInteger(minLength, maxLength)` · JSON: `"isInteger": true | N | [min, max]`

Checks for a whole number. The value is coerced to a `Number`. Optional bounds
constrain the **length of the value's string form**, following the same shape as
[`isString`](#isstring) — `[5]` is a minimum, `[5, 5]` an exact length. For a
positive value that is its digit count; a **negative** value counts its minus
sign too (`-123` is 4), consistent with the same value arriving as a string.

:::caution Bounds are enforced on numeric values since 0.6.3
Before 0.6.3 these bounds were silently ignored whenever the value reached the
rule as a real number rather than a string — no error, no warning, and the field
reported valid. If you declare `"isInteger": N` or `"isInteger": [min, max]` on a
field that can carry a numeric value (a JSON body, or anything chained after
[`toInteger`](#tointeger)), the bound starts being enforced at 0.6.3 and input
that used to pass may now fail. See the
[migration note](/migration#fixed--isinteger-digit-bounds-are-enforced-on-numeric-values).
:::

- **Default messages:** *Must be an integer* · *Should be at least %s characters*
  · *Should not be more than %s characters* · *Must have %s characters* (exact)

```json
"quantity": { "isRequired": true, "isInteger": true }
```

### isNumber

`isNumber(minLength, maxLength)` · JSON: `"isNumber": true | [min, max]`

Checks for an integer or a float. Accepts `,` or `.` as the decimal separator
and strips surrounding whitespace; optional bounds constrain the number of
digits.

- **Default message:** *Must be a number: allowed values are integers or floats*

```json
"amount": { "isRequired": true, "isNumber": true }
```

### isFloat

`isFloat()` · JSON: `"isFloat": true`

Checks for a value with a fractional part. String floats such as `"1.5"` pass;
whole numbers (`"2"`) **fail** — an integer is not a float. A `,` is accepted as
the decimal separator.

- **Default message:** *Must be a proper float*

```json
"rate": { "isRequired": true, "isFloat": true }
```

### isDate

`isDate(mask)` · JSON: `"isDate": "yyyy-mm-dd"` (or `true` for the default)

Checks that the value parses as a date under `mask`. The mask defaults to
`"yyyy-mm-dd"`; separators may be `/`, `-`, or a space, and the field order
follows the mask — so `"dd/mm/yyyy"` accepts `15/06/2023`. Impossible dates
(e.g. `2023-02-30`) are rejected.

- **Default message:** *Must be a valid Date*
- **Returns the field object**, so it chains like any other rule. The parsed
  `Date` becomes the field's value, which is what [`format`](#format) consumes.
- **Submits `yyyy-mm-dd`.** Whatever mask you validate with, the submitted
  payload carries a plain calendar date — `"2026-09-18"` — matching the
  `{ "type": "string", "format": "date" }` this field already publishes. The
  mask governs how the input is parsed, not what goes on the wire.

:::note Changed in 0.5.4
Earlier versions returned the parsed `Date` instead of the field, which ended any
chain continuing past it. On 0.5.3 and below, follow `isDate` with
[`.format()`](#format) or capture the field separately.
:::

:::caution Changed in 0.6.32
Earlier versions submitted the `Date` object itself, which JSON serialises as a UTC
instant — so a user east of UTC submitted the **previous day** (`2026-09-18` picked in
Paris arrived as `2026-09-17T22:00:00.000Z`). The payload is now a `yyyy-mm-dd` string.
The field's value is still a `Date`, so `format` chains are unaffected; see the
[0.6.31 → 0.6.32 migration notes](/migration#0631--0632).
:::

```json
"birthdate": { "isRequired": true, "isDate": "dd/mm/yyyy" }
```

### isBoolean

`isBoolean()` · JSON: `"isBoolean": true`

Accepts `true`/`"true"`/`1` and `false`/`"false"`/`0`, coercing to a real
boolean. A required `false` is valid (an unchecked-but-required toggle does not
fail). Anything outside that set is rejected — including a checkbox posting the
HTML default `"on"`, the strings `"1"` and `"0"`, and case variants like
`"TRUE"`.

- **Default message:** *Must be a valid boolean*
- An empty value is left to [`isRequired`](#isrequired) alone — `isBoolean` adds
  no message of its own to a blank field, whether or not the field is required
  (since 0.6.3; before that a blank field reported *Must be a valid boolean*,
  and on a required field that message replaced *Cannot be left empty*).

```json
"acceptsTerms": { "isRequired": true, "isBoolean": true }
```

### isInList

`isInList(...allowedValues)` · JSON: `"isInList": ["a", "b", "c"]`

Closed-set membership. The value must be **strictly equal** to one of the listed
values. The argument **must be an array**; an empty list rejects every value.

- **Default message:** *Must be one of: %s* (`%s` lists the allowed values)

```json
"status": { "isRequired": true, "isString": true, "isInList": ["draft", "pending", "sent", "paid"] }
```

List values are **literal text** — a `$` has no reference meaning here
(`$name` references exist only in [`is`](#is) expressions), so since 0.6.3 a
value such as `"$100"` validates as its literal (earlier versions threw).
Avoid a value that coincides with `$` + one of the form's own field names —
it is currently reinterpreted as a reference and can never match.

### isJsonWebToken

`isJsonWebToken()` · JSON: `"isJsonWebToken": true`

Checks the three dot-separated base64url segments of a JWT.

- **Default message:** *Must be a valid JSON Web Token*

:::note
This rule lowercases a string value as part of its check, which is destructive
to a real token. Use it to validate shape, not to pass a token through
unchanged. A non-string value is left untouched and fails the check.
:::

### isIban

`isIban()` · JSON: `"isIban": true`

Checks an International Bank Account Number (ISO 13616): the shape, the
official per-country length when the country code is one of the 87 registered
countries, and the ISO 7064 MOD 97-10 checksum.

- **Default message:** *A valid IBAN is required*
- The check is a **tolerant read**: case and space/hyphen separators are
  normalized for validation only — `DE89 3704 0044 0532 0130 00` and
  `de89370400440532013000` both validate — and the stored value is **never
  mutated**: the application receives exactly what the user typed.
- An unknown country code passes on shape + checksum alone, so a registry gap
  never hard-fails a well-formed IBAN.
- An empty value is left to [`isRequired`](#isrequired) alone; a non-string
  value fails the check without being touched.

```json
"accountIban": { "isRequired": true, "isIban": true }
```

### isBic

`isBic()` · JSON: `"isBic": true`

Checks a Business Identifier Code (ISO 9362): a 4-letter business party
prefix, a 2-letter country code, a 2-character alphanumeric location code and
an optional 3-character branch code — 8 or 11 characters in total.

- **Default message:** *A valid BIC is required*
- Case-insensitive, and the stored value is never mutated.
- An empty value is left to [`isRequired`](#isrequired) alone; a non-string
  value fails the check without being touched.

```json
"bankBic": { "isRequired": true, "isBic": true }
```

### is

`is(condition, errorMessage)` · JSON: `"is": <condition>`

A general-purpose condition. `condition` may be:

- a **boolean** — used directly;
- a **regular expression** — a `RegExp` or a `/pattern/flags` string, tested
  against the value;
- a single **comparison expression** referencing other fields by `$name`, e.g.
  `"$password === $passwordConfirm"`.

`$name` references are an `is`-only grammar: in every **other** rule's
arguments a `$` is plain literal text (since 0.6.3 — earlier versions threw a
`TypeError` when an array-form rule's first value carried a `$` that matched no
field name).

A `$name` token is `$` immediately followed by the name of a field of the form.
The longest field name wins (`$password-confirm` is never read as `$password`
followed by `-confirm`), and a token ends where its name ends as long as the next
character is not a name character (`A-Z`, `a-z`, `0-9`, `_`, `-`) — so
`($password) === ($passwordConfirm)` and `$a===$b` resolve, while `$passwordX`
leaves `password` alone. Names are matched exactly (case included), and any
character a field name may carry (`$user[email]`, `$user.email`) is fine. A `$`
that names no field stays literal, and a `$` inside a referenced **value** is
never resolved: `abc$email` compares as those eight characters. (Since 0.6.33 —
earlier, a token had to be followed by whitespace or the end of the condition in
route requirements and fluent `is()` calls, a field name holding a bracket never
resolved, and a value containing `$otherField` was substituted a second time, so
such a value could never be confirmed; see the
[migration note](/migration#fixed--every-field-token-follows-one-grammar-restart-and-re-bake-behaviour-change).)

For safety, free-form expressions are restricted to one regex test or one binary
comparison (`===`, `!==`, `==`, `!=`, `<`, `>`, `<=`, `>=`); anything else is
rejected.

Referenced values are compared exactly as typed, whatever they contain — quotes,
backslashes, line breaks, parentheses, the word `return`, `$&`, or only symbols and
non-ASCII letters such as `!!!` or `é€` (since 0.6.33 — earlier, a double quote, a
backslash or a line break stopped the whole validation pass, parentheses and
`return` inside a value were ignored so `ab(cd` matched `ab)cd`, and a value with no
ASCII letter or digit never matched; see the
[migration note](/migration#fixed--a-referenced-value-is-compared-exactly-as-typed-restart-and-re-bake-behaviour-change)).
A referenced field with a number rule (`isNumber`, `isInteger`, `isFloat`, `toFloat`
or `toInteger`) is compared as a number when its value is one, and as text
otherwise.

A string literal written in the condition itself follows JSON escaping: `\"` is a
double quote and `\\` a backslash (in a JSON rule file, write each backslash twice).
A literal that is not valid JSON is read as written.

- **Default message:** *Condition not satisfied* (override with the second
  argument or [`setFlash`](#setflash)).

```json
"passwordConfirm": { "is": "$password === $passwordConfirm" }
```

A confirmation field is typically also **required**. Pairing `is` with
`isRequired` on the same field is safe — while the field is blank, `isRequired`
reports it, and the condition neither errors nor adds a message of its own
(since 0.6.3; before that a blank required field also collected a second
*Condition not satisfied*). Use the two-argument form to set a message (keep
`isRequired` first):

```json
"passwordConfirm": {
  "isRequired": true,
  "is": ["$password === $passwordConfirm", "Passwords do not match"]
}
```

:::tip Applying a rule twice
To attach the same rule to one field more than once in a rule file, suffix it
with a number — `is`, `is1`, `is2`. Each runs independently and records any
failure under its own key on both the client and the server, so a per-field
error map sees one entry per alias.
:::

---

## Transforms

Transforms coerce or rewrite the value in place. They run as part of the rule
chain, so order them relative to the checks that depend on the result.

### toInteger

`toInteger()` · JSON: `"toInteger": true`

Rounds the value to the nearest integer (`Math.round`). A falsy value is left
untouched.

- **Default message:** *Could not be converted to integer*

`toInteger` leaves a **real number** on the value, not a string — so every rule
chained after it receives a number, in the browser as well as on the server.
Rules that inspect the value's text (such as the [`isInteger`](#isinteger)
length bounds) operate on its string form; this works correctly from 0.6.3
onward, and the bounds were silently skipped in a `toInteger` → `isInteger`
chain before then.

### toFloat

`toFloat(decimals)` · JSON: `"toFloat": N`

Coerces the value to a float rounded to `decimals` places (default `2`),
handling thousands separators.

:::info Context-safe
`toFloat` works in **both contexts**. In the browser it prefers the live DOM
element's value when one is reachable (the rendered input may carry a
display-formatted value); on the server — where the submitted value **is** the
raw value — it uses the field value directly. For validation without coercion,
use [`isFloat`](#isfloat) or [`isNumber`](#isnumber).
:::

- **Default messages:** *Could not be converted to float* · *Value must be a
  valid number*

### trim

`trim(isApplicable)` · JSON: `"trim": true`

Strips leading and trailing whitespace from a string value. A non-string value
is passed through untransformed rather than raising an error.

:::warning Always pass `true`
`trim` only acts — and only continues a chain — when called with `true`.
`trim(false)` or `trim()` is a no-op that breaks a fluent chain (it returns
nothing). In a rule file always write `"trim": true`.
:::

### format

`format(mask, utc)` · JSON: `"format": "isoDateTime"`

Formats a `Date` value to a string using `mask`. It is designed to follow
[`isDate`](#isdate), which produces the `Date` it consumes — and it works in
**both contexts** (the date-format helper is installed server-side too).

- **Returns a string** — it is terminal; do not chain another rule after it.
- **Requires `isDate` first** — on a value that is not a `Date`, `format`
  throws a named rule-authoring error (`apply isDate(mask) before
  format(mask)`) rather than formatting anything: chain or declare
  [`isDate`](#isdate) before it.

```js
// fluent form, e.g. inside a custom validator
field.isDate('dd/mm/yyyy').format('isoDateTime');
```

---

## Meta and control

These methods shape output, labels, messages, and async checks rather than
validating a value directly.

### set

`set(value)` · JSON: `"set": <value>`

Sets the field's value and writes it to the element's `value` attribute.

:::info Context-safe
`set` works in **both contexts**: the field value it assigns is what downstream
rules and the validated payload consume. The DOM reflection (writing the
element's `value` attribute) happens only in the browser, where a live element
exists.
:::

### setLabel

`setLabel(label)` · JSON: `"setLabel": "Email address"`

Sets the human label used by the `%l` message placeholder (the declarative
equivalent of the `data-gina-form-field-label` attribute).

### setFlash

`setFlash(regex, flash)` · JSON: `"setFlash": [null, "Please enter a work email"]`

Overrides the error message for the field. **Only the second argument (`flash`)
is used** — the first is ignored. Subsequent rules that fail use this message
instead of their default.

### exclude

`exclude(isApplicable)` · JSON: `"exclude": true`

Drops the field from the validated output (`toData()` removes it). Pass `false`
to keep it. Useful for confirmation fields you validate but do not want to
persist or send.

```json
"passwordConfirm": { "is": "$password === $passwordConfirm", "exclude": true }
```

### query

`query(options)` · JSON: `"query": { ... }`

Validates the value against a remote endpoint (e.g. a uniqueness check): see
[what the endpoint answers](#what-the-endpoint-answers).

- In the **browser** it performs an asynchronous `XMLHttpRequest` and is
  effectively terminal — put it **last** in the chain.
- **Before 0.7.8**, a field whose only rule is `query`, or a `query` field that drives a `_case_` block,
  could freeze the tab or send requests without end on an otherwise valid form: see the
  [migration notes](/migration).
- **Before 0.7.9**, an answer that arrived after its form was destroyed, or after the field was moved
  out of its form, threw an uncaught `TypeError` in the page; since 0.7.9 it is dropped: see the
  [migration notes](/migration).
- On the **server** it returns a `Promise`.
- **Default message:** *Must be a valid response*

Response placeholders use the `{{path.to.value}}` syntax (distinct from the
`%`-tokens used by every other message — see
[Messages and placeholders](#messages-and-placeholders)). A field error containing no
`{{placeholder}}` is used verbatim; one that is not a string is ignored, and the rule
keeps its resolved label. A field error that is a raw server stack trace — which an
[`ApiError`](/globals/api-error) produces when the underlying error has no message of
its own — is replaced with a neutral message outside `local` scope, so backend
internals never reach the form.

#### Options

| Key | Type | Meaning |
|---|---|---|
| `url` | string | Endpoint to call. A gina route name (`name@bundle`) is resolved through the router; anything starting with `http` is used as-is. |
| `data` | object | Request payload. A `POST`, `PUT` or `PATCH` rule sends it as a JSON body; a `GET`, `HEAD` or `DELETE` rule sends it in the query string, each key once and an object value as its JSON text (since 0.7.5; before, a rule run in the browser sent its data only as a body, which a `GET` drops and a gina bundle does not read on a `DELETE`). A `$fieldName` token anywhere in a value is replaced with that sibling field's current value before the call — exactly as typed, quotes and backslashes included (since 0.6.33). The token follows the same rule as in [`is`](#is): the longest field name wins, whatever its spelling (`$passwordConfirm`, `$Email`), a token ends at the first character outside `A-Z a-z 0-9 _ -`, and a `$` naming no field is sent as typed (before 0.6.33 it was sent as the string `null`, and a camelCase name resolved only its lowercase prefix). |
| `validIf` | boolean | The response `isValid` the rule treats as a **pass**. Defaults to `true`; set `false` for a "must NOT exist" check such as a uniqueness probe. |
| `method` | string | HTTP method. Defaults to `GET`. |
| `headers` | object | Request headers, merged over the defaults. See the caution below. |
| `withCredentials` | boolean | Send cookies cross-origin. Defaults to `false`. |
| `isSynchrone` | boolean | Issue the request synchronously. Defaults to `false`; leave it alone unless you know why you need it. |
| `responseType` | string | Passed through to the `XMLHttpRequest`. |

A rule's own options win over the defaults, so anything you declare here
overrides the built-in value rather than being merged under it.

#### What the endpoint answers

JSON, with a boolean `isValid`:

```json
{ "isValid": true }
```

The rule passes when `isValid` equals `validIf`. An answer without `isValid` counts as `false`.

To choose the message of a failed check, add `error` and `fields`, whose keys are field names:

```json
{
  "isValid": false,
  "error": "Not available",
  "fields": { "username": "This name is taken" }
}
```

The message of the field is shown, unless the rule declares its own `error`. Both `error` and `fields` must be
there: with one of them missing, `fields` is not read.

In the browser, three things decide whether a request is sent, and what the form keeps:

- **An earlier error stops it.** When a field checked before this one is already invalid, no request is sent. The
  check runs once that field is corrected and the form is checked again.
- **An unchanged value is not asked twice.** The earlier verdict, and its message, stand until the value changes.
- **The value is put in lower case.** When the answer arrives, a string value is kept in lower case in the
  form's data, as [`isEmail`](#isemail) does.

:::caution Values containing `+` — declare `Content-Type` explicitly
The request body of a `POST`, `PUT` or `PATCH` rule is JSON, but on **0.6.17 and earlier** it is labelled
`application/x-www-form-urlencoded`. The server honours that label and reads
every `+` in the body as a space, as the form encoding prescribes, before parsing
it — so a check on an email plus-address such as `alias+tag@example.com` is
answered for `alias tag@example.com` instead. The body stays well-formed, so
nothing errors: the endpoint simply returns the wrong answer, and because a
`query` rule also gates the submit button the visitor cannot submit at all.

Declare the header explicitly to opt out:

```json
{
  "username": {
    "query": {
      "url": "checkUsername@myBundle",
      "method": "POST",
      "data": { "account": { "username": "$username" } },
      "headers": { "Content-Type": "application/json" }
    }
  }
}
```

Declaring the header explicitly behaves the same way on every version from
0.5.0 onward — including after the labelling above is corrected — so it is the
safe form to write regardless.
:::

### getValidationContext

`getValidationContext()` → `{ isGFFCtx, self, local, replace }`

Returns the engine context a [custom validator](#custom-validators) needs to
read sibling fields, the message catalog, and the placeholder helper. Not used
in declarative rule files.

---

## Chaining and ordering

When rules are written as a fluent chain — inside a
[custom validator](#custom-validators), or when the engine applies a rule file —
each rule normally returns the field object so the next rule can run. Two
behaviours are load-bearing:

**`isRequired` should come first.** An empty value is adjudicated by `isRequired`
alone: every other rule passes on a blank field, so an optional one is never
flagged, and a required one reports a single *Cannot be left empty* instead of a
pile of *"…is not valid"* messages stacked on top of it. "Empty" means the
**literal empty string** (and, for a browser field, an unfilled input — whose
value is exactly that). It does **not** mean falsy: since 0.6.3 the values `0`,
`false` and `[]` are validated like any other input rather than being mistaken
for blank — see the
[migration note](/migration#fixed--the-rule-engine-no-longer-treats-0-false-or--as-empty). Whether the **form** is
valid does not depend on the order — but each rule keeps its own per-field
`valid` flag consistent with a surviving `isRequired` error, and that flag is
only correct at every step when `isRequired` ran first.

**Some methods do not return the field — they end a chain:**

| Method | Returns | Consequence |
|---|---|---|
| [`format`](#format) | the formatted string | terminal |
| [`trim`](#trim) | the field **only** when called with `true` | always pass `true` |
| [`query`](#query) | async (browser) / a `Promise` (server) | put it last |

In a declarative rule file these are rarely an issue — you list rules and the
engine applies them — but they matter the moment you write a custom validator
that chains calls.

---

## Messages and placeholders

Every rule has a default message (listed above and collected below). Two
placeholder syntaxes exist:

- **`%`-tokens** — used by all standard messages, substituted from the field:
  `%l` → the field label, `%n` → the field name, `%s` → the size (a length bound
  or the allowed-values list).
- **`{{path.to.value}}`** — used only by [`query`](#query) responses, to pull a
  value out of the response body.

`%`-tokens are substituted in **whatever message the rule resolved** — the English
default, a translated label from the bundle catalog, or a `setErrorLabels()`
override alike. A translated `isStringMinLength` must therefore keep its `%s`, or
the bound disappears from the message.

:::caution `%` is a metacharacter
`%l`, `%n` and `%s` are the only tokens, and the lookup is case-sensitive. Any other
`%` immediately followed by letters is read as a placeholder and renders as the
literal text `undefined` — `%d`, `%L`, and a bare percent glued to a word such as
`20%sur le prix` (which matches `%sur`). Write `20 % sur le prix`, or reword. Gina
warns at bundle boot when a catalog label contains an unknown token.

`%l` reads the DOM attribute `data-gina-form-field-label`, so it is meaningful only
in the browser; server-side it renders as an empty string.
:::

:::note A label must be a string
A label that is not a string — an object, a number, an array — is discarded. The
engine warns once, naming the rule, and renders that rule's **English default**
instead; the field still fails validation. This holds wherever the label came from:
the bundle catalog, a `setErrorLabels()` override, a rule's `errorMessage` argument,
or a per-field `error`. Only the catalog case is also caught at bundle boot, since
that is the only one Gina can see before a request renders it.

*Changed in 0.5.14.* Before that the engine threw, which aborted the whole validation
pass — no message rendered, the form did not submit, and forms bound after it on the
same page were left unbound.
:::

Override messages three ways:

- **Per field** — [`setFlash`](#setflash) (declarative: `"setFlash": [null, "…"]`).
  Wins over everything below.
- **Per culture, in the catalog** — a `_validator.<rule>` block in
  `locales/<culture>.json`. See
  [Localizing built-in error labels](/guides/forms-and-validation#localizing-built-in-error-labels).
- **Per key, at runtime** — `gina.validator.setErrorLabels(labels[, culture])`,
  which overlays the catalog one key at a time rather than replacing it.

### Default message catalog

| Rule | Default message |
|---|---|
| `is` | Condition not satisfied |
| `isEmail` | A valid email is required |
| `isRequired` | Cannot be left empty |
| `isBoolean` | Must be a valid boolean |
| `isNumber` | Must be a number: allowed values are integers or floats |
| `isInteger` | Must be an integer |
| `isFloat` | Must be a proper float |
| `isDate` | Must be a valid Date |
| `isString` | Must be a string |
| `isJsonWebToken` | Must be a valid JSON Web Token |
| `isIban` | A valid IBAN is required |
| `isBic` | A valid BIC is required |
| `isInList` | Must be one of: %s |
| `query` | Must be a valid response |
| length (min) — `isString` / `isInteger` / `isNumber` | Should be at least %s characters |
| length (max) — `isString` / `isInteger` / `isNumber` | Should not be more than %s characters |
| length (exact) — `isString` / `isInteger` | Must have %s characters |
| length (exact) — `isNumber` | Must contain %s characters |
| `toInteger` | Could not be converted to integer |
| `toFloat` | Could not be converted to float / Value must be a valid number |

---

## Custom validators

When the built-in rules are not enough, drop a function file at:

```
src/<bundle>/forms/validators/<name>/main.js
```

It becomes a chainable rule named `<name>` that you can use like any other
(`"<name>": ...` in a rule file). Inside, reach the engine through
`this.getValidationContext()` to read sibling fields and set errors. Custom
validators get a default message of *Condition not satisfied*.

The browser compiles the file as an inline script — no `eval`, so a page needs
no `'unsafe-eval'` in its Content-Security-Policy, and the script carries the
page's own nonce when one is set (see the [CSP guide](/guides/csp)). Each
validator is compiled once per page and shows up in DevTools under `<name>.js`.

:::caution Browser-side only — not a server-side guarantee
A custom validator is applied in the browser, but it is **not** enforced on the
server: the server-side registration path is not wired, and the engine silently
skips a rule name it does not recognise. A rule file that leans on a custom
validator therefore gets live feedback and nothing more — re-check that
constraint in your action, or express it with built-in rules, before you trust or
persist the value.
:::

:::warning Trust boundary
Custom validator source is loaded from disk at bundle start and never from
request input. **Never let user-supplied data become a validator definition** —
validator files must be authored by you and shipped with the bundle.
:::

---

## Reading results

When validating by hand (in a custom validator or server-side path), the engine
exposes:

| Method | Returns |
|---|---|
| `isValid()` | `true` if no field has errors |
| `getErrors()` | errors keyed by field name, each a `{ ruleName: message }` map |
| `getErrors(fieldName)` | errors for a single field |
| `toData()` | the validated, transformed values (excluded fields removed) |

---

## See also

- [Forms and Validation](/guides/forms-and-validation) — the how-to: rule files,
  attributes, live checking, submission, and the server-side trust layer.
- [Routing → Validator requirements](/guides/routing#validator-requirements) —
  using these rules as route `requirements`.
