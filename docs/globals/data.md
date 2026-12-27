---
id: data
title: Data Helper
sidebar_label: Data
sidebar_position: 7
description: Global functions for parsing URL-encoded and JSON request bodies and encoding RFC 5987 header values in the Gina framework.
level: intermediate
prereqs:
  - '[Controllers](/guides/controller)'
---

# Data Helper

The data helper injects two global functions for parsing HTTP request bodies and
encoding file name characters. It is used internally by the framework's request pipeline (both engines) and is available in bundle code for manual body processing.

---

## `formatDataFromString(bodyStr)`

Parses a URL-encoded string, a JSON document or an object into a plain JavaScript object.

| Parameter | Type | Description |
|-----------|------|-------------|
| `bodyStr` | `string` \| `object` | A URL-encoded string (`key=value&...`), a JSON document (`{...}` or `[...]`), or an object, which is stringified first |

It returns the parsed object (an array for a `[`-leading document) — or `undefined` when a `{`- or `[`-leading input is not valid JSON.

### URL-encoded input

The string is split on `&`, each pair is split at its **first** `=`, and the name
and the value are then percent-decoded **exactly once**. An encoded `&`, `=` or `%`
inside a name or a value is therefore data, never a separator:

| Input | Result |
|-------|--------|
| `tag=a%26b&note=x%3Dy` | `{ tag: 'a&b', note: 'x=y' }` |
| `token=YWJj==` | `{ token: 'YWJj==' }` — a raw `=` inside a value is kept |
| `pct=100%2525` | `{ pct: '100%25' }` — decoded once, not twice |

Values stay **strings** on this path: `true`, `false`, `on` and `null` are not
converted. A value that is itself a JSON document (`filter={"active":"true","n":1}`,
raw or percent-encoded once) is parsed as JSON and keeps its own types —
`{ filter: { active: 'true', n: 1 } }` — while a value that merely starts with
`{` or `[` and is not JSON (`[DRAFT] Report`) is kept as text. A segment without
`=` is dropped, `name=` gives `''`, and a repeated name keeps its last value.

### JSON documents and objects

A JSON document is **never** percent-decoded: a value whose text holds `%20` or
`%22` is kept exactly as written. Before the document is parsed, quoted tokens in
its text are cast:

| Raw string | Resulting value |
|------------|----------------|
| `"true"` | `true` |
| `"false"` | `false` |
| `"on"` | `true` |
| `"null"` (any case) | `null` |
| All others | unchanged |

An object is stringified first and follows the same rule — this is how the
browser validator and DTO routes hand their fields over.

A top-level `__proto__`, `constructor` or `prototype` name is dropped on every
path.

A `[`-leading document gives an array. An element that is an object is parsed
like a document of its own: its bracket keys nest and the three names above are
dropped. Any other element (a number, a string, `null`, a nested array) is kept
as it is:

| Input | Result |
|-------|--------|
| `[{"a[b]":"1"},2,null]` | `[ { a: { b: '1' } }, 2, null ]` |
| `["x","true"]` | `[ 'x', true ]` — the quoted `"true"` is cast, as above |

*Since 0.7.5; before, every element was replaced by the array itself, a circular
value that `JSON.stringify` cannot serialize.*

### Nested keys

Bracket notation in field names is expanded into nested objects:

```
user[name]=Alice&user[role]=admin
```

```js
{
    user: {
        name : 'Alice'
      , role : 'admin'
    }
}
```

Deep nesting is supported:

```
filters[date][from]=2025-01-01&filters[date][to]=2025-12-31
```

Empty brackets are **not** array notation: `b[]=x&b[]=y` gives `{ b: { '': 'y' } }`.
Use explicit indexes (`b[0]=x&b[1]=y`) to build an array.

A parent whose keys mix indexes and names is an object keyed by both,
whatever the order:

```
items[0][id]=a0&items[1][id]=a1&items[selected]=a1
```

```js
{
    items: {
        0        : { id: 'a0' }
      , 1        : { id: 'a1' }
      , selected : 'a1'
    }
}
```

The same keys with `items[selected]` first give the same object. A parent whose
keys are all indexes stays an array. These rules apply to request bodies, query
strings, multipart text fields and the forms the browser validator sends.

A segment is always a key of the data, also when every object inherits a member of that
name: `count[min]=1` gives `{ count: { min: '1' } }` (since 0.7.18; before, the field was
lost). A number or a boolean takes no nested field; a text is replaced by the nested one.

A name holds at most 64 `[`. A name with more is ignored, and the other fields are kept
(since 0.7.18; before, there was no limit).
*Since 0.7.5; before, a name that came after the indexes replaced the first
element with `{}` and was itself lost when the data was serialized.*

#### How far an index can reach

A list may start late or skip an index: `a[1]=b&a[3]=c` gives a list of four slots,
two of them empty. The whole input, a request body, a query string or a form, may open
**1,000 empty slots in all**, counted in the order of the fields. Past that, an index is
a key and its level is an object:

| Input | Result |
|---|---|
| `a[1]=b&a[3]=c` | a list of 4 slots: `b` at index 1, `c` at index 3 |
| `a[1000]=x` | a list of 1,001 slots, 1,000 of them empty |
| `a[1001]=x` | `{ a: { 1001: 'x' } }` |
| `a[0]=x&a[5000]=y` | `{ a: { 0: 'x', 5000: 'y' } }` |
| `a[1000]=x&b[1]=y` | a list for `a`, which opens every slot; `b` is `{ 1: 'y' }` |
| `a[01]=x` | `{ a: { '01': 'x' } }`: with a leading zero it is a name |

A slot that is filled later no longer counts, so a list sent in ascending order from 0
can be of any length. A list sent highest index first is an object when its first index
is above 1,000. To key rows by an id, use a name that cannot be
read as an index (`units[id-1042]`), or read the level with `Object.keys()`, which works
on a list and on an object.

*Since 0.7.18; before, `a[9999999]=1` built a list of 10,000,000 slots.*

### Examples

```js
// URL-encoded body — values stay strings
var data = formatDataFromString('name=Alice&active=true&count=null');
// → { name: 'Alice', active: 'true', count: 'null' }

// an encoded & or = inside a value is data
var data = formatDataFromString('tag=a%26b&note=x%3Dy');
// → { tag: 'a&b', note: 'x=y' }

// JSON document — quoted tokens are cast, percent-escapes are kept
var data = formatDataFromString('{"name":"Alice","active":"true","q":"50%20off"}');
// → { name: 'Alice', active: true, q: '50%20off' }
```

---

## `encodeRFC5987ValueChars(str)`

Encodes a string for use in a `Content-Disposition` or `Content-Type` header
parameter value per [RFC 5987](https://datatracker.ietf.org/doc/html/rfc5987).

| Parameter | Type | Description |
|-----------|------|-------------|
| `str` | `string` | Value to encode (typically a filename) |

```js
var header = 'attachment; filename*=UTF-8\'\'' + encodeRFC5987ValueChars('rapport annuel 2025.pdf');
res.setHeader('Content-Disposition', header);
```

Letters, digits and `-`, `_`, `.`, `!`, `~` are not encoded. Everything else is
percent-encoded as UTF-8 byte sequences — including `*`, `'`, `(` and `)`, which
RFC 5987 does not allow unescaped (`encodeRFC5987ValueChars("a*b'c")` →
`a%2Ab%27c`).

---

## See also

- [Routing guide](/guides/routing) — how request bodies are made available to controllers
- [Controller guide](/guides/controller) — `req.body` usage
