---
slug: javascript-features
kind: concept
title: "JavaScript language features"
summary: "Closures, this, call and apply and bind, callbacks, promises, async and await, generators and the event loop."
type: language
aliases: []
prerequisites: [javascript-basics]
related: []
tags: [javascript]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

In JavaScript, **functions are values**: they can be stored, passed on and returned. Two further ideas explain most surprises:

- The value of **`this`** depends on how a function is called, not on where it is written. Arrow functions are the exception: they take `this` from the surrounding code.
- JavaScript code runs on **one thread** with an **event loop**. Waiting for a network or a timer does not block; the rest of the code runs later as a callback.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| Call with a chosen `this` | `f.call(object, a, b)` |
| The same with a list of arguments | `f.apply(object, [a, b])` |
| New function with a fixed `this` | `const g = f.bind(object);` |
| Function that runs at once | `(() => { ... })();` |
| Spread | `Math.max(...values)` |
| Transform, filter, combine | `map`, `filter`, `reduce` |
| Promise | `new Promise((resolve, reject) => { ... })` |
| Wait for a promise | `const data = await load();` |
| Wait for all | `await Promise.all([a, b])` |
| Generator | `function* numbers() { yield 1; }` |

## Examples

### Closures and functions as values

```javascript
import assert from 'node:assert/strict';

/** Returns functions that share one private variable. */
function makeCounter() {
  let count = 0; // reachable only through the functions below
  return { increase: () => (count += 1), read: () => count };
}

/** Returns a version of compute that remembers its results. */
function memoize(compute) {
  const known = new Map();
  return (argument) => {
    if (!known.has(argument)) known.set(argument, compute(argument));
    return known.get(argument);
  };
}

const counter = makeCounter();
counter.increase();
counter.increase();
assert.equal(counter.read(), 2);
assert.equal(makeCounter().read(), 0); // every call creates a new variable

const ways = memoize((steps) => (steps < 2 ? 1 : ways(steps - 1) + ways(steps - 2)));
assert.equal(ways(70), 308061521170129);

const students = [{ name: 'Asha', marks: 81 }, { name: 'Ravi', marks: 67 }, { name: 'Meena', marks: 92 }];
const best = students.filter(({ marks }) => marks > 70).map(({ name }) => name);
assert.deepEqual(best, ['Asha', 'Meena']);
assert.equal(students.reduce((total, { marks }) => total + marks, 0), 240);

const add = (first) => (second) => first + second; // one argument at a time: currying
assert.equal(add(2)(3), 5);
```

### this, call, apply and bind

```javascript
import assert from 'node:assert/strict';

const asha = {
  name: 'Asha',
  greet(greeting, mark) {
    return `${greeting}, ${this.name}${mark}`;
  },
  laterNames() {
    return [1, 2].map(() => this.name); // the arrow function keeps this
  },
};
const ravi = { name: 'Ravi' };

assert.equal(asha.greet('Hello', '!'), 'Hello, Asha!'); // this is the object before the dot
assert.equal(asha.greet.call(ravi, 'Hi', '.'), 'Hi, Ravi.'); // arguments one by one
assert.equal(asha.greet.apply(ravi, ['Hi', '?']), 'Hi, Ravi?'); // arguments as an array
const greetRavi = asha.greet.bind(ravi, 'Welcome'); // to be called later
assert.equal(greetRavi('!'), 'Welcome, Ravi!');
assert.deepEqual(asha.laterNames(), ['Asha', 'Asha']);

const loose = asha.greet; // without the object, this is undefined in a module
assert.throws(() => loose('Hello', '!'), TypeError);
```

### Promises, async, await and the event loop

```javascript
import assert from 'node:assert/strict';

/** Returns a promise that is fulfilled with value after some milliseconds. */
const later = (value, milliseconds) => new Promise((resolve) => { setTimeout(resolve, milliseconds, value); });

/** Loads both parts at the same time and joins them. */
async function loadBoth() {
  const [first, second] = await Promise.all([later('a', 5), later('b', 1)]);
  return first + second; // an async function always returns a promise
}

/** Shows how errors in a promise are caught. */
async function loadSafely(task) {
  try {
    return await task();
  } catch (error) {
    return `failed: ${error.message}`;
  }
}

assert.equal(await loadBoth(), 'ab');
assert.equal(await loadSafely(async () => { throw new Error('no network'); }), 'failed: no network');

const order = [];
setTimeout(() => order.push('timer'), 0);
Promise.resolve().then(() => order.push('promise'));
order.push('normal code');
await later(null, 5);
assert.deepEqual(order, ['normal code', 'promise', 'timer']);
```

The order is always: finish the running code, then all waiting promise callbacks, then the next timer or event.

### Generators and iteration

```javascript
import assert from 'node:assert/strict';

/** Yields the Fibonacci numbers without end. */
function* fibonacci() {
  let [current, following] = [0, 1];
  while (true) {
    yield current; // pauses here until the next item is wanted
    [current, following] = [following, current + following];
  }
}

/** A range that works with for...of and the spread syntax. */
const range = (start, stop) => ({
  * [Symbol.iterator]() {
    for (let number = start; number < stop; number += 1) yield number;
  },
});

const small = [];
for (const number of fibonacci()) {
  if (number > 20) break;
  small.push(number);
}
assert.deepEqual(small, [0, 1, 1, 2, 3, 5, 8, 13]);
assert.deepEqual([...range(2, 5)], [2, 3, 4]);
```

## Pitfalls

- Passing `object.method` as a callback loses `this`. Pass `() => object.method()` or use `bind`.
- `await` inside `forEach` does not wait. Use a `for...of` loop or `Promise.all`.
- Awaiting independent tasks one after another is slow. Start them together with `Promise.all`.
- A promise without error handling ends a Node program when it fails.
- A long calculation blocks everything else, including clicks and timers.

## Notes

- `Promise.allSettled` waits for all results, including failures, and `Promise.race` for the first one.
- For heavy calculations, use Web Workers in the browser or worker threads in Node.
- Function declarations can be called above the line where they are written. Functions stored in a `const` cannot.
