---
slug: binary-search
kind: concept
title: Binary search
summary: Halves a sorted range at every step to find a value or a boundary in O(log n).
type: algorithm
aliases: [lower bound, upper bound, binary search on the answer]
complexity:
  best: {time: "O(1)", space: "O(1)"}
  average: {time: "O(log n)", space: "O(1)"}
  worst: {time: "O(log n)", space: "O(1)"}
prerequisites: [arrays, divide-and-conquer]
related: [linear-search, two-pointers, binary-search-tree]
tags: [binary-search, searching, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You open a dictionary in the middle. If your word comes earlier, you ignore the right half completely. Each look removes half of what is left, so a million entries need about 20 looks.

## How it works

Keep a range `low..high` that must contain the target if it exists. Compare the middle with the target:

- equal: found
- middle too small: `low = middle + 1`
- middle too large: `high = middle - 1`

Stop when `low > high`. Searching for 23 in `[2, 5, 8, 12, 16, 23, 38, 56, 72, 91]`:

| low | high | middle | value | Decision |
| --- | --- | --- | --- | --- |
| 0 | 9 | 4 | 16 | too small, go right |
| 5 | 9 | 7 | 56 | too large, go left |
| 5 | 6 | 5 | 23 | found at index 5 |

**The more useful form: find a boundary.** Suppose a condition is false for a while and then true for ever: `F F F T T T`. Binary search finds the first T. Lower bound (first value >= target) and upper bound (first value > target) are both this search, with different conditions.

Use a half-open range `[low, high)`:

- everything before `low` is known to be false
- everything from `high` on is known to be true
- when `low == high`, that is the first true position

**Binary search on the answer.** The array can be imaginary. If you can check whether a guess x works, and larger x keeps working once some x works, search over x itself. Example: the smallest ship capacity that delivers all packages in D days.

## Operations and complexity

| Operation | Time |
| --- | --- |
| search, lower bound, upper bound | O(log n) |
| count occurrences (upper minus lower bound) | O(log n) |
| search on the answer | O(cost of one check * log(range)) |

The worst case makes floor(log2 n) + 1 middle probes: 4 for n = 10. This is optimal for comparisons, because a decision tree with at least n possible outcomes has depth at least log2(n). Recursion would add O(log n) stack space.

## Implementation

```python
"""Binary search for a value, for a boundary, and on the answer."""


def binary_search(values, target):
    """Return an index of target in sorted values, or -1 if absent."""
    low, high = 0, len(values) - 1
    while low <= high:
        middle = low + (high - low) // 2
        if values[middle] == target:
            return middle
        if values[middle] < target:
            low = middle + 1
        else:
            high = middle - 1
    return -1


def first_true(low, high, condition):
    """Return the first position in [low, high) where condition holds, else high.

    The condition must be false up to some point and true from there on.
    """
    while low < high:
        middle = low + (high - low) // 2
        if condition(middle):
            high = middle
        else:
            low = middle + 1
    return low


def lower_bound(values, target):
    """Return the index of the first value >= target."""
    return first_true(0, len(values), lambda index: values[index] >= target)


def upper_bound(values, target):
    """Return the index of the first value > target."""
    return first_true(0, len(values), lambda index: values[index] > target)


def days_needed(weights, capacity):
    """Return the days to ship weights in order with this daily capacity."""
    days, load = 1, 0
    for weight in weights:
        if load + weight > capacity:
            days, load = days + 1, 0
        load += weight
    return days


def smallest_capacity(weights, day_limit):
    """Return the smallest daily capacity that ships everything within day_limit."""
    return first_true(max(weights), sum(weights), lambda capacity: days_needed(weights, capacity) <= day_limit)


numbers = [2, 5, 8, 12, 16, 23, 38, 56, 72, 91]
assert binary_search(numbers, 23) == 5 and binary_search(numbers, 24) == -1
repeated = [1, 2, 2, 2, 3]
assert lower_bound(repeated, 2) == 1 and upper_bound(repeated, 2) == 4
assert upper_bound(repeated, 2) - lower_bound(repeated, 2) == 3  # occurrences
assert lower_bound(repeated, 9) == 5
assert smallest_capacity([1, 2, 3, 4, 5, 6, 7, 8, 9, 10], 5) == 15
```

In real Python code, use `bisect.bisect_left` and `bisect.bisect_right`.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>

/* Returns the index of the first item >= target in sorted values, or count. */
size_t lower_bound(const int *values, size_t count, int target) {
    size_t low = 0, high = count;
    while (low < high) {
        size_t middle = low + (high - low) / 2; /* low + high could overflow */
        if (values[middle] < target) low = middle + 1;
        else high = middle;
    }
    return low;
}

/* Returns an index of target in sorted values, or -1. */
long binary_search(const int *values, size_t count, int target) {
    size_t index = lower_bound(values, count, target);
    return index < count && values[index] == target ? (long)index : -1;
}

int main(void) {
    int values[] = {1, 2, 2, 2, 3, 8};
    assert(lower_bound(values, 6, 2) == 1 && lower_bound(values, 6, 3) == 4 && lower_bound(values, 6, 9) == 6);
    assert(binary_search(values, 6, 8) == 5 && binary_search(values, 6, 4) == -1);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Returns the first position in [low, high) where condition is true, else high.
template <typename Condition>
long long first_true(long long low, long long high, Condition condition) {
    while (low < high) {
        long long middle = low + (high - low) / 2;
        if (condition(middle)) high = middle;
        else low = middle + 1;
    }
    return low;
}

int main() {
    std::vector<int> values{1, 2, 2, 2, 3, 8};
    auto lower = first_true(0, values.size(), [&](auto index) { return values[index] >= 2; });
    auto upper = first_true(0, values.size(), [&](auto index) { return values[index] > 2; });
    assert(lower == 1 && upper == 4);
    assert(std::lower_bound(values.begin(), values.end(), 2) - values.begin() == lower);
    // Binary search on the answer: the smallest x with x * x >= 1000.
    assert(first_true(0, 1000, [](auto x) { return x * x >= 1000; }) == 32);
}
```

### C# (.NET)

```csharp
using static Algorithms;

int[] values = [1, 2, 2, 2, 3, 8];
Check(FirstTrue(0, 6, index => values[index] >= 2) == 1);
Check(FirstTrue(0, 6, index => values[index] > 2) == 4);
Check(BinarySearch(values, 8) == 5 && BinarySearch(values, 4) == -1);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the first position in [low, high) where condition is true, else high.
    public static int FirstTrue(int low, int high, Func<int, bool> condition)
    {
        while (low < high)
        {
            var middle = low + (high - low) / 2;
            if (condition(middle)) high = middle;
            else low = middle + 1;
        }
        return low;
    }

    // Returns an index of target in sorted values, or -1.
    public static int BinarySearch(int[] values, int target)
    {
        var index = FirstTrue(0, values.Length, place => values[place] >= target);
        return index < values.Length && values[index] == target ? index : -1;
    }
}
```

### Go

```go
package main

import "slices"

// firstTrue returns the first position in [low, high) where condition is true, else high.
func firstTrue(low, high int, condition func(int) bool) int {
	for low < high {
		middle := low + (high-low)/2
		if condition(middle) {
			high = middle
		} else {
			low = middle + 1
		}
	}
	return low
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	values := []int{1, 2, 2, 2, 3, 8}
	lower := firstTrue(0, len(values), func(index int) bool { return values[index] >= 2 })
	upper := firstTrue(0, len(values), func(index int) bool { return values[index] > 2 })
	check(lower == 1 && upper == 4)
	library, found := slices.BinarySearch(values, 2)
	check(library == lower && found)
}
```

### Java

```java
public class Main {
    /** Returns the index of the first item >= target in sorted values, or the length. */
    static int lowerBound(int[] values, int target) {
        int low = 0;
        int high = values.length;
        while (low < high) {
            int middle = low + (high - low) / 2; // low + high could overflow
            if (values[middle] < target) low = middle + 1;
            else high = middle;
        }
        return low;
    }

    /** Returns an index of target in sorted values, or -1. */
    static int binarySearch(int[] values, int target) {
        int index = lowerBound(values, target);
        return index < values.length && values[index] == target ? index : -1;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[] values = {1, 2, 2, 2, 3, 8};
        check(lowerBound(values, 2) == 1 && lowerBound(values, 3) == 4 && lowerBound(values, 9) == 6);
        check(binarySearch(values, 8) == 5 && binarySearch(values, 4) == -1);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the first position in [low, high) where condition is true, else high. */
function firstTrue(low, high, condition) {
  while (low < high) {
    const middle = low + Math.floor((high - low) / 2);
    if (condition(middle)) high = middle;
    else low = middle + 1;
  }
  return low;
}

/** Returns an index of target in sorted values, or -1. */
function binarySearch(values, target) {
  const index = firstTrue(0, values.length, (place) => values[place] >= target);
  return values[index] === target ? index : -1;
}

const values = [1, 2, 2, 2, 3, 8];
assert.equal(firstTrue(0, 6, (index) => values[index] >= 2), 1);
assert.equal(firstTrue(0, 6, (index) => values[index] > 2), 4);
assert.equal(binarySearch(values, 8), 5);
assert.equal(binarySearch(values, 4), -1);
```

### Rust

```rust
/// Returns the first position in [low, high) where condition is true, else high.
fn first_true(mut low: usize, mut high: usize, condition: impl Fn(usize) -> bool) -> usize {
    while low < high {
        let middle = low + (high - low) / 2;
        if condition(middle) {
            high = middle;
        } else {
            low = middle + 1;
        }
    }
    low
}

fn main() {
    let values = [1, 2, 2, 2, 3, 8];
    let lower = first_true(0, values.len(), |index| values[index] >= 2);
    let upper = first_true(0, values.len(), |index| values[index] > 2);
    assert_eq!((lower, upper), (1, 4));
    assert_eq!(values.partition_point(|&value| value < 2), lower); // the library version
    assert_eq!(values.binary_search(&8), Ok(5));
}
```

## Variants

- **Rotated sorted array**: at least one half is always sorted. Check whether the target lies in that half.
- **Exponential search**: double the bound until it passes the target, then binary search. Good for unknown or infinite length.
- **Interpolation search**: guesses the position from the value. O(log log n) on evenly spread data, O(n) at worst.
- **Real numbers**: repeat a fixed number of times, such as 100, instead of comparing for equality.
- **Ternary search**: finds the peak of a function that rises and then falls.

## When to use / signals in a problem

- Sorted input, or a required time of O(log n).
- "Minimise the maximum", "maximise the minimum", or "smallest x such that".
- A yes/no check that changes from no to yes only once.

## Pitfalls

- Infinite loops: with `low < high` and `low = middle`, the middle must round up.
- Mixing styles. A closed range uses `low <= high` and `middle - 1`; a half-open range uses `low < high` and `high = middle`.
- `(low + high) / 2` can overflow fixed-size integers in C, C++ and Java. `low + (high - low) / 2` does not.
- With duplicates, the plain version returns any match, not the first.
- Unsorted input gives wrong answers without any error.
- On a linked list, reaching the middle is O(n), so the advantage is lost.

## Notes

To prove a version correct, state what is known about everything outside the range, check that each branch keeps it true, and check that the range always gets smaller.
