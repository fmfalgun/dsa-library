---
slug: rust-features
kind: concept
title: "Rust language features"
summary: "Enums with data, pattern matching, closures, iterators, generics, lifetimes, smart pointers and threads in Rust."
type: language
aliases: []
prerequisites: [rust-basics]
related: []
tags: [rust]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Rust combines low-level control with ideas from functional languages. Many of its abstractions, such as iterators and generics, are resolved while compiling and cost nothing at run time.

## Syntax at a glance

| Feature | Example |
| --- | --- |
| Enum with data | `enum Shape { Circle(f64), Square { side: f64 } }` |
| Take a value apart | `match shape { Shape::Circle(radius) => ..., ... }` |
| Match one case | `if let Some(x) = value { ... }` |
| Leave early if it does not match | `let Some(x) = value else { return };` |
| Closure | `move` before the parameters takes ownership |
| Iterator chain | `values.iter().map(...).filter(...).collect()` |
| Generic function | `fn largest<T: PartialOrd>(items: &[T]) -> &T` |
| Lifetime | `fn longer<'a>(x: &'a str, y: &'a str) -> &'a str` |
| Value on the heap | `Box::new(value)` |
| Shared owner | `Rc::new(value)`, or `Arc` between threads |
| Change through a shared owner | `RefCell`, or `Mutex` between threads |
| Macro | a name ending in `!`, such as `vec!` |

## Examples

### Enums and pattern matching

```rust
/// An expression such as (2 + 3) * 4. Box gives the recursive type a known size.
enum Expression {
    Number(i64),
    Add(Box<Expression>, Box<Expression>),
    Multiply(Box<Expression>, Box<Expression>),
}

use Expression::{Add, Multiply, Number};

/// Computes the value; the compiler checks that every case is handled.
fn evaluate(expression: &Expression) -> i64 {
    match expression {
        Number(value) => *value,
        Add(left, right) => evaluate(left) + evaluate(right),
        Multiply(left, right) => evaluate(left) * evaluate(right),
    }
}

/// Describes a list by its shape.
fn describe(values: &[i32]) -> String {
    match values {
        [] => "empty".to_string(),
        [only] => format!("just {only}"),
        [first, .., last] if first == last => format!("starts and ends with {first}"),
        [first, rest @ ..] => format!("{first} and {} more", rest.len()),
    }
}

fn main() {
    let sum = Add(Box::new(Number(2)), Box::new(Number(3)));
    assert_eq!(evaluate(&Multiply(Box::new(sum), Box::new(Number(4)))), 20);
    assert_eq!(describe(&[]), "empty");
    assert_eq!(describe(&[7]), "just 7");
    assert_eq!(describe(&[1, 5, 1]), "starts and ends with 1");
    assert_eq!(describe(&[1, 2, 3]), "1 and 2 more");
}
```

### Closures, iterators and your own iterator

```rust
/// Produces the Fibonacci numbers without end.
struct Fibonacci {
    current: u64,
    following: u64,
}

impl Iterator for Fibonacci {
    type Item = u64;

    /// Returns the next number; all other iterator methods build on this one.
    fn next(&mut self) -> Option<u64> {
        let result = self.current;
        (self.current, self.following) = (self.following, self.current + self.following);
        Some(result)
    }
}

/// Returns a closure that remembers how often it was called.
fn make_counter() -> impl FnMut() -> u32 {
    let mut count = 0;
    move || {
        count += 1;
        count
    }
}

fn main() {
    let small: Vec<u64> = Fibonacci { current: 0, following: 1 }.take_while(|&number| number < 20).collect();
    assert_eq!(small, [0, 1, 1, 2, 3, 5, 8, 13]);

    let words = ["heap", "tree", "map"];
    let lengths: Vec<(usize, &str)> = words.iter().map(|word| (word.len(), *word)).collect();
    assert_eq!(lengths.iter().max(), Some(&(4, "tree")));
    let total: i32 = (1..=6).filter(|number| number % 2 == 0).map(|number| number * number).sum();
    assert_eq!(total, 56);

    let mut next = make_counter();
    next();
    assert_eq!(next(), 2);
}
```

### Generics, lifetimes, shared ownership and threads

```rust
use std::cell::RefCell;
use std::rc::Rc;
use std::sync::{mpsc, Arc, Mutex};
use std::thread;

/// Returns the largest item of a non-empty slice of any comparable type.
fn largest<T: PartialOrd>(items: &[T]) -> &T {
    let mut best = &items[0];
    for item in items {
        if item > best {
            best = item;
        }
    }
    best
}

/// 'a says: the result lives only as long as both inputs do.
fn longer<'a>(first: &'a str, second: &'a str) -> &'a str {
    if second.len() > first.len() { second } else { first }
}

/// Counts with several threads; the mutex lets only one of them in at a time.
fn count_in_threads(thread_count: u32) -> u32 {
    let total = Arc::new(Mutex::new(0));
    let workers: Vec<_> = (0..thread_count)
        .map(|_| {
            let total = Arc::clone(&total);
            thread::spawn(move || {
                for _ in 0..1000 {
                    *total.lock().expect("no thread panicked") += 1;
                }
            })
        })
        .collect();
    for worker in workers {
        worker.join().expect("no thread panicked");
    }
    let result = *total.lock().expect("no thread panicked");
    result
}

fn main() {
    assert_eq!((largest(&[3, 9, 4]), largest(&["heap", "tree"])), (&9, &"tree"));
    assert_eq!(longer("graph", "map"), "graph");

    let shared = Rc::new(RefCell::new(vec![1]));
    let other = Rc::clone(&shared); // a second owner of the same vector
    other.borrow_mut().push(2);
    assert_eq!((shared.borrow().len(), Rc::strong_count(&shared)), (2, 2));

    assert_eq!(count_in_threads(4), 4000);
    let (sender, receiver) = mpsc::channel();
    thread::spawn(move || (1..=3).for_each(|number| sender.send(number).expect("the receiver exists")));
    assert_eq!(receiver.iter().sum::<i32>(), 6);
}
```

## Pitfalls

- Iterators are lazy. Without `collect`, `sum` or a loop, nothing happens.
- `iter()` lends the items, `iter_mut()` lends them for changing, and `into_iter()` consumes the collection.
- `RefCell` moves the borrowing check to run time: borrowing twice for changing panics.
- Two `Rc` values that point at each other are never freed. Use `Weak` for one direction.
- A lifetime never extends how long a value lives. It only describes it.

## Notes

- `Rc` cannot be sent to another thread, and the compiler enforces this. Data races do not compile in safe Rust.
- `unsafe` blocks allow raw pointers, mostly for calling C code. Keep them small.
- `#[derive(Debug, Clone, PartialEq)]` writes common code for a type.
