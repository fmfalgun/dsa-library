---
slug: javascript-basics
kind: concept
title: "JavaScript basics"
summary: "Values, conditions, loops, functions, strings, arrays, objects, maps and errors in JavaScript."
type: language
aliases: []
prerequisites: []
related: []
tags: [javascript, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

JavaScript runs in browsers and, with Node.js, on servers: `node file.mjs`. Types belong to values, not to variables, and many operators convert types silently.

- Use `const` by default and `let` when the variable must change. Avoid the old `var`.
- Compare with `===`, never with `==`, which converts types first.
- All ordinary numbers are 64-bit floating point. Whole numbers are exact only up to 2^53.
- There are two values for "nothing": `undefined` (never set) and `null` (set to nothing on purpose).

## Syntax at a glance

| Task | JavaScript |
| --- | --- |
| Print | `console.log(value);` |
| Text with values | a template: backticks around the text, with `${name}` inside |
| Condition | `if (x > 0) { ... } else { ... }` |
| Counting loop | `for (let i = 0; i < n; i += 1)` |
| Loop over items | `for (const item of items)` |
| Loop with positions | `for (const [index, item] of items.entries())` |
| Function | `function add(a, b) { return a + b; }` |
| Arrow function | `const add = (a, b) => a + b;` |
| Array | `const values = [1, 2, 3];` |
| Object | `const user = { name: 'Asha', age: 25 };` |
| Whole-number division | `Math.floor(7 / 2)` |
| Text to number | `Number(text)` |
| Default for null or undefined | `value ?? 'none'` |
| Access unless missing | `user?.address?.city` |

## Examples

### Values, conditions and loops

```javascript
import assert from 'node:assert/strict';

/** Returns a word for the sign of number. */
function describe(number) {
  if (number > 0) return 'positive';
  return number === 0 ? 'zero' : 'negative';
}

/** Returns the first power of two above limit. */
function powerAbove(limit) {
  let power = 1;
  while (power <= limit) power *= 2;
  return power;
}

assert.deepEqual([5, 0, -5].map(describe), ['positive', 'zero', 'negative']);
assert.equal(powerAbove(1000), 1024);
assert.equal(7 / 2, 3.5); // no whole-number division
assert.notEqual(0.1 + 0.2, 0.3); // floating point is inexact
assert.equal('5' * 2, 10); // converted to a number
assert.equal('5' + 2, '52'); // converted to text
assert.equal(typeof 'a', 'string');
assert.ok(Number.isNaN(Number('abc')));
assert.equal(2n ** 70n, 1180591620717411303424n); // BigInt: whole numbers of any size
```

### Arrays, objects, maps and sets

```javascript
import assert from 'node:assert/strict';

const values = [3, 1, 2];
values.push(10); // add at the end; pop() removes it again
values.sort((first, second) => first - second);
assert.deepEqual(values, [1, 2, 3, 10]);
assert.deepEqual(values.slice(1, 3), [2, 3]);
assert.equal(values.at(-1), 10);
assert.ok(values.includes(2) && values.indexOf(7) === -1);

const user = { name: 'Asha', marks: { maths: 81 } };
user.city = 'Delhi'; // properties can be added at any time
const { name, marks: { maths } } = user; // take an object apart
assert.deepEqual([name, maths, Object.keys(user).length], ['Asha', 81, 3]);
const shallow = { ...user, name: 'Ravi' }; // a changed copy
shallow.marks.maths = 0; // inner objects are still shared
assert.deepEqual([user.name, user.marks.maths], ['Asha', 0]);

const counts = new Map(); // keys of any type, in order of insertion
for (const word of 'to be or not to be'.split(' ')) counts.set(word, (counts.get(word) ?? 0) + 1);
assert.equal(counts.get('to'), 2);
assert.equal(new Set([1, 1, 2]).size, 2);
```

### Functions and errors

```javascript
import assert from 'node:assert/strict';

/** Joins any number of words; options are passed as an object. */
function joinWords(words, { separator = ' ', upper = false } = {}) {
  const joined = words.join(separator);
  return upper ? joined.toUpperCase() : joined;
}

/** Returns the age in text; throws RangeError if it is not sensible. */
function parseAge(text) {
  const age = Number(text);
  if (!Number.isInteger(age) || age < 0 || age > 150) throw new RangeError(`unlikely age: ${text}`);
  return age;
}

/** Returns the age, or null if text holds no sensible one. */
function tryParseAge(text) {
  try {
    return parseAge(text);
  } catch (error) {
    if (error instanceof RangeError) return null;
    throw error; // not ours to handle
  }
}

const sum = (...numbers) => numbers.reduce((total, number) => total + number, 0);

assert.equal(joinWords(['a', 'b']), 'a b');
assert.equal(joinWords(['a', 'b'], { separator: '-', upper: true }), 'A-B');
assert.equal(sum(1, 2, 3), 6);
assert.deepEqual(['42', '900', 'abc'].map(tryParseAge), [42, null, null]);
assert.equal(JSON.stringify({ a: [1, null] }), '{"a":[1,null]}');
assert.equal(JSON.parse('{"a":1}').a, 1);
```

## Pitfalls

- `[10, 9, 1].sort()` sorts as text and gives 1, 10, 9. Pass a comparison function for numbers.
- `const` protects the name, not the content: a `const` array can still change.
- Two arrays or objects with the same content are not `===`; only the same object is.
- `for (const key in array)` gives the positions as text. Use `for...of` for the items.
- False values are `false`, `0`, `''`, `null`, `undefined`, `NaN` and `0n`. An empty array counts as true.
- `value || 5` also replaces 0 and empty text. `value ?? 5` replaces only null and undefined.

## Notes

- TypeScript adds types that are checked before the program runs, and it is common in larger projects.
- Files with `import` are modules (`.mjs`, or `"type": "module"` in `package.json`). Older Node code uses `require`.
