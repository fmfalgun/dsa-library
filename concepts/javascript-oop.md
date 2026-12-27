---
slug: javascript-oop
kind: concept
title: "Object-oriented JavaScript"
summary: "Classes, private fields, getters, inheritance, prototypes and mixins in JavaScript."
type: language
aliases: []
prerequisites: [javascript-basics]
related: []
tags: [javascript, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

JavaScript's objects inherit from other objects, called **prototypes**. The `class` syntax is a clearer way to write the same thing.

- **Encapsulation**: names starting with `#` are private, enforced by the language.
- **Inheritance**: `class Dog extends Animal`, with one parent at most.
- **Polymorphism**: any object with the right method works (duck typing).
- **Abstraction**: there are no interfaces or abstract classes. A parent method that throws an error is the usual replacement.

## Syntax at a glance

| Task | JavaScript |
| --- | --- |
| Constructor | `constructor(name) { this.name = name; }` |
| Private field | `#balance = 0;` in the class body |
| Computed property | `get area() { return ...; }` |
| Checked assignment | `set name(value) { ... }` |
| Belongs to the class | `static create() { ... }` |
| Call the parent's constructor | `super(name);` |
| Call the parent's method | `super.describe()` |
| Type test | `dog instanceof Animal` |
| Text form | `toString() { ... }` |
| Object without a class | `Object.create(prototype)` |

## Examples

### A class with private data

```javascript
import assert from 'node:assert/strict';

/** A bank account whose balance can never become negative. */
class Account {
  static #created = 0; // one variable for the whole class
  #balance;

  constructor(owner, balance = 0) {
    this.owner = owner;
    this.#balance = balance;
    Account.#created += 1;
  }

  /** Returns the balance; read like a property. */
  get balance() {
    return this.#balance;
  }

  /** Takes money out; throws if there is not enough. */
  withdraw(amount) {
    if (amount > this.#balance) throw new RangeError('not enough money');
    this.#balance -= amount;
  }

  /** Creates an account from text such as 'Asha:500'. */
  static fromText(text) {
    const [owner, balance] = text.split(':');
    return new Account(owner, Number(balance));
  }

  static get created() {
    return Account.#created;
  }
}

const account = Account.fromText('Asha:500');
account.withdraw(200);
assert.deepEqual([account.owner, account.balance, Account.created], ['Asha', 300, 1]);
assert.throws(() => account.withdraw(1000), RangeError);
assert.throws(() => { account.balance = 1e6; }, TypeError); // there is no setter
```

### Inheritance and polymorphism

```javascript
import assert from 'node:assert/strict';

/** The common part of all shapes. */
class Shape {
  /** Every child must provide its own version. */
  get area() {
    throw new Error(`${this.constructor.name} must define area`);
  }

  /** Shared code that relies on the child. */
  describe() {
    return `${this.constructor.name} with area ${this.area.toFixed(1)}`;
  }
}

class Rectangle extends Shape {
  constructor(width, height) {
    super(); // must come before the first use of this
    this.width = width;
    this.height = height;
  }

  get area() {
    return this.width * this.height;
  }
}

class Square extends Rectangle {
  constructor(side) {
    super(side, side);
  }

  describe() {
    return `${super.describe()} and equal sides`;
  }
}

const shapes = [new Rectangle(2, 5), new Square(3)];
assert.deepEqual(shapes.map((shape) => shape.describe()), [
  'Rectangle with area 10.0',
  'Square with area 9.0 and equal sides',
]);
assert.ok(shapes[1] instanceof Shape);
assert.throws(() => new Shape().area, /must define area/);
```

### What happens behind class: prototypes

If an object does not have a property, JavaScript looks in its prototype, then in the prototype of that one, and so on.

```javascript
import assert from 'node:assert/strict';

/** The old way to write a class: a function that is called with new. */
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function speak() {
  return `${this.name} makes a sound`;
};

const rex = new Animal('Rex');
assert.equal(rex.speak(), 'Rex makes a sound');
assert.equal(Object.getPrototypeOf(rex), Animal.prototype);
assert.ok(!Object.hasOwn(rex, 'speak')); // found in the prototype, shared by all animals

class Dog extends Animal {}
assert.equal(typeof Dog, 'function'); // a class is a function
assert.equal(new Dog('Bo').speak(), 'Bo makes a sound');

/** A mixin: adds an ability to any parent class. */
const Swimming = (Parent) => class extends Parent {
  /** Returns a sentence about swimming. */
  swim() {
    return `${this.name} swims`;
  }
};
class Duck extends Swimming(Animal) {}
assert.equal(new Duck('Donna').swim(), 'Donna swims');
```

## Pitfalls

- In a child class, `super(...)` must run before `this` is used.
- A class cannot be called without `new`, and unlike functions it cannot be used above its definition.
- Methods lose `this` when passed as callbacks. Use an arrow function or `bind`.
- A name with one underscore, such as `_balance`, is only a hint. Only `#balance` is really private.
- Adding methods to built-in prototypes, such as `Array.prototype`, can break other code.

## Notes

- `structuredClone(object)` makes a deep copy of plain data, but it loses the class of the object.
- Many programs need no classes: plain objects and functions with closures are often enough.
- `Object.freeze(object)` prevents changes to the object itself, but not to objects inside it.
