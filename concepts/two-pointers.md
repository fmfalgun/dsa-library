---
slug: two-pointers
kind: concept
title: Two pointers
summary: Move two indices through a sequence so each element is visited a bounded number of times.
type: technique
aliases: [two pointer technique]
prerequisites: [arrays]
tags: [arrays, two-pointers]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

Instead of checking every pair (O(n^2)), keep two indices whose movement rules guarantee that no useful pair is skipped.

## How it works

**Opposite ends.** On sorted input, start with one index at each end. To find a pair with a given sum: if the sum is too small, only moving the left index can raise it; if it is too large, only moving the right index can lower it.

Finding a pair with sum 14 in `[2, 3, 5, 8, 11, 15]`:

| left | right | Sum | Move |
| --- | --- | --- | --- |
| 2 | 15 | 17 | too large, right moves |
| 2 | 11 | 13 | too small, left moves |
| 3 | 11 | 14 | found |

**Why no pair is missed.** When `a[left] + a[right]` is too small, `a[left]` was paired with the largest value still possible. So no pair with `a[left]` can work, and it can be dropped. The same holds on the other side.

**Same direction.** A fast index reads and a slow index writes. Everything before the slow index is the finished result. This removes items in place.

**Two sequences.** One index in each, as in the merge step of merge sort.

## Operations and complexity

| Task | Time | Extra space |
| --- | --- | --- |
| pair with a given sum, sorted input | O(n) | O(1) |
| the same on unsorted input | O(n log n) with sorting | depends on the sort |
| three numbers with a given sum | O(n^2) | O(1) after sorting |
| remove duplicates in place | O(n) | O(1) |
| check a palindrome | O(n) | O(1) |

Every step moves an index forward and none moves back, so there are at most n steps in total.

## Implementation

```python
"""Two-pointer techniques: pair sum, triples, removing duplicates, and most water."""


def pair_with_sum(values, target):
    """Return the indices of two items of sorted values that add up to target, or None."""
    left, right = 0, len(values) - 1
    while left < right:
        total = values[left] + values[right]
        if total == target:
            return left, right
        if total < target:
            left += 1
        else:
            right -= 1
    return None


def triples_with_sum(values, target):
    """Return all different triples of values that add up to target, each in ascending order."""
    ordered, found = sorted(values), set()
    for first in range(len(ordered) - 2):
        left, right = first + 1, len(ordered) - 1
        while left < right:
            total = ordered[first] + ordered[left] + ordered[right]
            if total == target:
                found.add((ordered[first], ordered[left], ordered[right]))
            if total <= target:
                left += 1
            else:
                right -= 1
    return sorted(found)


def remove_duplicates(values):
    """Shorten a sorted list in place so that each value appears once."""
    write = 0
    for value in values:
        if write == 0 or value != values[write - 1]:
            values[write] = value
            write += 1
    del values[write:]


def most_water(heights):
    """Return the largest area between two walls: the width times the lower wall."""
    left, right, best = 0, len(heights) - 1, 0
    while left < right:
        best = max(best, (right - left) * min(heights[left], heights[right]))
        if heights[left] < heights[right]:  # the lower wall can never do better
            left += 1
        else:
            right -= 1
    return best


assert pair_with_sum([2, 3, 5, 8, 11, 15], 14) == (1, 4)
assert pair_with_sum([1, 2], 9) is None
assert triples_with_sum([-1, 0, 1, 2, -1, -4], 0) == [(-1, -1, 2), (-1, 0, 1)]
repeated = [1, 1, 2, 3, 3, 3]
remove_duplicates(repeated)
assert repeated == [1, 2, 3]
assert most_water([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stddef.h>

/* Finds two positions in sorted values that add up to target; returns whether they exist. */
bool pair_with_sum(const int *values, size_t count, int target, size_t *low, size_t *high) {
    if (count < 2) return false;
    *low = 0;
    *high = count - 1;
    while (*low < *high) {
        int sum = values[*low] + values[*high];
        if (sum == target) return true;
        if (sum < target) ++*low;
        else --*high;
    }
    return false;
}

/* Keeps one of each value in a sorted array; returns the new length. */
size_t remove_duplicates(int *values, size_t count) {
    size_t kept = 0;
    for (size_t index = 0; index < count; index++)
        if (kept == 0 || values[index] != values[kept - 1]) values[kept++] = values[index];
    return kept;
}

int main(void) {
    int values[] = {1, 3, 4, 6, 9}, repeated[] = {1, 1, 2, 3, 3};
    size_t low, high;
    assert(pair_with_sum(values, 5, 10, &low, &high) && low == 0 && high == 4);
    assert(!pair_with_sum(values, 5, 6, &low, &high));
    assert(remove_duplicates(repeated, 5) == 3 && repeated[1] == 2 && repeated[2] == 3);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <array>
#include <cassert>
#include <vector>

/// Returns all different triples that add up to target.
std::vector<std::array<int, 3>> triples_with_sum(std::vector<int> values, int target) {
    std::sort(values.begin(), values.end());
    std::vector<std::array<int, 3>> found;
    for (std::size_t first = 0; first + 2 < values.size(); ++first) {
        if (first > 0 && values[first] == values[first - 1]) continue;  // skip equal starts
        std::size_t low = first + 1, high = values.size() - 1;
        while (low < high) {
            int sum = values[first] + values[low] + values[high];
            if (sum == target) {
                found.push_back({values[first], values[low], values[high]});
                do ++low; while (low < high && values[low] == values[low - 1]);
            } else if (sum < target) ++low;
            else --high;
        }
    }
    return found;
}

int main() {
    auto found = triples_with_sum({-1, 0, 1, 2, -1, -4}, 0);
    assert((found == std::vector<std::array<int, 3>>{{-1, -1, 2}, {-1, 0, 1}}));
    assert(triples_with_sum({0, 0, 0, 0}, 0).size() == 1);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(PairWithSum([1, 3, 4, 6, 9], 10) == (0, 4) && PairWithSum([1, 3, 4, 6, 9], 6) == null);
Check(MostWater([1, 8, 6, 2, 5, 4, 8, 3, 7]) == 49);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the positions of two sorted values that add up to target, or null.
    public static (int Low, int High)? PairWithSum(int[] values, int target)
    {
        int low = 0, high = values.Length - 1;
        while (low < high)
        {
            var sum = values[low] + values[high];
            if (sum == target) return (low, high);
            if (sum < target) low++;
            else high--;
        }
        return null;
    }

    // Returns the most water that two of the walls can hold between them.
    public static int MostWater(int[] heights)
    {
        int low = 0, high = heights.Length - 1, most = 0;
        while (low < high)
        {
            most = Math.Max(most, (high - low) * Math.Min(heights[low], heights[high]));
            if (heights[low] < heights[high]) low++; // only moving the lower wall can help
            else high--;
        }
        return most;
    }
}
```

