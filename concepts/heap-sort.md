---
slug: heap-sort
kind: concept
title: Heap sort
summary: Builds a max-heap and repeatedly moves the largest item to the end, giving O(n log n) in place.
type: algorithm
aliases: [heapsort]
complexity:
  best: {time: "O(n log n)", space: "O(1)"}
  average: {time: "O(n log n)", space: "O(1)"}
  worst: {time: "O(n log n)", space: "O(1)"}
prerequisites: [heap]
related: [selection-sort, quick-sort, merge-sort]
tags: [sorting, heaps]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Selection sort spends O(n) finding the next largest item. A heap finds it in O(log n). Heap sort is selection sort with a better way to select.

## How it works

1. Turn the array into a max-heap in O(n). The largest item is now at index 0.
2. Swap index 0 with the last item of the heap. That item is now in its final place.
3. Shrink the heap by one and sift the new root down.
4. Repeat until the heap has one item.

Sorting `[4, 10, 3, 5, 1]`; the part after `|` is finished:

```text
build       10  5  3  4  1
swap 10      5  4  3  1 | 10
swap 5       4  1  3 | 5  10
swap 4       3  1 | 4  5  10
swap 3       1 | 3  4  5  10
```

Each line shows the array after the swap and the sift down.

**Why a max-heap for ascending order?** The largest item belongs at the end, which is exactly the slot that the shrinking heap frees.

## Operations and complexity

| Step | Time |
| --- | --- |
| build the heap | O(n) |
| n - 1 removals | O(log n) each |
| total | O(n log n) in every case with distinct items |

If all items are equal, no sift moves anything, and it runs in O(n).

Stable: no. In place: yes. Adaptive: no.

| Compared with | Better | Worse |
| --- | --- | --- |
| quick sort | no O(n^2) worst case | slower on average, because it jumps around in memory |
| merge sort | O(1) extra space | not stable |

## Implementation

```python
"""Heap sort."""


def sift_down(values, root, size):
    """Move values[root] down until it is not smaller than its children in values[:size]."""
    while True:
        largest = root
        for child in (2 * root + 1, 2 * root + 2):
            if child < size and values[child] > values[largest]:
                largest = child
        if largest == root:
            return
        values[root], values[largest] = values[largest], values[root]
        root = largest


def heap_sort(values):
    """Sort values in place in ascending order."""
    size = len(values)
    for root in reversed(range(size // 2)):
        sift_down(values, root, size)
    for end in range(size - 1, 0, -1):
        values[0], values[end] = values[end], values[0]
        sift_down(values, 0, end)


for sample in ([4, 10, 3, 5, 1], [], [1], [2, 2, 1, 1], list(range(100, 0, -1))):
    expected = sorted(sample)
    heap_sort(sample)
    assert sample == expected
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Moves values[root] down until it is not smaller than its children in values[0..size). */
static void sift_down(int *values, size_t root, size_t size) {
    for (size_t child; (child = 2 * root + 1) < size; root = child) {
        if (child + 1 < size && values[child + 1] > values[child]) child++;
        if (values[root] >= values[child]) return;
        int saved = values[root];
        values[root] = values[child];
        values[child] = saved;
    }
}

/* Builds a max-heap, then moves the largest item to the end again and again. */
void heap_sort(int *values, size_t count) {
    for (size_t root = count / 2; root-- > 0;) sift_down(values, root, count);
    for (size_t end = count; end-- > 1;) {
        int largest = values[0];
        values[0] = values[end];
        values[end] = largest;
        sift_down(values, 0, end);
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
    heap_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    heap_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Moves values[root] down until it is not smaller than its children in values[0..size).
void sift_down(std::vector<int>& values, std::size_t root, std::size_t size) {
    for (std::size_t child; (child = 2 * root + 1) < size; root = child) {
        if (child + 1 < size && values[child + 1] > values[child]) ++child;
        if (values[root] >= values[child]) return;
        std::swap(values[root], values[child]);
    }
}

/// Builds a max-heap, then moves the largest item to the end again and again.
void heap_sort(std::vector<int>& values) {
    for (std::size_t root = values.size() / 2; root-- > 0;) sift_down(values, root, values.size());
    for (std::size_t end = values.size(); end-- > 1;) {
        std::swap(values[0], values[end]);
        sift_down(values, 0, end);
    }
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    heap_sort(values);
    heap_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.HeapSort(values);
Sorter.HeapSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Builds a max-heap, then moves the largest item to the end again and again.
    public static void HeapSort(int[] values)
    {
        for (var root = values.Length / 2 - 1; root >= 0; root--) SiftDown(values, root, values.Length);
        for (var end = values.Length - 1; end > 0; end--)
        {
            (values[0], values[end]) = (values[end], values[0]);
            SiftDown(values, 0, end);
        }
    }

    // Moves values[root] down until it is not smaller than its children in values[0..size).
    private static void SiftDown(int[] values, int root, int size)
    {
        while (2 * root + 1 < size)
        {
            var child = 2 * root + 1;
            if (child + 1 < size && values[child + 1] > values[child]) child++;
            if (values[root] >= values[child]) return;
            (values[root], values[child]) = (values[child], values[root]);
            root = child;
        }
    }
}
```

