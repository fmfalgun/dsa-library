---
slug: longest-increasing-subsequence
kind: concept
title: Longest increasing subsequence
summary: Finds the longest strictly increasing selection of items in their original order, in O(n log n) with binary search.
type: algorithm
aliases: [lis, patience sorting]
complexity:
  dynamic-programming: {time: "O(n^2)", space: "O(n)"}
  binary-search: {time: "O(n log n)", space: "O(n)"}
prerequisites: [dynamic-programming, binary-search]
related: [longest-common-subsequence]
tags: [dynamic-programming, binary-search, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You build a tower by picking numbers from left to right, each larger than the last. For every tower height, keep only the one with the **smallest top**, because it is the easiest to continue.

## How it works

**O(n^2) version.** Let `best[i]` be the length of the longest increasing subsequence that ends at i. Then `best[i] = 1 + max(best[j])` over all j < i with `a[j] < a[i]`, or 1 if there is none. The answer is the largest entry.

**O(n log n) version.** Let `tails[k]` be the smallest last value of any increasing subsequence of length k + 1. This list is always sorted. For each value x, find the first entry >= x with binary search:

- if there is one, replace it by x, since x is a better tail for that length
- if there is none, append x, since the longest subsequence has grown

For `[10, 9, 2, 5, 3, 7, 101, 18]`:

| x | tails after |
| --- | --- |
| 10 | 10 |
| 9 | 9 |
| 2 | 2 |
| 5 | 2 5 |
| 3 | 2 3 |
| 7 | 2 3 7 |
| 101 | 2 3 7 101 |
| 18 | 2 3 7 18 |

The length is 4.

**The tails list is not always a real subsequence.** For `[3, 4, 1]` it ends as `[1, 4]`, but 1 comes after 4. Only its length is correct. To recover the items, remember for each one which item came before it.

**Why tails is sorted.** A subsequence of length k + 1 with last value t contains one of length k with a last value smaller than t.

## Operations and complexity

| Method | Time | Space |
| --- | --- | --- |
| all subsequences | O(n * 2^n) | O(n) |
| simple DP | O(n^2) | O(n) |
| binary search on tails | O(n log n) | O(n) |

## Implementation

```python
"""Longest increasing subsequence in O(n log n), returning the items."""

from bisect import bisect_left


def longest_increasing(values):
    """Return one longest strictly increasing subsequence of values."""
    tails = []  # smallest last value for each length
    tail_indices = []  # where those values are
    previous = [None] * len(values)
    for index, value in enumerate(values):
        place = bisect_left(tails, value)
        if place > 0:
            previous[index] = tail_indices[place - 1]
        tails[place : place + 1] = [value]  # replaces an entry, or appends at the end
        tail_indices[place : place + 1] = [index]

    chosen = []
    index = tail_indices[-1] if tail_indices else None
    while index is not None:
        chosen.append(values[index])
        index = previous[index]
    return chosen[::-1]


def increasing_length_simple(values):
    """Return only the length, with the O(n^2) recurrence."""
    best = []
    for index, value in enumerate(values):
        best.append(1 + max((best[j] for j in range(index) if values[j] < value), default=0))
    return max(best, default=0)


sample = [10, 9, 2, 5, 3, 7, 101, 18]
assert longest_increasing(sample) == [2, 3, 7, 18]
assert increasing_length_simple(sample) == 4
assert longest_increasing([3, 4, 1]) == [3, 4]
assert longest_increasing([7, 7, 7]) == [7] and longest_increasing([]) == []
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>

enum { MAX_COUNT = 1000 };

/* Returns the length of the longest strictly increasing subsequence in O(n log n). */
int increasing_length(const int *values, int count) {
    int tails[MAX_COUNT], length = 0; /* tails[k]: smallest end of a run of length k + 1 */
    for (int index = 0; index < count; index++) {
        int low = 0, high = length;
        while (low < high) {
            int middle = low + (high - low) / 2;
            if (tails[middle] < values[index]) low = middle + 1;
            else high = middle;
        }
        tails[low] = values[index];
        if (low == length) length++;
    }
    return length;
}

int main(void) {
    int values[] = {10, 9, 2, 5, 3, 7, 101, 18}, same[] = {4, 4, 4};
    assert(increasing_length(values, 8) == 4);
    assert(increasing_length(same, 3) == 1 && increasing_length(same, 0) == 0);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Returns the length of the longest strictly increasing subsequence in O(n log n).
std::size_t increasing_length(const std::vector<int>& values) {
    std::vector<int> tails;  // tails[k]: smallest end of a run of length k + 1
    for (int value : values) {
        auto place = std::lower_bound(tails.begin(), tails.end(), value);
        if (place == tails.end()) tails.push_back(value);
        else *place = value;
    }
    return tails.size();  // with upper_bound, equal neighbours would be allowed
}

int main() {
    assert(increasing_length({10, 9, 2, 5, 3, 7, 101, 18}) == 4);
    assert(increasing_length({4, 4, 4}) == 1 && increasing_length({}) == 0);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(IncreasingLength([10, 9, 2, 5, 3, 7, 101, 18]) == 4);
Check(IncreasingLength([4, 4, 4]) == 1 && IncreasingLength([]) == 0);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the length of the longest strictly increasing subsequence in O(n log n).
    public static int IncreasingLength(int[] values)
    {
        var tails = new List<int>(); // tails[k]: smallest end of a run of length k + 1
        foreach (var value in values)
        {
            var place = tails.BinarySearch(value);
            if (place < 0) place = ~place; // not found: ~place is where it belongs
            if (place == tails.Count) tails.Add(value);
            else tails[place] = value;
        }
        return tails.Count;
    }
}
```

### Go

```go
package main

import "slices"

// increasingLength returns the length of the longest strictly increasing subsequence in O(n log n).
func increasingLength(values []int) int {
	var tails []int // tails[k]: smallest end of a run of length k + 1
	for _, value := range values {
		place, _ := slices.BinarySearch(tails, value)
		if place == len(tails) {
			tails = append(tails, value)
		} else {
			tails[place] = value
		}
	}
	return len(tails)
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(increasingLength([]int{10, 9, 2, 5, 3, 7, 101, 18}) == 4)
	check(increasingLength([]int{4, 4, 4}) == 1 && increasingLength(nil) == 0)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns the length of the longest strictly increasing subsequence in O(n log n). */
    static int increasingLength(int[] values) {
        int[] tails = new int[values.length]; // tails[k]: smallest end of a run of length k + 1
        int length = 0;
        for (int value : values) {
            int place = Arrays.binarySearch(tails, 0, length, value);
            if (place < 0) place = -place - 1; // not found: this is where it belongs
            tails[place] = value;
            if (place == length) length++;
        }
        return length;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(increasingLength(new int[] {10, 9, 2, 5, 3, 7, 101, 18}) == 4);
        check(increasingLength(new int[] {4, 4, 4}) == 1 && increasingLength(new int[0]) == 0);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns one longest strictly increasing subsequence in O(n^2), the simple way. */
function longestIncreasing(values) {
  const best = []; // best[i]: longest run that ends at values[i]
  for (const [index, value] of values.entries()) {
    const before = best.filter((run, other) => values[other] < value);
    const longest = before.reduce((first, second) => (second.length > first.length ? second : first), []);
    best[index] = [...longest, value];
  }
  return best.reduce((first, second) => (second.length > first.length ? second : first), []);
}

assert.deepEqual(longestIncreasing([10, 9, 2, 5, 3, 7, 101, 18]), [2, 5, 7, 101]);
assert.deepEqual(longestIncreasing([4, 4, 4]), [4]);
assert.deepEqual(longestIncreasing([]), []);
```

### Rust

```rust
/// Returns the length of the longest strictly increasing subsequence in O(n log n).
fn increasing_length(values: &[i32]) -> usize {
    let mut tails: Vec<i32> = Vec::new(); // tails[k]: smallest end of a run of length k + 1
    for &value in values {
        let place = tails.partition_point(|&tail| tail < value);
        if place == tails.len() {
            tails.push(value);
        } else {
            tails[place] = value;
        }
    }
    tails.len()
}

fn main() {
    assert_eq!(increasing_length(&[10, 9, 2, 5, 3, 7, 101, 18]), 4);
    assert_eq!(increasing_length(&[4, 4, 4]), 1);
}
```

## Variants

- **Non-decreasing**: allow equal values by using `bisect_right`.
- **Longest decreasing**: reverse the list or negate the values.
- **Number of longest subsequences**: O(n^2) DP with counts, or a Fenwick tree.
- **Nested envelopes**: sort by width ascending and, for equal widths, by height descending. Then find the longest increasing subsequence of heights.
- **Fewest removals to make it sorted**: n minus the length.
- **Largest sum**: store the best sum instead of the length.

## When to use / signals in a problem

- "Longest chain", "fewest removals", nested boxes.
- Pairs that must increase in both parts: sort by one and solve for the other.
- n around 10^5 needs the O(n log n) version.

## Pitfalls

- Returning `tails` as the subsequence.
- Using the wrong binary search for strict or non-strict order.
- For envelopes, forgetting the descending second key, so that equal widths are nested.
- Returning `best[-1]` in the simple version. The best one may end anywhere.

## Notes

By Dilworth's theorem, the length of the longest strictly increasing subsequence equals the fewest non-increasing subsequences needed to cover the whole sequence. This solves problems such as the fewest interceptors for incoming missiles. It also implies that any sequence of n^2 + 1 different numbers has an increasing or decreasing subsequence of length n + 1 (Erdos-Szekeres).
