---
slug: quickselect
kind: concept
title: Quickselect
summary: Finds the k-th smallest item by partitioning like quick sort but following only one side; O(n) on average.
type: algorithm
aliases: [selection algorithm, hoare's selection algorithm]
complexity:
  best: {time: "O(n)", space: "O(1)"}
  average: {time: "O(n)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [quick-sort]
related: [heap]
tags: [searching, divide-and-conquer]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To find the 10th tallest person, you do not need everyone in order. Pick someone and split the group into shorter and taller. Counting one side tells you which group holds the answer, and you can send the other group home.

## How it works

1. Partition around a pivot. The pivot lands at its final sorted position p.
2. If p is the position you want, return it.
3. Otherwise continue only in the side that contains the position.

Finding the 3rd smallest of `[7, 2, 9, 4, 5]` means sorted position 2 (0-based). With pivot 5 the array becomes `[2, 4, 5, 7, 9]` and the pivot is at position 2, so the answer is 5.

## Operations and complexity

With good pivots the ranges shrink by a constant factor: n + n/2 + n/4 + ... < 2n, so O(n). With the worst pivots they shrink by one each time: O(n^2).

| Method for the k-th smallest | Time | Extra space | Note |
| --- | --- | --- | --- |
| sort, then index | O(n log n) | depends on the sort | simplest |
| heap of size k | O(n log k) | O(k) | works on a stream |
| quickselect | O(n) average | O(1) | changes the array order |
| median of medians | O(n) worst case | O(log n) | slower in practice |

## Implementation

```python
"""Quickselect with a random pivot."""

import random


def partition(values, low, high):
    """Partition values[low..high] around a random pivot; return the pivot's position."""
    chosen = random.randint(low, high)
    values[chosen], values[high] = values[high], values[chosen]
    boundary = low
    for index in range(low, high):
        if values[index] < values[high]:
            values[index], values[boundary] = values[boundary], values[index]
            boundary += 1
    values[boundary], values[high] = values[high], values[boundary]
    return boundary


def kth_smallest(values, rank):
    """Return the rank-th smallest value (rank 1 is the minimum) without changing values."""
    if not 1 <= rank <= len(values):
        raise ValueError("rank must be between 1 and the number of values")
    remaining = list(values)
    low, high, target = 0, len(remaining) - 1, rank - 1
    while True:
        position = partition(remaining, low, high)
        if position == target:
            return remaining[position]
        if position < target:
            low = position + 1
        else:
            high = position - 1


numbers = [7, 2, 9, 4, 5]
assert [kth_smallest(numbers, rank) for rank in range(1, 6)] == [2, 4, 5, 7, 9]
assert kth_smallest([3, 1, 3, 3], 2) == 3
```

The copy costs O(n) space. Work directly on the input if changing it is allowed.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>

/* Swaps two items. */
static void swap(int *first, int *second) {
    int saved = *first;
    *first = *second;
    *second = saved;
}

/* Returns the item that sorting would put at position target; reorders values. */
int quickselect(int *values, size_t count, size_t target) {
    size_t low = 0, high = count - 1;
    for (;;) {
        swap(&values[low + (high - low) / 2], &values[high]); /* the pivot waits at the end */
        size_t boundary = low;
        for (size_t index = low; index < high; index++)
            if (values[index] < values[high]) swap(&values[index], &values[boundary++]);
        swap(&values[boundary], &values[high]);
        if (boundary == target) return values[boundary];
        if (boundary < target) low = boundary + 1;
        else high = boundary - 1;
    }
}

int main(void) {
    int expected[] = {2, 4, 5, 7, 9};
    for (size_t target = 0; target < 5; target++) {
        int values[] = {7, 2, 9, 4, 5};
        assert(quickselect(values, 5, target) == expected[target]);
    }
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Returns the item that sorting would put at position target.
int quickselect(std::vector<int> values, std::size_t target) {
    std::size_t low = 0, high = values.size() - 1;
    while (true) {
        std::swap(values[low + (high - low) / 2], values[high]);  // the pivot waits at the end
        std::size_t boundary = low;
        for (std::size_t index = low; index < high; ++index)
            if (values[index] < values[high]) std::swap(values[index], values[boundary++]);
        std::swap(values[boundary], values[high]);
        if (boundary == target) return values[boundary];
        if (boundary < target) low = boundary + 1;
        else high = boundary - 1;
    }
}

int main() {
    std::vector<int> values{7, 2, 9, 4, 5}, sorted{2, 4, 5, 7, 9};
    for (std::size_t target = 0; target < 5; ++target) assert(quickselect(values, target) == sorted[target]);
    // In real code, use std::nth_element.
}
```

### C# (.NET)

```csharp
using static Algorithms;

int[] sorted = [2, 4, 5, 7, 9];
for (var target = 0; target < 5; target++) Check(Quickselect([7, 2, 9, 4, 5], target) == sorted[target]);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the item that sorting would put at position target; reorders values.
    public static int Quickselect(int[] values, int target)
    {
        int low = 0, high = values.Length - 1;
        while (true)
        {
            Swap(values, Random.Shared.Next(low, high + 1), high); // the pivot waits at the end
            var boundary = low;
            for (var index = low; index < high; index++)
                if (values[index] < values[high]) Swap(values, index, boundary++);
            Swap(values, boundary, high);
            if (boundary == target) return values[boundary];
            if (boundary < target) low = boundary + 1;
            else high = boundary - 1;
        }
    }

    // Exchanges two items.
    private static void Swap(int[] values, int first, int second) =>
        (values[first], values[second]) = (values[second], values[first]);
}
```

### Go

```go
package main

// quickselect returns the item that sorting would put at position target; it reorders values.
func quickselect(values []int, target int) int {
	low, high := 0, len(values)-1
	for {
		middle := low + (high-low)/2
		values[middle], values[high] = values[high], values[middle] // the pivot waits at the end
		boundary := low
		for index := low; index < high; index++ {
			if values[index] < values[high] {
				values[index], values[boundary] = values[boundary], values[index]
				boundary++
			}
		}
		values[boundary], values[high] = values[high], values[boundary]
		switch {
		case boundary == target:
			return values[boundary]
		case boundary < target:
			low = boundary + 1
		default:
			high = boundary - 1
		}
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	for target, expected := range []int{2, 4, 5, 7, 9} {
		check(quickselect([]int{7, 2, 9, 4, 5}, target) == expected)
	}
}
```

### Java

```java
public class Main {
    /** Returns the item that sorting would put at position target; reorders values. */
    static int quickselect(int[] values, int target) {
        int low = 0;
        int high = values.length - 1;
        while (true) {
            swap(values, low + (high - low) / 2, high); // the pivot waits at the end
            int boundary = low;
            for (int index = low; index < high; index++) {
                if (values[index] < values[high]) swap(values, index, boundary++);
            }
            swap(values, boundary, high);
            if (boundary == target) return values[boundary];
            if (boundary < target) low = boundary + 1;
            else high = boundary - 1;
        }
    }

    /** Exchanges two items. */
    private static void swap(int[] values, int first, int second) {
        int saved = values[first];
        values[first] = values[second];
        values[second] = saved;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[] sorted = {2, 4, 5, 7, 9};
        for (int target = 0; target < 5; target++) {
            check(quickselect(new int[] {7, 2, 9, 4, 5}, target) == sorted[target]);
        }
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the item that sorting would put at position target; works on a copy. */
function quickselect(input, target) {
  const values = [...input];
  const swap = (first, second) => {
    [values[first], values[second]] = [values[second], values[first]];
  };
  let low = 0;
  let high = values.length - 1;
  while (true) {
    swap(low + Math.floor(Math.random() * (high - low + 1)), high); // the pivot waits at the end
    let boundary = low;
    for (let index = low; index < high; index += 1) {
      if (values[index] < values[high]) swap(index, boundary++);
    }
    swap(boundary, high);
    if (boundary === target) return values[boundary];
    if (boundary < target) low = boundary + 1;
    else high = boundary - 1;
  }
}

[2, 4, 5, 7, 9].forEach((expected, target) => {
  assert.equal(quickselect([7, 2, 9, 4, 5], target), expected);
});
```

### Rust

```rust
/// Returns the item that sorting would put at position target; reorders values.
fn quickselect(values: &mut [i32], target: usize) -> i32 {
    let (mut low, mut high) = (0, values.len() - 1);
    loop {
        values.swap(low + (high - low) / 2, high); // the pivot waits at the end
        let mut boundary = low;
        for index in low..high {
            if values[index] < values[high] {
                values.swap(index, boundary);
                boundary += 1;
            }
        }
        values.swap(boundary, high);
        if boundary == target {
            return values[boundary];
        }
        if boundary < target {
            low = boundary + 1;
        } else {
            high = boundary - 1;
        }
    }
}

fn main() {
    for (target, expected) in [2, 4, 5, 7, 9].into_iter().enumerate() {
        assert_eq!(quickselect(&mut [7, 2, 9, 4, 5], target), expected);
    }
    // In real code, use select_nth_unstable.
}
```

## Variants

- **Median of medians**: groups of 5, take each group's median, and use the median of those as pivot. At least about 30% of items are removed each round, which gives O(n) in the worst case: T(n) <= T(n/5) + T(7n/10) + O(n).
- **Introselect**: quickselect with a safe fallback. Commonly used for `std::nth_element` in C++.
- **Three-way partition**: better with many duplicates.
- **k-th largest**: the same as the (n - k + 1)-th smallest.

## When to use / signals in a problem

- "k-th largest", "median", or "top k in any order" on data that fits in memory.
- Use a heap instead when data arrives as a stream or k is small.

## Pitfalls

- Mixing 1-based rank with 0-based index.
- Adjusting k when moving to the right side. If you keep absolute positions, as above, do not subtract anything.
- Many equal items make the two-way partition O(n^2).
- After it finishes, the first k items are the k smallest, but they are not sorted.

## Notes

Finding both the minimum and maximum needs only ceil(3n/2) - 2 comparisons: compare items in pairs, then the smaller with the minimum and the larger with the maximum. Finding the second smallest needs n + ceil(log2 n) - 2, using a tournament.