### Go

```go
package main

import "slices"

// siftDown moves values[root] down until it is not smaller than its children.
func siftDown(values []int, root int) {
	for 2*root+1 < len(values) {
		child := 2*root + 1
		if child+1 < len(values) && values[child+1] > values[child] {
			child++
		}
		if values[root] >= values[child] {
			return
		}
		values[root], values[child] = values[child], values[root]
		root = child
	}
}

// heapSort builds a max-heap, then moves the largest item to the end again and again.
func heapSort(values []int) {
	for root := len(values)/2 - 1; root >= 0; root-- {
		siftDown(values, root)
	}
	for end := len(values) - 1; end > 0; end-- {
		values[0], values[end] = values[end], values[0]
		siftDown(values[:end], 0)
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	heapSort(values)
	heapSort(nil)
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
    /** Builds a max-heap, then moves the largest item to the end again and again. */
    static void heapSort(int[] values) {
        for (int root = values.length / 2 - 1; root >= 0; root--) siftDown(values, root, values.length);
        for (int end = values.length - 1; end > 0; end--) {
            swap(values, 0, end);
            siftDown(values, 0, end);
        }
    }

    /** Moves values[root] down until it is not smaller than its children in values[0..size). */
    private static void siftDown(int[] values, int root, int size) {
        while (2 * root + 1 < size) {
            int child = 2 * root + 1;
            if (child + 1 < size && values[child + 1] > values[child]) child++;
            if (values[root] >= values[child]) return;
            swap(values, root, child);
            root = child;
        }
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
        heapSort(values);
        heapSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Moves values[root] down until it is not smaller than its children in values[0..size). */
function siftDown(values, root, size) {
  while (2 * root + 1 < size) {
    let child = 2 * root + 1;
    if (child + 1 < size && values[child + 1] > values[child]) child += 1;
    if (values[root] >= values[child]) return;
    [values[root], values[child]] = [values[child], values[root]];
    root = child;
  }
}

/** Builds a max-heap, then moves the largest item to the end again and again. */
function heapSort(values) {
  for (let root = (values.length >> 1) - 1; root >= 0; root -= 1) siftDown(values, root, values.length);
  for (let end = values.length - 1; end > 0; end -= 1) {
    [values[0], values[end]] = [values[end], values[0]];
    siftDown(values, 0, end);
  }
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
heapSort(values);
heapSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Moves values[root] down until it is not smaller than its children.
fn sift_down(values: &mut [i32], mut root: usize) {
    while 2 * root + 1 < values.len() {
        let mut child = 2 * root + 1;
        if child + 1 < values.len() && values[child + 1] > values[child] {
            child += 1;
        }
        if values[root] >= values[child] {
            return;
        }
        values.swap(root, child);
        root = child;
    }
}

/// Builds a max-heap, then moves the largest item to the end again and again.
fn heap_sort(values: &mut [i32]) {
    for root in (0..values.len() / 2).rev() {
        sift_down(values, root);
    }
    for end in (1..values.len()).rev() {
        values.swap(0, end);
        sift_down(&mut values[..end], 0);
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    heap_sort(&mut values);
    heap_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Bottom-up heap sort**: sifts to a leaf first and then climbs back, using fewer comparisons.
- **Partial heap sort**: stop after k removals to get the k largest in O(n + k log n).
- **Smoothsort**: close to O(n) on nearly sorted data, but complicated.
- **Introsort**: uses heap sort as the safe fallback for quick sort.

## When to use / signals in a problem

- Little memory and a guaranteed O(n log n), as in embedded or real-time systems.
- You need only the largest or smallest few items in order.

## Pitfalls

- Passing the full size to `sift_down` during removals, which pulls finished items back into the heap.
- Building with a min-heap, which gives descending order.
- Building from index 0 upwards with sift down. It must go from the last parent back to the root.

## Notes

Exams often ask for the array after building the heap. Do it from the last non-leaf, index n // 2 - 1, back to 0. Inserting items one at a time can give a different, but also valid, heap.
