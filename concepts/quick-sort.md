---
slug: quick-sort
kind: concept
title: Quick sort
summary: Partitions items around a pivot and sorts each side recursively; O(n log n) on average with small constants.
type: algorithm
aliases: [quicksort, partition-exchange sort]
complexity:
  best: {time: "O(n log n)", space: "O(log n)"}
  average: {time: "O(n log n)", space: "O(log n)"}
  worst: {time: "O(n^2)", space: "O(log n)"}
prerequisites: [divide-and-conquer]
related: [merge-sort]
tags: [sorting, divide-and-conquer, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To line people up by height, pick one person. Everyone shorter stands to the left and everyone taller to the right. That person is now in the final place. Repeat with each side.

## How it works

**Partition** does the real work: choose a pivot and rearrange so that smaller items come before it and larger ones after. Nothing needs combining afterwards.

**Lomuto partition** uses the last item as the pivot. `boundary` marks where the next smaller item goes. Partitioning `[7, 2, 9, 4, 5]` with pivot 5:

| Item read | Action | Array | boundary |
| --- | --- | --- | --- |
| 7 | not smaller | 7 2 9 4 5 | 0 |
| 2 | swap with index 0 | 2 7 9 4 5 | 1 |
| 9 | not smaller | 2 7 9 4 5 | 1 |
| 4 | swap with index 1 | 2 4 9 7 5 | 2 |
| end | swap pivot with index 2 | 2 4 5 7 9 | 2 |

**Hoare partition** moves two indexes inwards and swaps pairs that are on the wrong sides. It makes about three times fewer swaps on random data.

**Three-way partition** makes three groups: smaller, equal, larger. It is the right choice when there are many duplicates, because the equal group is finished at once.

## Operations and complexity

| Case | When | Time |
| --- | --- | --- |
| best | pivot is always the median | O(n log n) |
| average | random order or random pivot | O(n log n), about 1.39 n log2 n comparisons |
| worst | pivot is always the smallest or largest | O(n^2) |

Even a constant split such as 90 to 10 at every level gives O(n log n), only with a deeper tree.

The stack uses O(log n) if you recurse into the smaller side and loop over the larger one. Without this, the worst case is O(n).

Stable: no. In place: yes.

## Implementation

```python
"""Quick sort with a random pivot and three-way partitioning."""

import random


def partition_three_way(values, low, high):
    """Partition values[low..high] around a random pivot.

    Return (first, last), the range now holding the items equal to the pivot.
    """
    pivot = values[random.randint(low, high)]
    smaller_end, index, larger_start = low, low, high
    while index <= larger_start:
        if values[index] < pivot:
            values[smaller_end], values[index] = values[index], values[smaller_end]
            smaller_end += 1
            index += 1
        elif values[index] > pivot:
            values[index], values[larger_start] = values[larger_start], values[index]
            larger_start -= 1  # the item swapped in has not been checked yet
        else:
            index += 1
    return smaller_end, larger_start


def quick_sort(values, low=0, high=None):
    """Sort values[low..high] in place; by default the whole list."""
    if high is None:
        high = len(values) - 1
    while low < high:
        first, last = partition_three_way(values, low, high)
        if first - low < high - last:  # recurse into the smaller side only
            quick_sort(values, low, first - 1)
            low = last + 1
        else:
            quick_sort(values, last + 1, high)
            high = first - 1


for sample in ([7, 2, 9, 4, 5], [], [1], [3, 3, 3, 3], list(range(5000)), [2, 1] * 500):
    expected = sorted(sample)
    quick_sort(sample)
    assert sample == expected
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Swaps two items. */
static void swap(int *first, int *second) {
    int saved = *first;
    *first = *second;
    *second = saved;
}

/* Quick sort with a random pivot and three-way partitioning. */
void quick_sort(int *values, size_t count) {
    if (count < 2) return;
    int pivot = values[(size_t)rand() % count];
    size_t smaller = 0, index = 0, larger = count; /* [smaller, index) equals the pivot */
    while (index < larger) {
        if (values[index] < pivot) swap(&values[smaller++], &values[index++]);
        else if (values[index] > pivot) swap(&values[index], &values[--larger]);
        else index++;
    }
    quick_sort(values, smaller);
    quick_sort(values + larger, count - larger);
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
    quick_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    quick_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

using Position = std::vector<int>::iterator;

/// Sorts [begin, end) around the middle item as pivot, in three groups.
void sort_range(Position begin, Position end) {
    if (end - begin < 2) return;
    int pivot = begin[(end - begin) / 2];
    auto equal = std::partition(begin, end, [pivot](int value) { return value < pivot; });
    auto larger = std::partition(equal, end, [pivot](int value) { return value == pivot; });
    sort_range(begin, equal);
    sort_range(larger, end);
}

/// Quick sort. Choose the pivot at random if the input may be hostile.
void quick_sort(std::vector<int>& values) {
    sort_range(values.begin(), values.end());
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    quick_sort(values);
    quick_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.QuickSort(values);
Sorter.QuickSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Quick sort with a random pivot and three-way partitioning.
    public static void QuickSort(Span<int> values)
    {
        if (values.Length < 2) return;
        var pivot = values[Random.Shared.Next(values.Length)];
        int smaller = 0, index = 0, larger = values.Length; // [smaller, index) equals the pivot
        while (index < larger)
        {
            if (values[index] < pivot) Swap(values, smaller++, index++);
            else if (values[index] > pivot) Swap(values, index, --larger);
            else index++;
        }
        QuickSort(values[..smaller]);
        QuickSort(values[larger..]);
    }

    // Exchanges two items.
    private static void Swap(Span<int> values, int first, int second) =>
        (values[first], values[second]) = (values[second], values[first]);
}
```

### Go

```go
package main

import "slices"

// quickSort uses the middle item as pivot and three-way partitioning.
func quickSort(values []int) {
	if len(values) < 2 {
		return
	}
	pivot := values[len(values)/2]
	smaller, index, larger := 0, 0, len(values) // [smaller, index) equals the pivot
	for index < larger {
		switch {
		case values[index] < pivot:
			values[smaller], values[index] = values[index], values[smaller]
			smaller++
			index++
		case values[index] > pivot:
			larger--
			values[index], values[larger] = values[larger], values[index]
		default:
			index++
		}
	}
	quickSort(values[:smaller])
	quickSort(values[larger:])
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	quickSort(values)
	quickSort(nil)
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
    /** Sorts the whole array with quick sort. */
    static void quickSort(int[] values) {
        sortRange(values, 0, values.length);
    }

    /** Sorts values[low..high) around the middle item, with three-way partitioning. */
    private static void sortRange(int[] values, int low, int high) {
        if (high - low < 2) return;
        int pivot = values[(low + high) >>> 1];
        int smaller = low;
        int index = low;
        int larger = high; // [smaller, index) equals the pivot
        while (index < larger) {
            if (values[index] < pivot) swap(values, smaller++, index++);
            else if (values[index] > pivot) swap(values, index, --larger);
            else index++;
        }
        sortRange(values, low, smaller);
        sortRange(values, larger, high);
    }

    /** Exchanges two items. */
    private static void swap(int[] values, int first, int second) {
        int saved = values[first];
        values[first] = values[second];
        values[second] = saved;
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        quickSort(values);
        quickSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Quick sort of values[low..high) around the middle item, with three-way partitioning. */
function quickSort(values, low = 0, high = values.length) {
  if (high - low < 2) return;
  const pivot = values[(low + high) >> 1];
  const swap = (first, second) => {
    [values[first], values[second]] = [values[second], values[first]];
  };
  let smaller = low;
  let index = low;
  let larger = high; // [smaller, index) equals the pivot
  while (index < larger) {
    if (values[index] < pivot) swap(smaller++, index++);
    else if (values[index] > pivot) swap(index, --larger);
    else index += 1;
  }
  quickSort(values, low, smaller);
  quickSort(values, larger, high);
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
quickSort(values);
quickSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Quick sort around the middle item, with three-way partitioning.
fn quick_sort(values: &mut [i32]) {
    if values.len() < 2 {
        return;
    }
    let pivot = values[values.len() / 2];
    let (mut smaller, mut index, mut larger) = (0, 0, values.len()); // [smaller, index) equals the pivot
    while index < larger {
        if values[index] < pivot {
            values.swap(smaller, index);
            smaller += 1;
            index += 1;
        } else if values[index] > pivot {
            larger -= 1;
            values.swap(index, larger);
        } else {
            index += 1;
        }
    }
    quick_sort(&mut values[..smaller]);
    quick_sort(&mut values[larger..]);
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    quick_sort(&mut values);
    quick_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Median of three**: the pivot is the median of the first, middle and last items. Handles sorted input well.
- **Introsort**: switches to heap sort when the recursion gets too deep, so the worst case is O(n log n). Commonly used for `std::sort` in C++.
- **Dual-pivot**: two pivots and three parts. Used by Java for primitive arrays.
- **Quickselect**: follows only one side to find the k-th smallest in O(n) on average.

## When to use / signals in a problem

- General sorting in memory when stability is not needed.
- "Partition", "k-th smallest", or the Dutch national flag problem (sorting only 0s, 1s and 2s).
- Avoid the simple version when an attacker can choose the input.

## Pitfalls

- First or last item as pivot on sorted input gives O(n^2).
- Two-way partitioning with many equal items is also O(n^2) with Lomuto.
- In the three-way version, advancing `index` after swapping with the right side skips an unchecked item.
- With Hoare partition, the pivot is not necessarily in its final place, so the recursive ranges are different from Lomuto's.
- Expecting stability.

## Notes

For exams: in the worst case the recurrence is T(n) = T(n - 1) + O(n) = O(n^2). If the pivot is always the exact median, found in O(n), the recurrence is T(n) = 2T(n/2) + O(n) = O(n log n), even in the worst case.
