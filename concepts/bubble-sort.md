---
slug: bubble-sort
kind: concept
title: Bubble sort
summary: Repeatedly swaps neighbours that are in the wrong order, so the largest remaining item moves to the end each pass.
type: algorithm
aliases: [sinking sort]
complexity:
  best: {time: "O(n)", space: "O(1)"}
  average: {time: "O(n^2)", space: "O(1)"}
  worst: {time: "O(n^2)", space: "O(1)"}
prerequisites: [arrays, complexity-analysis]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

People in a line compare heights with the person next to them and swap if the taller one is in front. After one walk along the line, the tallest person is at the end.

## How it works

Pass over the array, comparing each pair of neighbours and swapping when the left one is larger. After pass k, the k largest items are in their final places, so each pass can stop earlier. If a pass makes no swap, the array is sorted.

Sorting `[5, 1, 4, 2]`:

| Pass | Array after the pass | Swaps |
| --- | --- | --- |
| 1 | 1 4 2 5 | 3 |
| 2 | 1 2 4 5 | 1 |
| 3 | 1 2 4 5 | 0, so stop |

## Operations and complexity

| Case | Comparisons | Swaps |
| --- | --- | --- |
| best: already sorted, with early exit | n - 1 | 0 |
| average | about n^2/2 | n(n - 1)/4 |
| worst: reversed | n(n - 1)/2 | n(n - 1)/2 |

Each swap of neighbours removes exactly one **inversion** (a pair in the wrong order). So the number of swaps equals the number of inversions.

Stable: yes. In place: yes. Adaptive: yes, with the early exit.

## Implementation

```python
"""Bubble sort with early exit."""


def bubble_sort(values):
    """Sort values in place and return the number of swaps (the inversions)."""
    swaps = 0
    for end in range(len(values) - 1, 0, -1):
        swapped = False
        for index in range(end):
            if values[index] > values[index + 1]:
                values[index], values[index + 1] = values[index + 1], values[index]
                swaps += 1
                swapped = True
        if not swapped:
            break
    return swaps


numbers = [5, 1, 4, 2]
assert bubble_sort(numbers) == 4
assert numbers == [1, 2, 4, 5]
assert bubble_sort([1, 2, 3]) == 0
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Swaps neighbours until a pass makes no swap. */
void bubble_sort(int *values, size_t count) {
    for (size_t end = count; end > 1; end--) {
        int swapped = 0;
        for (size_t index = 1; index < end; index++) {
            if (values[index - 1] <= values[index]) continue;
            int saved = values[index];
            values[index] = values[index - 1];
            values[index - 1] = saved;
            swapped = 1;
        }
        if (!swapped) return;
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
    bubble_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    bubble_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Swaps neighbours until a pass makes no swap.
void bubble_sort(std::vector<int>& values) {
    bool swapped = true;
    for (std::size_t end = values.size(); swapped && end > 1; --end) {
        swapped = false;
        for (std::size_t index = 1; index < end; ++index) {
            if (values[index - 1] > values[index]) {
                std::swap(values[index - 1], values[index]);
                swapped = true;
            }
        }
    }
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    bubble_sort(values);
    bubble_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.BubbleSort(values);
Sorter.BubbleSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Swaps neighbours until a pass makes no swap.
    public static void BubbleSort(int[] values)
    {
        var swapped = true;
        for (var end = values.Length; swapped && end > 1; end--)
        {
            swapped = false;
            for (var index = 1; index < end; index++)
            {
                if (values[index - 1] <= values[index]) continue;
                (values[index - 1], values[index]) = (values[index], values[index - 1]);
                swapped = true;
            }
        }
    }
}
```

### Go

```go
package main

import "slices"

// bubbleSort swaps neighbours until a pass makes no swap.
func bubbleSort(values []int) {
	swapped := true
	for end := len(values); swapped && end > 1; end-- {
		swapped = false
		for index := 1; index < end; index++ {
			if values[index-1] > values[index] {
				values[index-1], values[index] = values[index], values[index-1]
				swapped = true
			}
		}
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	bubbleSort(values)
	bubbleSort(nil)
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
    /** Swaps neighbours until a pass makes no swap. */
    static void bubbleSort(int[] values) {
        boolean swapped = true;
        for (int end = values.length; swapped && end > 1; end--) {
            swapped = false;
            for (int index = 1; index < end; index++) {
                if (values[index - 1] <= values[index]) continue;
                int saved = values[index];
                values[index] = values[index - 1];
                values[index - 1] = saved;
                swapped = true;
            }
        }
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        bubbleSort(values);
        bubbleSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Swaps neighbours until a pass makes no swap. */
function bubbleSort(values) {
  let swapped = true;
  for (let end = values.length; swapped && end > 1; end -= 1) {
    swapped = false;
    for (let index = 1; index < end; index += 1) {
      if (values[index - 1] > values[index]) {
        [values[index - 1], values[index]] = [values[index], values[index - 1]];
        swapped = true;
      }
    }
  }
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
bubbleSort(values);
bubbleSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Swaps neighbours until a pass makes no swap.
fn bubble_sort(values: &mut [i32]) {
    for end in (2..=values.len()).rev() {
        let mut swapped = false;
        for index in 1..end {
            if values[index - 1] > values[index] {
                values.swap(index - 1, index);
                swapped = true;
            }
        }
        if !swapped {
            return;
        }
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    bubble_sort(&mut values);
    bubble_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Shrinking boundary**: remember the last swap position. Everything after it is sorted.
- **Cocktail shaker sort**: alternates direction, which helps small items stuck near the end.
- **Comb sort**: compares items far apart first, then closes the gap.
- **Odd-even sort**: compares odd and even pairs in turn, which suits parallel hardware.

## When to use / signals in a problem

- Teaching, and questions about adjacent swaps or inversions.
- Checking whether data is already sorted.
- For real small inputs, insertion sort does less work.

## Pitfalls

- Without the early exit, the best case is O(n^2) as well.
- Using `>=` in the comparison breaks stability, and equal neighbours would swap for ever in a loop that runs until no swaps happen.
- Going one index too far, because the loop reads `index + 1`.

## Notes

The minimum number of adjacent swaps needed to sort an array is its number of inversions. For large n, count them with a modified merge sort in O(n log n).
