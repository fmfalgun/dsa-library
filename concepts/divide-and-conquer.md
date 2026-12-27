---
slug: divide-and-conquer
kind: concept
title: Divide and conquer
summary: Splits a problem into independent smaller problems of the same kind, solves them, and combines their answers.
type: paradigm
aliases: [divide and conquer algorithm]
prerequisites: [recursion, complexity-analysis]
related: [dynamic-programming]
tags: [divide-and-conquer, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To count votes in a country, each state counts its own, and then the state totals are added. The states work independently, and combining is much easier than counting everything in one place.

## How it works

1. **Divide** the input into smaller parts of the same kind.
2. **Conquer** each part recursively, down to a base case.
3. **Combine** the partial answers.

The hard work can sit in different steps: merge sort divides trivially and works in the combine step, while quicksort works in the divide step and has nothing to combine.

**Worked example: maximum subarray sum.** Split the array in the middle. The best subarray is entirely in the left half, entirely in the right half, or crosses the middle. The first two are recursive calls. The crossing one is the best sum ending at the middle plus the best sum starting just after it, found in O(n). So T(n) = 2T(n/2) + O(n) = O(n log n).

For `[-2, 1, -3, 4, -1, 2, 1, -5, 4]` the answer is 6, from `4, -1, 2, 1`.

## Operations and complexity

With a parts of size n/b and f(n) work to divide and combine, T(n) = a T(n/b) + f(n). The master theorem in complexity-analysis solves it.

| Algorithm | Recurrence | Time |
| --- | --- | --- |
| binary search | T(n/2) + O(1) | O(log n) |
| merge sort | 2T(n/2) + O(n) | O(n log n) |
| quicksort, even splits | 2T(n/2) + O(n) | O(n log n) |
| maximum subarray | 2T(n/2) + O(n) | O(n log n) |
| Karatsuba multiplication | 3T(n/2) + O(n) | O(n^1.585) |
| Strassen matrix product | 7T(n/2) + O(n^2) | O(n^2.807) |
| closest pair of points | 2T(n/2) + O(n) | O(n log n) |

## Implementation

```python
"""Maximum subarray sum by divide and conquer, checked against Kadane's scan."""


def best_prefix_sum(values):
    """Return the largest sum of a non-empty prefix of values."""
    best = running = values[0]
    for value in values[1:]:
        running += value
        best = max(best, running)
    return best


def max_subarray(values):
    """Return the largest sum of a non-empty contiguous part of values."""
    if len(values) == 1:
        return values[0]
    middle = len(values) // 2
    left, right = values[:middle], values[middle:]
    crossing = best_prefix_sum(left[::-1]) + best_prefix_sum(right)
    return max(max_subarray(left), max_subarray(right), crossing)


def kadane(values):
    """Return the same answer in O(n): extend the current run or start again."""
    best = current = values[0]
    for value in values[1:]:
        current = max(value, current + value)
        best = max(best, current)
    return best


sample = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
assert max_subarray(sample) == kadane(sample) == 6
assert max_subarray([-3, -1, -2]) == kadane([-3, -1, -2]) == -1
```

Kadane's scan is the better solution here. The divide and conquer version is still useful, because its combine step is what a segment tree uses to answer this question for any range.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>

typedef struct {
    int total, prefix, suffix, best; /* the last three: largest non-empty sums */
} Summary;

/* Returns the larger of two ints. */
static int larger(int first, int second) { return first > second ? first : second; }

/* Summarises a non-empty array by combining its halves. */
Summary summarise(const int *values, size_t count) {
    if (count == 1) return (Summary){values[0], values[0], values[0], values[0]};
    Summary left = summarise(values, count / 2);
    Summary right = summarise(values + count / 2, count - count / 2);
    return (Summary){
        .total = left.total + right.total,
        .prefix = larger(left.prefix, left.total + right.prefix),
        .suffix = larger(right.suffix, right.total + left.suffix),
        .best = larger(larger(left.best, right.best), left.suffix + right.prefix), /* or crossing */
    };
}

int main(void) {
    int values[] = {-2, 1, -3, 4, -1, 2, 1, -5, 4}, negative[] = {-3, -1, -2};
    assert(summarise(values, 9).best == 6);
    assert(summarise(negative, 3).best == -1);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <limits>
#include <vector>

/// Divide and conquer: the largest sum of a non-empty range in [first, last).
int max_subarray(const std::vector<int>& values, std::size_t first, std::size_t last) {
    if (last - first == 1) return values[first];
    const std::size_t middle = first + (last - first) / 2;
    int sum = 0, left = std::numeric_limits<int>::min(), right = left;
    for (std::size_t index = middle; index-- > first;) left = std::max(left, sum += values[index]);
    sum = 0;
    for (std::size_t index = middle; index < last; ++index) right = std::max(right, sum += values[index]);
    return std::max({max_subarray(values, first, middle), max_subarray(values, middle, last), left + right});
}

/// Kadane's algorithm: the same answer in one pass.
int kadane(const std::vector<int>& values) {
    int ending_here = values[0], best = values[0];
    for (std::size_t index = 1; index < values.size(); ++index) {
        ending_here = std::max(values[index], ending_here + values[index]);
        best = std::max(best, ending_here);
    }
    return best;
}

int main() {
    std::vector<int> values{-2, 1, -3, 4, -1, 2, 1, -5, 4};
    assert(max_subarray(values, 0, values.size()) == 6 && kadane(values) == 6);
    assert(kadane({-3, -1, -2}) == -1);
}
```

### C# (.NET)

```csharp
using static Algorithms;

int[] values = [-2, 1, -3, 4, -1, 2, 1, -5, 4];
Check(MaxSubarray(values) == 6 && Kadane(values) == 6 && Kadane([-3, -1, -2]) == -1);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Divide and conquer: the largest sum of a non-empty range.
    public static int MaxSubarray(ReadOnlySpan<int> values)
    {
        if (values.Length == 1) return values[0];
        var middle = values.Length / 2;
        int left = int.MinValue, right = int.MinValue, sum = 0;
        for (var index = middle - 1; index >= 0; index--) left = Math.Max(left, sum += values[index]);
        sum = 0;
        for (var index = middle; index < values.Length; index++) right = Math.Max(right, sum += values[index]);
        var inside = Math.Max(MaxSubarray(values[..middle]), MaxSubarray(values[middle..]));
        return Math.Max(inside, left + right);
    }

    // Kadane's algorithm: the same answer in one pass.
    public static int Kadane(int[] values)
    {
        int endingHere = values[0], best = values[0];
        foreach (var value in values.Skip(1))
        {
            endingHere = Math.Max(value, endingHere + value);
            best = Math.Max(best, endingHere);
        }
        return best;
    }
}
```

### Go

```go
package main

type summary struct{ total, prefix, suffix, best int }

// summarise combines the summaries of both halves of a non-empty slice.
func summarise(values []int) summary {
	if len(values) == 1 {
		return summary{values[0], values[0], values[0], values[0]}
	}
	middle := len(values) / 2
	left, right := summarise(values[:middle]), summarise(values[middle:])
	return summary{
		total:  left.total + right.total,
		prefix: max(left.prefix, left.total+right.prefix),
		suffix: max(right.suffix, right.total+left.suffix),
		best:   max(left.best, right.best, left.suffix+right.prefix), // the last one crosses the middle
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(summarise([]int{-2, 1, -3, 4, -1, 2, 1, -5, 4}).best == 6)
	check(summarise([]int{-3, -1, -2}).best == -1)
}
```

### Java

```java
public class Main {
    record Summary(int total, int prefix, int suffix, int best) {
        /** Joins the summaries of two neighbouring ranges. */
        Summary join(Summary right) {
            return new Summary(
                    total + right.total,
                    Math.max(prefix, total + right.prefix),
                    Math.max(right.suffix, right.total + suffix),
                    Math.max(Math.max(best, right.best), suffix + right.prefix)); // the last one crosses
        }
    }

    /** Summarises values[first..last), which must not be empty. */
    static Summary summarise(int[] values, int first, int last) {
        if (last - first == 1) return new Summary(values[first], values[first], values[first], values[first]);
        int middle = (first + last) >>> 1;
        return summarise(values, first, middle).join(summarise(values, middle, last));
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(summarise(new int[] {-2, 1, -3, 4, -1, 2, 1, -5, 4}, 0, 9).best() == 6);
        check(summarise(new int[] {-3, -1, -2}, 0, 3).best() == -1);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the largest running sum of a non-empty list. */
function bestPrefixSum(values) {
  let sum = 0;
  return Math.max(...values.map((value) => (sum += value)));
}

/** Divide and conquer: the largest sum of a non-empty range. */
function maxSubarray(values) {
  if (values.length === 1) return values[0];
  const middle = values.length >> 1;
  const [left, right] = [values.slice(0, middle), values.slice(middle)];
  const crossing = bestPrefixSum(left.toReversed()) + bestPrefixSum(right);
  return Math.max(maxSubarray(left), maxSubarray(right), crossing);
}

assert.equal(maxSubarray([-2, 1, -3, 4, -1, 2, 1, -5, 4]), 6);
assert.equal(maxSubarray([-3, -1, -2]), -1);
```

### Rust

```rust
/// Returns the largest running sum of a non-empty sequence.
fn best_prefix_sum(values: impl Iterator<Item = i32>) -> i32 {
    let (mut sum, mut best) = (0, i32::MIN);
    for value in values {
        sum += value;
        best = best.max(sum);
    }
    best
}

/// Divide and conquer: the largest sum of a non-empty range.
fn max_subarray(values: &[i32]) -> i32 {
    if let [only] = values {
        return *only;
    }
    let (left, right) = values.split_at(values.len() / 2);
    let crossing = best_prefix_sum(left.iter().rev().copied()) + best_prefix_sum(right.iter().copied());
    crossing.max(max_subarray(left)).max(max_subarray(right))
}

fn main() {
    assert_eq!(max_subarray(&[-2, 1, -3, 4, -1, 2, 1, -5, 4]), 6);
    assert_eq!(max_subarray(&[-3, -1, -2]), -1);
}
```

## Variants

- **Decrease and conquer**: only one smaller problem, as in binary search and quickselect.
- **Dynamic programming**: use it when the smaller problems overlap.
- **Parallel**: independent parts can run on different cores or machines, as in MapReduce.
- **Meet in the middle**: solve two halves by brute force and join them, turning 2^n into about 2^(n/2).

## When to use / signals in a problem

- The parts do not depend on each other.
- Combining is cheaper than solving the whole.
- "Count pairs (i, j) with i < j and some condition" often fits a modified merge sort.

## Pitfalls

- Missing answers that cross the split point.
- Repeating overlapping subproblems, which can become exponential.
- Very uneven splits, which lose the O(log n) depth.
- Recursing down to size 1 when a simple loop is faster on small parts.

## Notes

With equal splits there are about log2(n) levels. If each level does O(n) work in total, the result is O(n log n). Drawing this recursion tree often answers the question faster than the master theorem.
