---
slug: rust-oop
kind: concept
title: "Object-oriented style in Rust"
summary: "Structs, methods, traits, trait objects, operator overloading and composition: Rust without inheritance."
type: language
aliases: []
prerequisites: [rust-basics]
related: []
tags: [rust, oop]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Rust has objects with private data and methods, but no classes and no inheritance.

| Idea | In Rust |
| --- | --- |
| Class | `struct` or `enum` plus an `impl` block |
| Constructor | an ordinary function, by habit named `new` |
| Private | the default; `pub` makes it visible outside the module |
| Interface | `trait`, which may contain finished methods |
| Inheritance | composition, plus default methods in traits |
| Polymorphism at compile time | generics: `fn show(shape: &impl Shape)` |
| Polymorphism at run time | trait objects: `Box<dyn Shape>` |
| Destructor | the trait `Drop` |

## Syntax at a glance

| Task | Rust |
| --- | --- |
| Method that reads | `fn area(&self) -> f64` |
| Method that changes | `fn grow(&mut self)` |
| Method that uses up the object | `fn finish(self)` |
| Function without an object | `fn new() -> Self`, called with `Account::new()` |
| Implement a trait | `impl Shape for Square { ... }` |
| List of mixed types | `Vec<Box<dyn Shape>>` |
| Generated code | `#[derive(Debug, Clone, PartialEq)]` |

## Examples

### Encapsulation with a module

Privacy works per module. Code outside `bank` cannot touch the balance.

```rust
mod bank {
    /// A bank account whose balance can never become negative.
    #[derive(Debug)]
    pub struct Account {
        pub owner: String,
        balance: u32, // private to this module
    }

    impl Account {
        /// Opens an account.
        pub fn new(owner: &str, balance: u32) -> Self {
            Account { owner: owner.to_string(), balance }
        }

        /// Takes money out, or explains why that is impossible.
        pub fn withdraw(&mut self, amount: u32) -> Result<(), String> {
            self.balance = self.balance.checked_sub(amount).ok_or("not enough money")?;
            Ok(())
        }

        /// Returns the current balance.
        pub fn balance(&self) -> u32 {
            self.balance
        }
    }
}

fn main() {
    let mut account = bank::Account::new("Asha", 500);
    assert_eq!(account.withdraw(200), Ok(()));
    assert_eq!(account.withdraw(1000), Err("not enough money".to_string()));
    assert_eq!((account.owner.as_str(), account.balance()), ("Asha", 300));
}
```

### Traits and polymorphism

```rust
/// What every shape can do.
trait Shape {
    /// Returns the area; every type must provide it.
    fn area(&self) -> f64;

    /// Returns the name; types may replace this version.
    fn name(&self) -> String {
        "shape".to_string()
    }

    /// Shared code that relies on the methods above.
    fn describe(&self) -> String {
        format!("{} with area {}", self.name(), self.area())
    }
}

struct Square {
    side: f64,
}

struct Triangle {
    base: f64,
    height: f64,
}

impl Shape for Square {
    fn area(&self) -> f64 {
        self.side * self.side
    }

    fn name(&self) -> String {
        "square".to_string()
    }
}

impl Shape for Triangle {
    fn area(&self) -> f64 {
        self.base * self.height / 2.0
    }
}

/// Chosen while compiling: one fast version for each type.
fn double_area(shape: &impl Shape) -> f64 {
    2.0 * shape.area()
}

/// Chosen at run time: the list may mix types.
fn total_area(shapes: &[Box<dyn Shape>]) -> f64 {
    shapes.iter().map(|shape| shape.area()).sum()
}

fn main() {
    assert_eq!(double_area(&Square { side: 3.0 }), 18.0);
    let shapes: Vec<Box<dyn Shape>> =
        vec![Box::new(Square { side: 3.0 }), Box::new(Triangle { base: 4.0, height: 5.0 })];
    assert_eq!(total_area(&shapes), 19.0);
    assert_eq!(shapes[0].describe(), "square with area 9");
    assert_eq!(shapes[1].describe(), "shape with area 10");
}
```

### Operators, printing and destructors

```rust
use std::cell::RefCell;
use std::fmt;
use std::ops::Add;

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash, Default)]
struct Point {
    x: i32,
    y: i32,
}

impl Add for Point {
    type Output = Point;

    /// Returns the sum for the operator +.
    fn add(self, other: Point) -> Point {
        Point { x: self.x + other.x, y: self.y + other.y }
    }
}

impl fmt::Display for Point {
    /// Writes the point in the form used by {}.
    fn fmt(&self, formatter: &mut fmt::Formatter) -> fmt::Result {
        write!(formatter, "({}, {})", self.x, self.y)
    }
}

/// Writes to a log when it is freed.
struct Guard<'a> {
    log: &'a RefCell<Vec<String>>,
}

impl Drop for Guard<'_> {
    /// Runs automatically at the end of the scope.
    fn drop(&mut self) {
        self.log.borrow_mut().push("released".to_string());
    }
}

fn main() {
    let sum = Point { x: 1, y: 2 } + Point { x: 3, y: 4 };
    assert_eq!(sum, Point { x: 4, y: 6 });
    assert_eq!((sum.to_string(), Point::default().x), ("(4, 6)".to_string(), 0));
    assert!(Point { x: 1, y: 9 } < Point { x: 2, y: 0 });

    let log = RefCell::new(Vec::new());
    {
        let _guard = Guard { log: &log };
        log.borrow_mut().push("working".to_string());
    }
    assert_eq!(log.into_inner(), ["working", "released"]);
}
```

## Pitfalls

- A trait's methods can be called only where the trait is imported with `use`.
- You can implement a trait only if the trait or the type belongs to your own crate.
- Traits whose methods are generic or return `Self` cannot be used as `dyn Trait`.
- `let _ = Guard { ... };` frees the guard at once, while `let _guard = ...` keeps it until the end of the scope.

## Notes

- If all variants are known, an `enum` with `match` is often simpler and faster than `dyn Trait`.
- `impl From<A> for B` provides the conversion `B::from(a)` and also `a.into()`.
- The newtype pattern, such as `struct Metres(f64);`, stops you from mixing up units.
