---
slug: merge-sort
kind: concept
title: Merge sort
summary: Sorts each half recursively and merges the two sorted halves, giving a stable O(n log n) sort in every case.
type: algorithm
aliases: [mergesort]
complexity:
  best: {time: "O(n log n)", space: "O(n)"}
  average: {time: "O(n log n)", space: "O(n)"}
  worst: {time: "O(n log n)", space: "O(n)"}
prerequisites: [divide-and-conquer]
related: [insertion-sort, linked-list]
tags: [sorting, divide-and-conquer, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Merging two sorted piles is easy: compare the two top cards, take the smaller, repeat. A pile of one card is already sorted. So split until every pile has one card, then merge back up.

## How it works

1. Split the array in the middle.
2. Sort both halves recursively.
3. Merge: compare the fronts of both halves and take the smaller. When one half runs out, take the rest of the other.

```text
[38, 27, 43, 3]
split   [38, 27]      [43, 3]
split   [38] [27]     [43] [3]
merge   [27, 38]      [3, 43]
merge   [3, 27, 38, 43]
```

The last merge compares 27 with 3 (take 3), 27 with 43 (take 27), 38 with 43 (take 38), and then copies 43.

## Operations and complexity

There are about log2(n) levels, and each level merges n items in total. So T(n) = 2T(n/2) + O(n) = O(n log n), whatever the input order.

| Property | Value |
| --- | --- |
| merging sizes m and k | between min(m, k) and m + k - 1 comparisons |
| extra space | O(n) for the merge buffer, plus O(log n) stack |
| stable | yes, if ties take the left item |
| in place | no |
| adaptive | not in the basic version |

## Implementation

```python
"""Merge sort, and counting inversions with the same merge."""


def merge(left, right):
    """Return (merged list, pairs where a right item comes before a left item)."""
    merged, crossing = [], 0
    left_index = right_index = 0
    while left_index < len(left) and right_index < len(right):
        if left[left_index] <= right[right_index]:  # <= keeps the sort stable
            merged.append(left[left_index])
            left_index += 1
        else:
            merged.append(right[right_index])
            right_index += 1
            crossing += len(left) - left_index  # every remaining left item is larger
    return merged + left[left_index:] + right[right_index:], crossing


def sort_and_count(values):
    """Return (sorted copy of values, number of inversions in values)."""
    if len(values) <= 1:
        return list(values), 0
    middle = len(values) // 2
    left, left_count = sort_and_count(values[:middle])
    right, right_count = sort_and_count(values[middle:])
    merged, crossing = merge(left, right)
    return merged, left_count + right_count + crossing


assert sort_and_count([38, 27, 43, 3]) == ([3, 27, 38, 43], 4)
assert sort_and_count([]) == ([], 0)
assert sort_and_count([5, 4, 3, 2, 1])[1] == 10
```

If you only need sorting, drop the counts.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Sorts values, using buffer (same length) as scratch space. */
static void sort_with(int *values, int *buffer, size_t count) {
    if (count < 2) return;
    size_t middle = count / 2, left = 0, right = middle;
    sort_with(values, buffer, middle);
    sort_with(values + middle, buffer, count - middle);
    for (size_t out = 0; out < count; out++) {
        int take_left = right == count || (left < middle && values[left] <= values[right]);
        buffer[out] = take_left ? values[left++] : values[right++];
    }
    memcpy(values, buffer, count * sizeof *values);
}

/* Stable merge sort with one shared buffer. Aborts when out of memory. */
void merge_sort(int *values, size_t count) {
    if (count < 2) return;
    int *buffer = malloc(count * sizeof *buffer);
    if (buffer == NULL) abort();
    sort_with(values, buffer, count);
    free(buffer);
}

/* Orders two ints for qsort. */
static int compare(const void *first, const void *second) {
    int left = *(const int *)first, right = *(const int *)second;
    return (left > right) - (left < right);
}

int main(void) {
    int values[300], expected[300];
    for (int index = 0; index < 300; index++) values[index] = expected[index] = index * 37 % 101;
    qsort(expected, 300, sizeof(int), compare);
    merge_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    merge_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Stable merge sort: sorts both halves and merges them.
void merge_sort(std::vector<int>& values) {
    if (values.size() < 2) return;
    auto middle = values.begin() + values.size() / 2;
    std::vector<int> left(values.begin(), middle), right(middle, values.end());
    merge_sort(left);
    merge_sort(right);
    std::size_t from_left = 0, from_right = 0;
    for (int& slot : values) {
        bool take_left = from_right == right.size() ||
                         (from_left < left.size() && left[from_left] <= right[from_right]);
        slot = take_left ? left[from_left++] : right[from_right++];
    }
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    merge_sort(values);
    merge_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.MergeSort(values);
Sorter.MergeSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Stable merge sort: sorts both halves and merges them.
    public static void MergeSort(int[] values)
    {
        if (values.Length < 2) return;
        var middle = values.Length / 2;
        int[] left = values[..middle], right = values[middle..];
        MergeSort(left);
        MergeSort(right);
        int fromLeft = 0, fromRight = 0;
        for (var slot = 0; slot < values.Length; slot++)
        {
            var takeLeft = fromRight == right.Length ||
                           (fromLeft < left.Length && left[fromLeft] <= right[fromRight]);
            values[slot] = takeLeft ? left[fromLeft++] : right[fromRight++];
        }
    }
}
```

### Go

```go
package main

import "slices"

// mergeSort is stable: it sorts both halves and merges them.
func mergeSort(values []int) {
	if len(values) < 2 {
		return
	}
	middle := len(values) / 2
	left, right := slices.Clone(values[:middle]), slices.Clone(values[middle:])
	mergeSort(left)
	mergeSort(right)
	for slot := range values {
		if len(right) == 0 || (len(left) > 0 && left[0] <= right[0]) {
			values[slot], left = left[0], left[1:]
		} else {
			values[slot], right = right[0], right[1:]
		}
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	mergeSort(values)
	mergeSort(nil)
	if !slices.Equal(values, expected) {
		panic("check failed")
	}
}
```

### Java

```java
import java.util.Arrays;
import java.util.stream.IntStream;

public class Main {
    /** Stable merge sort: sorts both halves and merges them. */
    static void mergeSort(int[] values) {
        if (values.length < 2) return;
        int[] left = Arrays.copyOfRange(values, 0, values.length / 2);
        int[] right = Arrays.copyOfRange(values, values.length / 2, values.length);
        mergeSort(left);
        mergeSort(right);
        int fromLeft = 0;
        int fromRight = 0;
        for (int slot = 0; slot < values.length; slot++) {
            boolean takeLeft = fromRight == right.length
                    || (fromLeft < left.length && left[fromLeft] <= right[fromRight]);
            values[slot] = takeLeft ? left[fromLeft++] : right[fromRight++];
        }
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        mergeSort(values);
        mergeSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Stable merge sort: sorts both halves and merges them. */
function mergeSort(values) {
  if (values.length < 2) return;
  const middle = values.length >> 1;
  const left = values.slice(0, middle);
  const right = values.slice(middle);
  mergeSort(left);
  mergeSort(right);
  let fromLeft = 0;
  let fromRight = 0;
  for (let slot = 0; slot < values.length; slot += 1) {
    const takeLeft = fromRight === right.length || (fromLeft < left.length && left[fromLeft] <= right[fromRight]);
    values[slot] = takeLeft ? left[fromLeft++] : right[fromRight++];
  }
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
mergeSort(values);
mergeSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Stable merge sort: sorts both halves and merges them.
fn merge_sort(values: &mut [i32]) {
    if values.len() < 2 {
        return;
    }
    let (left, right) = values.split_at_mut(values.len() / 2);
    merge_sort(left);
    merge_sort(right);
    let (left, right) = (left.to_vec(), right.to_vec());
    let (mut from_left, mut from_right) = (0, 0);
    for slot in values.iter_mut() {
        let take_left = from_right == right.len()
            || (from_left < left.len() && left[from_left] <= right[from_right]);
        if take_left {
            *slot = left[from_left];
            from_left += 1;
        } else {
            *slot = right[from_right];
            from_right += 1;
        }
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    merge_sort(&mut values);
    merge_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Bottom-up**: merges runs of 1, 2, 4, ... with loops and no recursion.
- **Natural merge sort**: starts from runs that are already sorted.
- **Timsort**: natural merge sort plus insertion sort. Python's original built-in sort and Java's sort for objects are based on it.
- **External merge sort**: sorts files larger than memory by sorting chunks and merging them from disk.
- **k-way merge**: merges k lists with a heap in O(n log k).
- **On linked lists**: merges by changing links, with no extra array.

## When to use / signals in a problem

- You need stability or a guaranteed O(n log n).
- Sorting linked lists, or data too large for memory.
- Counting inversions, or pairs across the middle.

## Pitfalls

- Using `<` instead of `<=` when comparing left with right breaks stability.
- Forgetting to copy what is left when one half ends.
- Allocating a new buffer at every level in C or C++. Allocate one and reuse it.
- Sorting a linked list by index, which makes every access O(n).

## Notes

- Exactly, the worst case makes n * ceil(log2 n) - 2^ceil(log2 n) + 1 comparisons: 5 for n = 4 and 17 for n = 8.
- No comparison sort can beat this growth. There are n! possible orders, and a decision tree with n! leaves has depth at least log2(n!) = Omega(n log n).
