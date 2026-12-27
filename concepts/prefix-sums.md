---
slug: prefix-sums
kind: concept
title: Prefix sums and difference arrays
summary: Precomputes running totals so any range sum takes O(1); the reverse idea applies many range updates in O(1) each.
type: technique
aliases: [cumulative sums, difference array, prefix sum]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  range-sum: {time: "O(1)", space: "O(1)"}
  difference-range-add: {time: "O(1)", space: "O(1)"}
prerequisites: [arrays, hash-table]
related: [sliding-window, fenwick-tree]
tags: [prefix-sums, arrays]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A car's odometer shows the total distance so far. To find how far you drove between two towns, subtract the two readings. You do not need to add up the days in between.

## How it works

**Prefix sums.** Let `prefix[i]` be the sum of the first i items, so `prefix[0] = 0` and `prefix[i + 1] = prefix[i] + a[i]`. The sum of positions l to r, both included, is `prefix[r + 1] - prefix[l]`.

For `a = [3, 1, 4, 1, 5]`, prefix is `[0, 3, 4, 8, 9, 14]`. The sum of positions 1 to 3 is 9 - 3 = 6, which is 1 + 4 + 1.

**Difference array.** This is the reverse. To add x to positions l to r, record +x at l and -x at r + 1. After all updates, a running total gives the final values. For 5 items, "add 2 to 1..3" and "add 3 to 2..4":

| Position | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| difference | 0 | 2 | 3 | 0 | -2 | -3 |
| running total | 0 | 2 | 5 | 5 | 3 | unused |

**Counting subarrays with sum k.** A subarray from i to j - 1 has sum k when `prefix[j] - prefix[i] = k`. So while scanning, count how many earlier prefixes equal `current - k`, using a hash table. This works with negative numbers, where a sliding window does not.

**Two dimensions.** Let `P[r][c]` be the sum of the rectangle above and to the left. The sum of any rectangle uses four corners: add the whole, subtract the top and left parts, and add back the corner that was subtracted twice.

## Operations and complexity

| Task | Time | Space |
| --- | --- | --- |
| build | O(n) | O(n) |
| range sum | O(1) | O(1) |
| change one item | O(n) to repair | |
| q range additions with a difference array | O(n + q) | O(n) |
| count subarrays with sum k | O(n) expected | O(n) |
| 2D build, then rectangle sum | O(rows * columns), then O(1) | O(rows * columns) |

## Implementation

