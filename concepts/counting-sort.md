---
slug: counting-sort
kind: concept
title: Counting sort
summary: Sorts integers from a small range by counting each value, in O(n + k) without comparisons.
type: algorithm
aliases: [ultra sort]
complexity:
  best: {time: "O(n + k)", space: "O(n + k)"}
  average: {time: "O(n + k)", space: "O(n + k)"}
  worst: {time: "O(n + k)", space: "O(n + k)"}
prerequisites: [arrays, complexity-analysis]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To sort exam papers marked 0 to 10, make 11 piles. You never compare two papers. You just drop each one on its pile and then stack the piles in order.

## How it works

Let k be the size of the key range.

1. Count how often each key appears.
2. Turn counts into starting positions: a key starts after all smaller keys.
3. Walk through the input in order and put each item at its key's position, then move that position on by one.

Sorting `[2, 5, 3, 0, 2, 3, 0, 3]`:

| Key | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| count | 2 | 0 | 2 | 3 | 0 | 1 |
| start | 0 | 2 | 2 | 4 | 7 | 7 |

Result: `[0, 0, 2, 2, 3, 3, 3, 5]`.

**Why it beats O(n log n).** That lower bound applies to sorts that only compare items. Counting sort uses the key as an array index, which gives more information than one comparison.

## Operations and complexity

| Step | Time |
| --- | --- |
| counting | O(n) |
| starting positions | O(k) |
| placing | O(n) |
| total | O(n + k) |

Space is O(n + k). When k = O(n), the sort is linear. When k is about n^2, it is worse than merge sort.

Stable: yes, as written. In place: no.

## Implementation

```python
"""Stable counting sort for items with small integer keys."""


def counting_sort(items, key=lambda item: item):
    """Return items sorted by key(item), an integer; equal keys keep their order."""
    if not items:
        return []
    keys = [key(item) for item in items]
    lowest = min(keys)
    counts = [0] * (max(keys) - lowest + 1)
    for item_key in keys:
        counts[item_key - lowest] += 1

    starts, total = [], 0
    for count in counts:
        starts.append(total)
        total += count

    result = [None] * len(items)
    for item, item_key in zip(items, keys):
        result[starts[item_key - lowest]] = item
        starts[item_key - lowest] += 1
    return result


assert counting_sort([2, 5, 3, 0, 2, 3, 0, 3]) == [0, 0, 2, 2, 3, 3, 3, 5]
assert counting_sort([-3, 4, -3, 0]) == [-3, -3, 0, 4]
people = [("Asha", 2), ("Ben", 1), ("Chen", 2), ("Dev", 1)]
assert counting_sort(people, key=lambda person: person[1]) == [("Ben", 1), ("Dev", 1), ("Asha", 2), ("Chen", 2)]
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Counts each value and writes the values back in order. Aborts when out of memory. */
void counting_sort(int *values, size_t count) {
    if (count == 0) return;
    int lowest = values[0], highest = values[0];
    for (size_t index = 1; index < count; index++) {
        if (values[index] < lowest) lowest = values[index];
        if (values[index] > highest) highest = values[index];
    }
    size_t *counts = calloc((size_t)(highest - lowest) + 1, sizeof *counts);
    if (counts == NULL) abort();
    for (size_t index = 0; index < count; index++) counts[values[index] - lowest]++;
    size_t out = 0;
    for (int value = lowest; value <= highest; value++)
        for (size_t left = counts[value - lowest]; left > 0; left--) values[out++] = value;
    free(counts);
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
    counting_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    counting_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Counts each value and writes the values back in order.
void counting_sort(std::vector<int>& values) {
    if (values.empty()) return;
    auto [lowest, highest] = std::minmax_element(values.begin(), values.end());
    const int offset = *lowest;
    std::vector<int> counts(*highest - offset + 1);
    for (int value : values) ++counts[value - offset];
    auto out = values.begin();
    for (std::size_t key = 0; key < counts.size(); ++key)
        out = std::fill_n(out, counts[key], static_cast<int>(key) + offset);
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    counting_sort(values);
    counting_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.CountingSort(values);
Sorter.CountingSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Counts each value and writes the values back in order.
    public static void CountingSort(int[] values)
    {
        if (values.Length == 0) return;
        var lowest = values.Min();
        var counts = new int[values.Max() - lowest + 1];
        foreach (var value in values) counts[value - lowest]++;
        var next = 0;
        for (var key = 0; key < counts.Length; key++)
        {
            Array.Fill(values, key + lowest, next, counts[key]);
            next += counts[key];
        }
    }
}
```

### Go

```go
package main

import "slices"

// countingSort counts each value and writes the values back in order.
func countingSort(values []int) {
	if len(values) == 0 {
		return
	}
	lowest := slices.Min(values)
	counts := make([]int, slices.Max(values)-lowest+1)
	for _, value := range values {
		counts[value-lowest]++
	}
	next := 0
	for key, count := range counts {
		for range count {
			values[next] = key + lowest
			next++
		}
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	countingSort(values)
	countingSort(nil)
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
    /** Counts each value and writes the values back in order. */
    static void countingSort(int[] values) {
        if (values.length == 0) return;
        int lowest = Arrays.stream(values).min().getAsInt();
        int highest = Arrays.stream(values).max().getAsInt();
        int[] counts = new int[highest - lowest + 1];
        for (int value : values) counts[value - lowest]++;
        int next = 0;
        for (int key = 0; key < counts.length; key++) {
            Arrays.fill(values, next, next + counts[key], key + lowest);
            next += counts[key];
        }
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        countingSort(values);
        countingSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Counts each value and writes the values back in order. */
function countingSort(values) {
  if (values.length === 0) return;
  const lowest = values.reduce((first, second) => Math.min(first, second));
  const highest = values.reduce((first, second) => Math.max(first, second));
  const counts = new Array(highest - lowest + 1).fill(0);
  for (const value of values) counts[value - lowest] += 1;
  let next = 0;
  counts.forEach((count, key) => {
    values.fill(key + lowest, next, next + count);
    next += count;
  });
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
countingSort(values);
countingSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Counts each value and writes the values back in order.
fn counting_sort(values: &mut [i32]) {
    let (Some(&lowest), Some(&highest)) = (values.iter().min(), values.iter().max()) else {
        return; // nothing to sort
    };
    let mut counts = vec![0usize; (highest - lowest) as usize + 1];
    for &value in values.iter() {
        counts[(value - lowest) as usize] += 1;
    }
    let mut next = 0;
    for (value, count) in (lowest..=highest).zip(counts) {
        values[next..next + count].fill(value);
        next += count;
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    counting_sort(&mut values);
    counting_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Values only**: write each value `count` times. Simpler, but it loses data attached to the keys.
- **Cumulative end positions**: the textbook version stores the end of each group and walks the input backwards. Also stable.
- **Radix sort**: uses counting sort digit by digit for larger keys.
- **Pigeonhole sort**: keeps a list per key.

## When to use / signals in a problem

- Integer keys in a small known range: ages, marks, characters, bytes.
- As the stable step inside radix sort.
- Checking whether two strings are anagrams, by comparing counts.

## Pitfalls

- A huge range: sorting `[1, 1_000_000_000]` would allocate a billion counters.
- Negative keys used as indexes. Subtract the minimum first.
- Walking in the wrong direction. With start positions go forwards, with end positions go backwards, or stability is lost.
- It does not work directly on floats or general strings.

## Notes

The total is Theta(n + k), so always state k. "Counting sort is O(n)" is only true when k = O(n), and exam questions test this.
