---
id: prototypes
title: Prototypes
sidebar_label: Prototypes
sidebar_position: 5
description: Built-in prototype extensions for Array, Object, JSON, and Date in the Gina framework, applied at startup and available globally in bundle code.
level: expert
prereqs:
  - '[JavaScript prototypes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Inheritance_and_the_prototype_chain)'
  - Framework internals
---

# Prototypes

The prototypes helper extends the built-in JavaScript globals (`Array`, `Object`,
`JSON`, `Date`) with utility methods and wires the [Date Format](./date-format.md)
helper onto `Date.prototype`. Extensions are applied at framework startup and are
available everywhere in bundle code without any `require()` call.

---

## `Array.prototype`

### `.clone()`

Returns a shallow copy of the array.

```js
var copy = [1, 2, 3].clone();
```

### `.inArray(value)`

Returns `true` if `value` is present in the array.

```js
['a', 'b', 'c'].inArray('b');   // → true
```

### `.from(array)`

Returns a new array with duplicate values removed. Polyfill for environments
without `Array.from`.

```js
[1, 2, 2, 3].from([1, 2, 2, 3]);   // → [1, 2, 3]
```

### `.toString()`

Joins the array elements with the default separator.

---

## `Object.prototype`

### `.count()`

Returns the number of own enumerable properties. Every own key counts, one named
`hasOwnProperty` included: each key is tested with the built-in
`Object.prototype.hasOwnProperty`, so no key of the object changes the result.

```js
({ a: 1, b: 2 }).count();                  // → 2
({ hasOwnProperty: 'x', a: 1 }).count();   // → 2
```

An object with no prototype, such as the result of `querystring.parse()` or of
`Object.create(null)`, inherits no `count()` to call. Reach the helper directly to
count it:

```js
Object.prototype.count.call(require('querystring').parse('a=1&b=2'));   // → 2
```

In a swig template, `count` and `functionCount` read only an object's own key since 0.7.11
(swig 2.12.4), so `{{ r.count() }}` renders an empty string: count in the action and pass the
number to the template.

---

## `JSON`

### `JSON.clone(obj)`

Returns a deep copy of `obj`: plain objects and arrays are copied, at every depth.

```js
var copy = JSON.clone({ nested: { value: 42 } });
```

It is not a `JSON.stringify()` / `JSON.parse()` round trip:

| In `obj` | In the copy |
|---|---|
| a plain object, an array | a copy |
| a `Date`, a `RegExp`, a `Buffer`, an `Error`, a class instance, an object without a prototype, a function | the same object, not a copy |
| a field named `constructor` or `prototype` | copied like any other field |
| a key that holds `undefined` | `null`, with a warning in the log (in the browser, `undefined`) |
| a key named `__proto__` (`JSON.parse()` can make one) | left out |

An object that refers to itself cannot be copied: the call throws a `RangeError`.

*Since 0.7.18 the class of an object is read from its prototype. Before, a plain object with a
field named `constructor` was returned as it is.*

### `JSON.escape(jsonStr)`

Escapes `\n`, `\r`, and `\t` characters inside a JSON string so it can be
safely embedded in another string context.

```js
JSON.escape('{"msg":"line1\nline2"}');
// → '{"msg":"line1\\nline2"}'
```

---

## `Date.prototype` {#date-prototype}

All [Date Format](./date-format.md) methods are attached to `Date.prototype`:

```js
var d = new Date();

d.format('isoDate');                      // → '2025-06-15'
d.format('shortDate2');                   // → '15/06/2025'
d.countDaysTo(new Date('2026-01-01'));
d.getDaysTo(new Date('2026-01-01'), 'isoDate');
d.getDaysInMonth();
d.getQuarter();
d.getHalfYear();
d.getWeek();
d.addHours(6);
d.addDays(-7);
d.addYears(1);
```

See [Date Format](./date-format.md) for full parameter documentation.

---

## `__stack`

A global property that returns the current V8 call stack as an array of
`CallSite` objects. Used internally by `getConfig()` and `getLib()` to detect
the calling bundle automatically.

```js
var stack  = __stack;
var caller = stack[1].getFileName();
```

---

## See also

- [Date Format helper](./date-format.md) — full documentation of the methods wired onto `Date.prototype`