```python
"""Prefix sums in one and two dimensions, a difference array, and subarray counting."""

from collections import Counter
from itertools import accumulate


def build_prefix(values):
    """Return a list where entry i is the sum of the first i values."""
    return [0, *accumulate(values)]


def range_sum(prefix, left, right):
    """Return the sum of positions left .. right, both included."""
    return prefix[right + 1] - prefix[left]


def apply_range_additions(size, additions):
    """Return size zeros after adding amount to left .. right for each (left, right, amount)."""
    difference = [0] * (size + 1)
    for left, right, amount in additions:
        difference[left] += amount
        difference[right + 1] -= amount
    return list(accumulate(difference))[:size]


def count_subarrays_with_sum(values, target):
    """Return how many non-empty contiguous parts of values add up to target."""
    earlier = Counter([0])  # the empty prefix
    current = found = 0
    for value in values:
        current += value
        found += earlier[current - target]
        earlier[current] += 1
    return found


def build_grid_prefix(grid):
    """Return a table where entry [r][c] is the sum of the first r rows and c columns."""
    prefix = [[0] * (len(grid[0]) + 1)]
    for row in grid:
        row_totals = build_prefix(row)
        prefix.append([above + total for above, total in zip(prefix[-1], row_totals)])
    return prefix


def rectangle_sum(prefix, top_left, bottom_right):
    """Return the sum of the rectangle between two corners, both included."""
    (top, left), (bottom, right) = top_left, bottom_right
    whole, above = prefix[bottom + 1][right + 1], prefix[top][right + 1]
    beside, corner = prefix[bottom + 1][left], prefix[top][left]
    return whole - above - beside + corner


totals = build_prefix([3, 1, 4, 1, 5])
assert totals == [0, 3, 4, 8, 9, 14] and range_sum(totals, 1, 3) == 6
assert apply_range_additions(5, [(1, 3, 2), (2, 4, 3)]) == [0, 2, 5, 5, 3]
assert count_subarrays_with_sum([1, -1, 1, 1], 1) == 5
grid = build_grid_prefix([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
assert rectangle_sum(grid, (1, 1), (2, 2)) == 5 + 6 + 8 + 9
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>

/* Fills prefix (count + 1 items) so that prefix[i] is the sum of the first i values. */
void build_prefix(const int *values, size_t count, long *prefix) {
    prefix[0] = 0;
    for (size_t index = 0; index < count; index++) prefix[index + 1] = prefix[index] + values[index];
}

/* Returns the sum of values[left..right). */
long range_sum(const long *prefix, size_t left, size_t right) { return prefix[right] - prefix[left]; }

int main(void) {
    int values[] = {3, 1, 4, 1, 5};
    long prefix[6];
    build_prefix(values, 5, prefix);
    assert(range_sum(prefix, 1, 4) == 6 && range_sum(prefix, 0, 5) == 14 && range_sum(prefix, 2, 2) == 0);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <vector>

/// Sums of any rectangle of a grid in O(1) after O(rows * columns) preparation.
class GridSums {
public:
    explicit GridSums(const std::vector<std::vector<int>>& grid)
        : prefix_(grid.size() + 1, std::vector<long long>(grid[0].size() + 1)) {
        for (std::size_t row = 0; row < grid.size(); ++row)
            for (std::size_t column = 0; column < grid[row].size(); ++column)
                prefix_[row + 1][column + 1] =
                    grid[row][column] + prefix_[row][column + 1] + prefix_[row + 1][column] - prefix_[row][column];
    }

    /// Returns the sum of the rows [top, bottom) and columns [left, right).
    long long sum(int top, int left, int bottom, int right) const {
        return prefix_[bottom][right] - prefix_[top][right] - prefix_[bottom][left] + prefix_[top][left];
    }

private:
    std::vector<std::vector<long long>> prefix_;
};

int main() {
    GridSums sums({{1, 2, 3}, {4, 5, 6}, {7, 8, 9}});
    assert(sums.sum(1, 1, 3, 3) == 28 && sums.sum(0, 0, 3, 3) == 45 && sums.sum(0, 2, 1, 3) == 3);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(CountRangesWithSum([1, 1, 1], 2) == 2);
Check(CountRangesWithSum([3, 4, -7, 1, 3, 3, 1, -4], 7) == 4);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns how many non-empty ranges add up to target; the values may be negative.
    public static int CountRangesWithSum(int[] values, int target)
    {
        var seen = new Dictionary<int, int> { [0] = 1 }; // how often each prefix sum occurred
        int sum = 0, found = 0;
        foreach (var value in values)
        {
            sum += value;
            found += seen.GetValueOrDefault(sum - target);
            seen[sum] = seen.GetValueOrDefault(sum) + 1;
        }
        return found;
    }
}
```

### Go

