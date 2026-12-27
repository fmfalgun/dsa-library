---
slug: linear-search
kind: concept
title: Linear search
summary: Checks each element in turn until the target is found or the input ends; works on unsorted data in O(n).
type: algorithm
aliases: [sequential search]
complexity:
  best: {time: "O(1)", space: "O(1)"}
  average: {time: "O(n)", space: "O(1)"}
  worst: {time: "O(n)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
tags: [searching, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You look for a key in a messy drawer by picking up one thing at a time. Without any order to guide you, nothing can be skipped.

## How it works

Start at the first element. Compare it with the target. Stop if they are equal, otherwise move to the next. If the input ends, the target is absent.

Searching for 7 in `[4, 9, 7, 1]` compares 4, 9 and 7, then returns index 2. Searching for 5 compares all four and reports absence.

**Invariant**: before checking index i, the target is not in positions 0 to i - 1. When the loop ends without a match, the target is nowhere.

## Operations and complexity

| Case | Comparisons |
| --- | --- |
| best: target is first | 1 |
| worst: target is last or absent | n |
| average, if present and equally likely anywhere | (n + 1) / 2 |

Extra space is O(1). On unsorted data no algorithm can do better than n comparisons in the worst case, because an unread cell might hold the target.

## Implementation

```python
"""Linear search, returning an index or the first item matching a condition."""


def linear_search(values, target):
    """Return the index of the first value equal to target, or -1 if absent."""
    for index, value in enumerate(values):
        if value == target:
            return index
    return -1


def find_first(values, matches):
    """Return the first value for which matches(value) is true, or None."""
    return next((value for value in values if matches(value)), None)


assert linear_search([4, 9, 7, 1], 7) == 2
assert linear_search([4, 9, 7, 1], 5) == -1
assert linear_search([], 5) == -1
assert find_first([3, 8, 12], lambda value: value > 5) == 8
```

Python's `x in values` and `values.index(x)` are linear searches.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>

/* Returns the index of the first item equal to target, or -1. */
long linear_search(const int *values, size_t count, int target) {
    for (size_t index = 0; index < count; index++)
        if (values[index] == target) return (long)index;
    return -1;
}

int main(void) {
    int values[] = {4, 9, 7, 1};
    assert(linear_search(values, 4, 7) == 2);
    assert(linear_search(values, 4, 5) == -1 && linear_search(values, 0, 4) == -1);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <optional>
#include <vector>

/// Returns the index of the first item equal to target, or nothing.
std::optional<std::size_t> linear_search(const std::vector<int>& values, int target) {
    for (std::size_t index = 0; index < values.size(); ++index)
        if (values[index] == target) return index;
    return std::nullopt;  // the library version is std::find
}

int main() {
    assert(linear_search({4, 9, 7, 1}, 7) == 2);
    assert(!linear_search({4, 9, 7, 1}, 5) && !linear_search({}, 4));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(LinearSearch([4, 9, 7, 1], 7) == 2);
Check(LinearSearch([4, 9, 7, 1], 5) == -1 && LinearSearch([], 4) == -1);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the index of the first item equal to target, or -1, like Array.IndexOf.
    public static int LinearSearch<T>(IReadOnlyList<T> values, T target)
    {
        for (var index = 0; index < values.Count; index++)
            if (EqualityComparer<T>.Default.Equals(values[index], target)) return index;
        return -1;
    }
}
```

### Go

```go
package main

// linearSearch returns the index of the first item equal to target, or -1, like slices.Index.
func linearSearch[T comparable](values []T, target T) int {
	for index, value := range values {
		if value == target {
			return index
		}
	}
	return -1
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(linearSearch([]int{4, 9, 7, 1}, 7) == 2)
	check(linearSearch([]int{4, 9, 7, 1}, 5) == -1 && linearSearch(nil, 4) == -1)
}
```

### Java

```java
public class Main {
    /** Returns the index of the first item equal to target, or -1. */
    static int linearSearch(int[] values, int target) {
        for (int index = 0; index < values.length; index++) {
            if (values[index] == target) return index;
        }
        return -1;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(linearSearch(new int[] {4, 9, 7, 1}, 7) == 2);
        check(linearSearch(new int[] {4, 9, 7, 1}, 5) == -1 && linearSearch(new int[0], 4) == -1);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the index of the first item equal to target, or -1, like Array.indexOf. */
function linearSearch(values, target) {
  for (const [index, value] of values.entries()) {
    if (value === target) return index;
  }
  return -1;
}

assert.equal(linearSearch([4, 9, 7, 1], 7), 2);
assert.equal(linearSearch([4, 9, 7, 1], 5), -1);
assert.equal(linearSearch([], 4), -1);
```

### Rust

```rust
/// Returns the index of the first item equal to target, or None.
fn linear_search<T: PartialEq>(values: &[T], target: &T) -> Option<usize> {
    for (index, value) in values.iter().enumerate() {
        if value == target {
            return Some(index);
        }
    }
    None // the library version is iter().position(...)
}

fn main() {
    assert_eq!(linear_search(&[4, 9, 7, 1], &7), Some(2));
    assert_eq!(linear_search(&[4, 9, 7, 1], &5), None);
}
```

## Variants

- **Sentinel search**: put the target in an extra slot at the end, so the loop needs no bounds check.
- **Early exit on sorted data**: stop as soon as a value is larger than the target.
- **Move to front**: move found items to the start, so popular items are found sooner.
- **Search from the end**: finds the last match first.

## When to use / signals in a problem

- Small or unsorted input, searched once or a few times.
- Data that can only be read in order: linked lists, files, streams.
- For many searches, sort once and use binary-search, or build a hash-table.

## Pitfalls

- A linear search inside a loop gives O(n^2) without looking like it. This is the most common hidden cost of `in` on a Python list.
- Returning "not found" inside the loop, after checking only the first element.
- Treating index 0 as false: in Python, write `if index != -1`, not `if index`.

## Notes

If the target is present with probability p, and equally likely at each position, the average number of comparisons is p(n + 1)/2 + (1 - p)n.
