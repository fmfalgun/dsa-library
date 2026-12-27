---
slug: insertion-sort
kind: concept
title: Insertion sort
summary: Grows a sorted front part by inserting each next item into its place; very fast on small or nearly sorted input.
type: algorithm
aliases: [straight insertion]
complexity:
  best: {time: "O(n)", space: "O(1)"}
  average: {time: "O(n^2)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
related: [bubble-sort, selection-sort]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

It is how most people sort playing cards in their hand. Take the next card, move the larger cards one place to the right, and slide the new card into the gap.

## How it works

Items before index i are sorted. Save `values[i]`, shift every larger item one place right, and put the saved item in the gap.

Sorting `[5, 2, 4, 6, 1]`:

| Item inserted | Array after | Shifts |
| --- | --- | --- |
| 2 | 2 5 4 6 1 | 1 |
| 4 | 2 4 5 6 1 | 1 |
| 6 | 2 4 5 6 1 | 0 |
| 1 | 1 2 4 5 6 | 4 |

## Operations and complexity

| Case | Comparisons | Shifts |
| --- | --- | --- |
| best: sorted | n - 1 | 0 |
| average | about n^2/4 | n(n - 1)/4 |
| worst: reversed | n(n - 1)/2 | n(n - 1)/2 |

The exact cost is O(n + I), where I is the number of inversions. If every item is at most k places from its final position, the time is O(n * k).

Stable: yes. In place: yes. Adaptive: yes. Online: yes, it can sort items as they arrive.

## Implementation

```python
"""Insertion sort."""


def insertion_sort(values):
    """Sort values in place and return the number of shifts (the inversions)."""
    shifts = 0
    for index in range(1, len(values)):
        current = values[index]
        gap = index
        while gap > 0 and values[gap - 1] > current:
            values[gap] = values[gap - 1]
            gap -= 1
            shifts += 1
        values[gap] = current
    return shifts


numbers = [5, 2, 4, 6, 1]
assert insertion_sort(numbers) == 6
assert numbers == [1, 2, 4, 5, 6]
assert insertion_sort([1, 2, 3]) == 0
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Inserts each item into the sorted part before it. */
void insertion_sort(int *values, size_t count) {
    for (size_t index = 1; index < count; index++) {
        int current = values[index];
        size_t gap = index;
        for (; gap > 0 && values[gap - 1] > current; gap--) values[gap] = values[gap - 1];
        values[gap] = current;
    }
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
    insertion_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    insertion_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Inserts each item into the sorted part before it.
void insertion_sort(std::vector<int>& values) {
    for (std::size_t index = 1; index < values.size(); ++index) {
        int current = values[index];
        std::size_t gap = index;
        for (; gap > 0 && values[gap - 1] > current; --gap) values[gap] = values[gap - 1];
        values[gap] = current;
    }
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    insertion_sort(values);
    insertion_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.InsertionSort(values);
Sorter.InsertionSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Inserts each item into the sorted part before it.
    public static void InsertionSort(int[] values)
    {
        for (var index = 1; index < values.Length; index++)
        {
            var current = values[index];
            var gap = index;
            for (; gap > 0 && values[gap - 1] > current; gap--) values[gap] = values[gap - 1];
            values[gap] = current;
        }
    }
}
```

### Go

```go
package main

import "slices"

// insertionSort inserts each item into the sorted part before it.
func insertionSort(values []int) {
	for index, current := range values {
		gap := index
		for ; gap > 0 && values[gap-1] > current; gap-- {
			values[gap] = values[gap-1]
		}
		values[gap] = current
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	insertionSort(values)
	insertionSort(nil)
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
    /** Inserts each item into the sorted part before it. */
    static void insertionSort(int[] values) {
        for (int index = 1; index < values.length; index++) {
            int current = values[index];
            int gap = index;
            for (; gap > 0 && values[gap - 1] > current; gap--) values[gap] = values[gap - 1];
            values[gap] = current;
        }
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        insertionSort(values);
        insertionSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Inserts each item into the sorted part before it. */
function insertionSort(values) {
  for (let index = 1; index < values.length; index += 1) {
    const current = values[index];
    let gap = index;
    for (; gap > 0 && values[gap - 1] > current; gap -= 1) values[gap] = values[gap - 1];
    values[gap] = current;
  }
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
insertionSort(values);
insertionSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Inserts each item into the sorted part before it.
fn insertion_sort(values: &mut [i32]) {
    for index in 1..values.len() {
        let current = values[index];
        let mut gap = index;
        while gap > 0 && values[gap - 1] > current {
            values[gap] = values[gap - 1];
            gap -= 1;
        }
        values[gap] = current;
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    insertion_sort(&mut values);
    insertion_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Binary insertion sort**: finds the place with binary search, so O(n log n) comparisons, but still O(n^2) shifts.
- **Shell sort**: runs insertion sort over items far apart first, which removes many inversions at once.
- **On linked lists**: inserting needs no shifting, but finding the place is still O(n).
- **Hybrid sorts**: Timsort, introsort and many merge sorts switch to it for small parts.

## When to use / signals in a problem

- Small arrays, up to a few dozen items.
- Data that is almost sorted.
- Items arriving one at a time that must stay sorted.

## Pitfalls

- Using `>=` in the while condition breaks stability.
- Checking `values[gap - 1]` before `gap > 0`. In Python, index -1 silently reads the last item.
- Forgetting to save the current item before shifting over it.

## Notes

It beats O(n log n) sorts on small inputs because its inner loop is simple, uses neighbouring memory, and has no recursion or extra array. This is why library sorts use it as the final stage.
