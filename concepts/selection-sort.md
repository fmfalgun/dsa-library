---
slug: selection-sort
kind: concept
title: Selection sort
summary: Finds the smallest remaining item and swaps it into the next position, using at most n - 1 swaps.
type: algorithm
aliases: [select sort]
complexity:
  best: {time: "O(n^2)", space: "O(1)"}
  average: {time: "O(n^2)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
related: [bubble-sort]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Lay your cards on the table. Pick the smallest and put it first. Pick the smallest of the rest and put it second. Continue until none are left.

## How it works

The array has a sorted front part and an unsorted rest. In each round, scan the rest for its minimum and swap it with the first unsorted item.

Sorting `[29, 10, 14, 37, 13]`:

| Round | Minimum of the rest | Array after the swap |
| --- | --- | --- |
| 1 | 10 | 10 29 14 37 13 |
| 2 | 13 | 10 13 14 37 29 |
| 3 | 14 | 10 13 14 37 29 |
| 4 | 29 | 10 13 14 29 37 |

**Invariant**: after round k, the first k items are the k smallest, in order.

## Operations and complexity

It always makes (n - 1) + (n - 2) + ... + 1 = n(n - 1)/2 comparisons, even on sorted input. It makes at most n - 1 swaps.

Stable: no, in the usual swap version. In place: yes. Adaptive: no.

**Why it is not stable.** In `[2a, 2b, 1]`, the first round swaps 2a with 1, giving `[1, 2b, 2a]`. The two equal items changed order.

## Implementation

```python
"""Selection sort."""


def selection_sort(values):
    """Sort values in place and return the number of swaps made."""
    swaps = 0
    for start in range(len(values) - 1):
        smallest = start
        for index in range(start + 1, len(values)):
            if values[index] < values[smallest]:
                smallest = index
        if smallest != start:
            values[start], values[smallest] = values[smallest], values[start]
            swaps += 1
    return swaps


numbers = [29, 10, 14, 37, 13]
assert selection_sort(numbers) == 3
assert numbers == [10, 13, 14, 29, 37]
assert selection_sort([1, 2, 3]) == 0
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Swaps the smallest remaining item into each position in turn. */
void selection_sort(int *values, size_t count) {
    for (size_t start = 0; start + 1 < count; start++) {
        size_t smallest = start;
        for (size_t index = start + 1; index < count; index++)
            if (values[index] < values[smallest]) smallest = index;
        int saved = values[start];
        values[start] = values[smallest];
        values[smallest] = saved;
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
    selection_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    selection_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Swaps the smallest remaining item into each position in turn.
void selection_sort(std::vector<int>& values) {
    for (auto start = values.begin(); start != values.end(); ++start)
        std::iter_swap(start, std::min_element(start, values.end()));
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    selection_sort(values);
    selection_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.SelectionSort(values);
Sorter.SelectionSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Swaps the smallest remaining item into each position in turn.
    public static void SelectionSort(int[] values)
    {
        for (var start = 0; start < values.Length - 1; start++)
        {
            var smallest = start;
            for (var index = start + 1; index < values.Length; index++)
                if (values[index] < values[smallest]) smallest = index;
            (values[start], values[smallest]) = (values[smallest], values[start]);
        }
    }
}
```

### Go

```go
package main

import "slices"

// selectionSort swaps the smallest remaining item into each position in turn.
func selectionSort(values []int) {
	for start := range values {
		smallest := start
		for index := start + 1; index < len(values); index++ {
			if values[index] < values[smallest] {
				smallest = index
			}
		}
		values[start], values[smallest] = values[smallest], values[start]
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	selectionSort(values)
	selectionSort(nil)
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
    /** Swaps the smallest remaining item into each position in turn. */
    static void selectionSort(int[] values) {
        for (int start = 0; start < values.length - 1; start++) {
            int smallest = start;
            for (int index = start + 1; index < values.length; index++) {
                if (values[index] < values[smallest]) smallest = index;
            }
            int saved = values[start];
            values[start] = values[smallest];
            values[smallest] = saved;
        }
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        selectionSort(values);
        selectionSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Swaps the smallest remaining item into each position in turn. */
function selectionSort(values) {
  for (let start = 0; start < values.length - 1; start += 1) {
    let smallest = start;
    for (let index = start + 1; index < values.length; index += 1) {
      if (values[index] < values[smallest]) smallest = index;
    }
    [values[start], values[smallest]] = [values[smallest], values[start]];
  }
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
selectionSort(values);
selectionSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Swaps the smallest remaining item into each position in turn.
fn selection_sort(values: &mut [i32]) {
    for start in 0..values.len() {
        let mut smallest = start;
        for index in start + 1..values.len() {
            if values[index] < values[smallest] {
                smallest = index;
            }
        }
        values.swap(start, smallest);
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    selection_sort(&mut values);
    selection_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Heap sort**: the same idea, but a heap finds the next item in O(log n) instead of O(n).
- **Double selection**: finds the minimum and maximum in each round.
- **Stable version**: inserts the minimum and shifts the others, which costs more writes.
- **Cycle sort**: makes the fewest possible writes to the array.

## When to use / signals in a problem

- Writing is much more expensive than reading, as with some flash memory.
- Only the first k sorted items are needed and k is small: stop after k rounds, for O(n * k).
- Otherwise insertion sort is usually better for small inputs.

## Pitfalls

- Swapping inside the inner loop. Remember the index, and swap once per round.
- Expecting sorted input to be faster. It is not.
- Assuming it is stable.

## Notes

A common exam question asks which simple sort makes the fewest swaps in the worst case: selection sort, with at most n - 1. Another asks which has the same number of comparisons for every input: also selection sort.
