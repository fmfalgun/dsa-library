---
slug: rust-basics
kind: concept
title: "Rust basics"
summary: "Variables, ownership, borrowing, conditions, loops, strings, vectors, Option and Result in Rust."
type: language
aliases: []
prerequisites: []
related: []
tags: [rust, language-basics]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Overview

Rust is compiled, as fast as C, and memory-safe without a garbage collector. The compiler checks three rules of **ownership**:

1. Every value has exactly one owner.
2. When the owner goes out of scope, the value is freed.
3. At any time there are either many read-only references (`&T`) or one changing reference (`&mut T`), never both.

Compared with C: there is no `free`, no null pointer and no use after free. The compiler refuses such programs. Run a project with `cargo run`, or compile one file with `rustc file.rs`.

## Syntax at a glance

| Task | Rust |
| --- | --- |
| Variable that never changes | `let count = 5;` |
| Variable that can change | `let mut count = 5;` |
| With a type | `let count: u64 = 5;` |
| Function | `fn add(a: i32, b: i32) -> i32 { a + b }` |
| Print | `println!("{name} has {count}");` |
| Print for debugging | `println!("{values:?}");` |
| Condition as a value | `let size = if x > 9 { "big" } else { "small" };` |
| Count from 0 to 4 | `for i in 0..5` |
| Include the end | `for i in 0..=5` |
| Loop over items | `for value in &values` |
| Endless loop with a result | `let x = loop { break 5; };` |
| Vector | `let mut values = vec![1, 2, 3];` |
| Text you own, and borrowed text | `String` and `&str` |
| Text to number | `text.parse::<i32>()` |

The last expression of a block, **without a semicolon**, is its value.

## Examples

### Ownership and borrowing

```rust
/// Borrows the text for reading; the caller keeps it.
fn count_vowels(text: &str) -> usize {
    text.chars().filter(|letter| "aeiou".contains(*letter)).count()
}

/// Borrows the vector for changing.
fn double_all(values: &mut Vec<i32>) {
    for value in values.iter_mut() {
        *value *= 2;
    }
}

/// Takes ownership: the caller cannot use the vector afterwards.
fn into_sum(values: Vec<i32>) -> i32 {
    values.iter().sum()
}

fn main() {
    let word = String::from("education");
    assert_eq!(count_vowels(&word), 5);

    let mut values = vec![1, 2, 3];
    double_all(&mut values);
    assert_eq!(values, [2, 4, 6]);

    let copy = values.clone(); // a real copy, always visible in the code
    assert_eq!(into_sum(values), 12);
    // println!("{values:?}"); would not compile: values was moved into the function
    assert_eq!(copy.len(), 3);

    let number = 5;
    let same = number; // small values such as integers are copied, not moved
    assert_eq!(number, same);
}
```

### Conditions, loops, strings and collections

```rust
use std::collections::HashMap;

/// Returns a word for the sign of number.
fn describe(number: i32) -> &'static str {
    match number {
        0 => "zero",
        1.. => "positive",
        _ => "negative",
    }
}

/// Counts how often each word occurs.
fn count_words(text: &str) -> HashMap<&str, u32> {
    let mut counts = HashMap::new();
    for word in text.split_whitespace() {
        *counts.entry(word).or_insert(0) += 1;
    }
    counts
}

fn main() {
    assert_eq!([5, 0, -5].map(describe), ["positive", "zero", "negative"]);
    let counts = count_words("to be or not to be");
    assert_eq!((counts["to"], counts.get("maybe")), (2, None));

    let mut text = String::from("red");
    text.push_str("-green");
    assert_eq!(text.split('-').collect::<Vec<_>>(), ["red", "green"]);
    assert_eq!(format!("{text}: {:.2}", 2.0 / 3.0), "red-green: 0.67");

    let mut power = 1;
    let steps = loop {
        power *= 2;
        if power > 1000 {
            break power;
        }
    };
    assert_eq!(steps, 1024);
}
```

### Option and Result instead of null and exceptions

`Option<T>` is `Some(value)` or `None`. `Result<T, E>` is `Ok(value)` or `Err(error)`. The `?` operator returns early with the error.

```rust
/// Returns the age in text, or a message that explains the problem.
fn parse_age(text: &str) -> Result<u32, String> {
    let age: u32 = text.parse().map_err(|error| format!("not a number: {error}"))?;
    if age > 150 {
        return Err(format!("unlikely age: {age}"));
    }
    Ok(age)
}

/// Returns the first even number, if there is one.
fn first_even(values: &[i32]) -> Option<i32> {
    values.iter().copied().find(|value| value % 2 == 0)
}

fn main() {
    assert_eq!(parse_age("42"), Ok(42));
    assert_eq!(parse_age("900"), Err("unlikely age: 900".to_string()));
    assert!(parse_age("abc").is_err());

    match first_even(&[3, 8, 5]) {
        Some(value) => assert_eq!(value, 8),
        None => unreachable!("there is an even number"),
    }
    assert_eq!(first_even(&[1]).unwrap_or(-1), -1);
    if let Some(value) = first_even(&[2]) {
        assert_eq!(value, 2);
    }
}
```

## Pitfalls

- Using a value after it was moved does not compile. Pass a reference, or clone it.
- You cannot change a vector while a reference to one of its items is still in use.
- `text[0]` does not exist for strings, because characters have different sizes. Use `text.chars().next()`.
- `unwrap()` stops the program on `None` or `Err`. Use it only where failure is impossible.
- Overflow panics in debug builds and wraps around in release builds. Use `checked_add` or `wrapping_add` to decide yourself.
- Indexes must be `usize`, and subtracting below 0 is an overflow.

## Notes

- Function parameters should usually be `&str` and `&[T]`, not `&String` and `&Vec<T>`.
- Compiler messages are unusually helpful. `rustc --explain E0382` explains an error code.
- `cargo clippy` suggests better code, and `cargo test` runs functions marked `#[test]`.