```go
package main

// buildPrefix returns sums in which prefix[i] is the sum of the first i values.
func buildPrefix(values []int) []int {
	prefix := make([]int, len(values)+1)
	for index, value := range values {
		prefix[index+1] = prefix[index] + value
	}
	return prefix
}

// countRangesWithSum returns how many non-empty ranges add up to target.
func countRangesWithSum(values []int, target int) int {
	seen, found := map[int]int{}, 0
	for _, sum := range buildPrefix(values) {
		found += seen[sum-target] // a missing key counts as 0
		seen[sum]++
	}
	return found
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	prefix := buildPrefix([]int{3, 1, 4, 1, 5})
	check(prefix[4]-prefix[1] == 6)
	check(countRangesWithSum([]int{3, 4, -7, 1, 3, 3, 1, -4}, 7) == 4)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Adds amount to each [first, last) range and returns the final values, in O(size + ranges). */
    static int[] applyRangeAdditions(int size, int[][] additions) {
        int[] values = new int[size + 1]; // first holds the differences between neighbours
        for (int[] addition : additions) {
            values[addition[0]] += addition[2];
            values[addition[1]] -= addition[2];
        }
        Arrays.parallelPrefix(values, Integer::sum); // running sums turn differences into values
        return Arrays.copyOf(values, size);
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        int[] values = applyRangeAdditions(5, new int[][] {{1, 4, 2}, {2, 5, 3}});
        check(Arrays.equals(values, new int[] {0, 2, 5, 5, 3}));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns sums in which entry i is the sum of the first i values. */
function buildPrefix(values) {
  const prefix = [0];
  for (const value of values) prefix.push(prefix.at(-1) + value);
  return prefix;
}

/** Returns how many non-empty ranges add up to target. */
function countRangesWithSum(values, target) {
  const seen = new Map();
  let found = 0;
  for (const sum of buildPrefix(values)) {
    found += seen.get(sum - target) ?? 0;
    seen.set(sum, (seen.get(sum) ?? 0) + 1);
  }
  return found;
}

const prefix = buildPrefix([3, 1, 4, 1, 5]);
assert.equal(prefix[4] - prefix[1], 6);
assert.equal(countRangesWithSum([3, 4, -7, 1, 3, 3, 1, -4], 7), 4);
```

### Rust

```rust
use std::collections::HashMap;

/// Returns sums in which prefix[i] is the sum of the first i values.
fn build_prefix(values: &[i32]) -> Vec<i32> {
    let mut prefix = vec![0];
    for value in values {
        prefix.push(prefix[prefix.len() - 1] + value);
    }
    prefix
}

/// Returns how many non-empty ranges add up to target.
fn count_ranges_with_sum(values: &[i32], target: i32) -> u32 {
    let mut seen: HashMap<i32, u32> = HashMap::new();
    let mut found = 0;
    for sum in build_prefix(values) {
        found += seen.get(&(sum - target)).copied().unwrap_or(0);
        *seen.entry(sum).or_default() += 1;
    }
    found
}

fn main() {
    let prefix = build_prefix(&[3, 1, 4, 1, 5]);
    assert_eq!(prefix[4] - prefix[1], 6);
    assert_eq!(count_ranges_with_sum(&[3, 4, -7, 1, 3, 3, 1, -4], 7), 4);
}
```

## Variants

- **Prefix XOR**: works the same way, because XOR undoes itself.
- **Prefix products**: need care with zeros. "Product except self" uses a prefix and a suffix product.
- **Prefix maximum**: useful for prefixes only. A maximum cannot be subtracted, so it does not give ranges.
- **Remainders**: two prefixes with the same remainder mod k enclose a sum divisible by k.
- **2D difference array**: four marks per rectangle update.

## When to use / signals in a problem

- Many range sums on data that does not change.
- "Number of subarrays with sum k", or with a sum divisible by k.
- Equal numbers of two things: count one as +1 and the other as -1, and look for sum 0.
- All updates come first and the queries later: difference array.
- Updates and queries mixed: Fenwick tree or segment tree.

## Pitfalls

- Being off by one. The extra 0 at the start removes the special case for l = 0.
- Forgetting the empty prefix when counting subarrays.
- Overflow: sums need 64-bit integers in most languages.
- A difference array needs one extra slot for r + 1.
- Rounding errors add up with floats.

## Notes

Prefix sums and differences are inverses of each other, like integration and differentiation. Taking the difference of the prefix sums gives back the original array.