### Go

```go
package main

import "slices"

// pairWithSum returns the positions of two sorted values that add up to target.
func pairWithSum(values []int, target int) (low, high int, found bool) {
	low, high = 0, len(values)-1
	for low < high {
		switch sum := values[low] + values[high]; {
		case sum == target:
			return low, high, true
		case sum < target:
			low++
		default:
			high--
		}
	}
	return 0, 0, false
}

// removeDuplicates keeps one of each value in a sorted slice, like slices.Compact.
func removeDuplicates(values []int) []int {
	kept := 0
	for _, value := range values {
		if kept == 0 || value != values[kept-1] {
			values[kept] = value
			kept++
		}
	}
	return values[:kept]
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	low, high, found := pairWithSum([]int{1, 3, 4, 6, 9}, 10)
	check(found && low == 0 && high == 4)
	check(slices.Equal(removeDuplicates([]int{1, 1, 2, 3, 3}), []int{1, 2, 3}))
}
```

### Java

```java
public class Main {
    /** Returns the most water that two of the walls can hold between them. */
    static int mostWater(int[] heights) {
        int low = 0;
        int high = heights.length - 1;
        int most = 0;
        while (low < high) {
            most = Math.max(most, (high - low) * Math.min(heights[low], heights[high]));
            if (heights[low] < heights[high]) low++; // only moving the lower wall can help
            else high--;
        }
        return most;
    }

    /** Returns whether text reads the same in both directions. */
    static boolean isPalindrome(String text) {
        for (int low = 0, high = text.length() - 1; low < high; low++, high--) {
            if (text.charAt(low) != text.charAt(high)) return false;
        }
        return true;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(mostWater(new int[] {1, 8, 6, 2, 5, 4, 8, 3, 7}) == 49);
        check(isPalindrome("level") && isPalindrome("") && !isPalindrome("ab"));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the positions of two sorted values that add up to target, or null. */
function pairWithSum(values, target) {
  let low = 0;
  let high = values.length - 1;
  while (low < high) {
    const sum = values[low] + values[high];
    if (sum === target) return [low, high];
    if (sum < target) low += 1;
    else high -= 1;
  }
  return null;
}

/** Keeps one of each value in a sorted array, in place. */
function removeDuplicates(values) {
  let kept = 0;
  for (const value of values) {
    if (kept === 0 || value !== values[kept - 1]) values[kept++] = value;
  }
  values.length = kept;
}

assert.deepEqual(pairWithSum([1, 3, 4, 6, 9], 10), [0, 4]);
assert.equal(pairWithSum([1, 3, 4, 6, 9], 6), null);
const repeated = [1, 1, 2, 3, 3];
removeDuplicates(repeated);
assert.deepEqual(repeated, [1, 2, 3]);
```

### Rust

```rust
/// Returns the positions of two sorted values that add up to target.
fn pair_with_sum(values: &[i32], target: i32) -> Option<(usize, usize)> {
    let (mut low, mut high) = (0, values.len().checked_sub(1)?);
    while low < high {
        match (values[low] + values[high]).cmp(&target) {
            std::cmp::Ordering::Equal => return Some((low, high)),
            std::cmp::Ordering::Less => low += 1,
            std::cmp::Ordering::Greater => high -= 1,
        }
    }
    None
}

fn main() {
    assert_eq!(pair_with_sum(&[1, 3, 4, 6, 9], 10), Some((0, 4)));
    assert_eq!(pair_with_sum(&[1, 3, 4, 6, 9], 6), None);
    assert_eq!(pair_with_sum(&[], 6), None);
    let mut repeated = vec![1, 1, 2, 3, 3];
    repeated.dedup(); // the library version of removing duplicates from sorted values
    assert_eq!(repeated, [1, 2, 3]);
}
```

## Variants

- **Slow and fast**: one index moves twice as fast, to find a cycle or the middle of a linked list.
- **Sliding window**: both indices move the same way and the range between them matters.
- **Three-way partition**: three indices sort an array of three different values.
- **Fixed gap**: two indices stay k apart, to find the k-th item from the end.

## When to use / signals in a problem

Sorted input, pairs or triples with a target sum, in-place partitioning, palindromes.

## Pitfalls

- Opposite ends need sorted input. On unsorted input the answer is silently wrong.
- Sorting loses the original positions. Keep them if the answer needs indices, or use a hash table.
- Moving the wrong index on ties.
- `left <= right` lets one item pair with itself. Use `left < right` for pairs.
- Repeated answers when the input has duplicates.

## Notes

To design a two-pointer solution, ask: "If I move this index, which candidates do I give up, and can I prove that none of them is the answer?" If you cannot, the technique does not fit.
