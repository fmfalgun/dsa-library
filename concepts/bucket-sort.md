---
slug: bucket-sort
kind: concept
title: Bucket sort
summary: Spreads items into ranges, sorts each range and joins them; O(n) on average when values are evenly spread.
type: algorithm
aliases: [bin sort]
complexity:
  best: {time: "O(n + b)", space: "O(n + b)"}
  average: {time: "O(n + n^2/b + b)", space: "O(n + b)"}
  worst: {time: "O(n^2)", space: "O(n + b)"}
prerequisites: [insertion-sort]
related: [counting-sort, radix-sort, hash-table]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A post office first sorts letters into boxes by area. Each box is small, so sorting inside it is quick. If the letters are spread evenly, no box gets too full.

## How it works

1. Make b empty buckets, each covering an equal part of the value range.
2. Put each item in the bucket for its value.
3. Sort each bucket, usually with insertion sort.
4. Join the buckets in order.

With 5 buckets for values in [0, 1), the bucket is `int(value * 5)`. For `[0.78, 0.17, 0.39, 0.26, 0.72]`:

| Bucket | Range | Items | Sorted |
| --- | --- | --- | --- |
| 0 | 0.0 to 0.2 | 0.17 | 0.17 |
| 1 | 0.2 to 0.4 | 0.39, 0.26 | 0.26, 0.39 |
| 2 | 0.4 to 0.6 | none | none |
| 3 | 0.6 to 0.8 | 0.78, 0.72 | 0.72, 0.78 |
| 4 | 0.8 to 1.0 | none | none |

Joined: `[0.17, 0.26, 0.39, 0.72, 0.78]`.

It is correct because every item in an earlier bucket is smaller than every item in a later one.

## Operations and complexity

| Case | Time |
| --- | --- |
| evenly spread, b about n | O(n) expected |
| everything in one bucket | O(n^2) with insertion sort, O(n log n) with merge sort |

**Why O(n) on average.** With n items spread uniformly over n buckets, the expected square of a bucket's size is 2 - 1/n. Sorting costs at most a constant times that per bucket, so the total over n buckets is O(n).

Space is O(n + b). It is stable if items are added in order and the inner sort is stable.

## Implementation

```python
"""Bucket sort for numbers in any range."""


def insertion_sort(values):
    """Sort a short list in place."""
    for index in range(1, len(values)):
        current, gap = values[index], index
        while gap > 0 and values[gap - 1] > current:
            values[gap] = values[gap - 1]
            gap -= 1
        values[gap] = current


def bucket_sort(values):
    """Return a sorted copy of values, using one bucket per item."""
    if not values:
        return []
    lowest, highest = min(values), max(values)
    if lowest == highest:
        return list(values)
    bucket_count = len(values)
    buckets = [[] for _ in range(bucket_count)]
    for value in values:
        share = (value - lowest) / (highest - lowest)  # 0.0 to 1.0
        buckets[min(int(share * bucket_count), bucket_count - 1)].append(value)
    for bucket in buckets:
        insertion_sort(bucket)
    return [value for bucket in buckets for value in bucket]


assert bucket_sort([0.78, 0.17, 0.39, 0.26, 0.72]) == [0.17, 0.26, 0.39, 0.72, 0.78]
assert bucket_sort([5, -2, 9, 0, 5]) == [-2, 0, 5, 5, 9]
assert bucket_sort([]) == [] and bucket_sort([3, 3]) == [3, 3]
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

enum { BUCKET_COUNT = 16 };

/* Returns the bucket of value when [lowest, highest] is cut into equal ranges. */
static size_t bucket_of(int value, int lowest, int highest) {
    return (size_t)((long long)(value - lowest) * BUCKET_COUNT / ((long long)highest - lowest + 1));
}

/* Groups the values by range, then finishes with insertion sort. Aborts when out of memory. */
void bucket_sort(int *values, size_t count) {
    if (count == 0) return;
    int lowest = values[0], highest = values[0], *grouped = malloc(count * sizeof *grouped);
    if (grouped == NULL) abort();
    for (size_t index = 1; index < count; index++) {
        if (values[index] < lowest) lowest = values[index];
        if (values[index] > highest) highest = values[index];
    }
    size_t starts[BUCKET_COUNT + 1] = {0};
    for (size_t index = 0; index < count; index++) starts[bucket_of(values[index], lowest, highest) + 1]++;
    for (size_t bucket = 0; bucket < BUCKET_COUNT; bucket++) starts[bucket + 1] += starts[bucket];
    for (size_t index = 0; index < count; index++)
        grouped[starts[bucket_of(values[index], lowest, highest)]++] = values[index];
    for (size_t index = 0; index < count; index++) { /* items never leave their bucket */
        size_t gap = index;
        for (; gap > 0 && values[gap - 1] > grouped[index]; gap--) values[gap] = values[gap - 1];
        values[gap] = grouped[index];
    }
    free(grouped);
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
    bucket_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    bucket_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Spreads the values over equal ranges, sorts each range and joins them.
void bucket_sort(std::vector<int>& values) {
    if (values.empty()) return;
    auto [low, high] = std::minmax_element(values.begin(), values.end());
    const long long lowest = *low, range = *high - lowest + 1;
    std::vector<std::vector<int>> buckets(values.size());
    for (int value : values) buckets[(value - lowest) * buckets.size() / range].push_back(value);
    auto out = values.begin();
    for (auto& bucket : buckets) {
        std::sort(bucket.begin(), bucket.end());  // usually insertion sort: buckets are small
        out = std::copy(bucket.begin(), bucket.end(), out);
    }
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    bucket_sort(values);
    bucket_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.BucketSort(values);
Sorter.BucketSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Spreads the values over equal ranges, sorts each range and joins them.
    public static void BucketSort(int[] values)
    {
        if (values.Length == 0) return;
        long lowest = values.Min(), range = values.Max() - lowest + 1;
        var buckets = new List<int>[values.Length];
        for (var index = 0; index < buckets.Length; index++) buckets[index] = [];
        foreach (var value in values) buckets[(value - lowest) * buckets.Length / range].Add(value);
        var next = 0;
        foreach (var bucket in buckets)
        {
            bucket.Sort(); // usually insertion sort: buckets are small
            bucket.CopyTo(values, next);
            next += bucket.Count;
        }
    }
}
```

### Go

```go
package main

import "slices"

// bucketSort spreads the values over equal ranges, sorts each range and joins them.
func bucketSort(values []int) {
	if len(values) == 0 {
		return
	}
	lowest := slices.Min(values)
	valueRange := slices.Max(values) - lowest + 1
	buckets := make([][]int, len(values))
	for _, value := range values {
		index := (value - lowest) * len(buckets) / valueRange
		buckets[index] = append(buckets[index], value)
	}
	next := 0
	for _, bucket := range buckets {
		slices.Sort(bucket) // usually insertion sort: buckets are small
		next += copy(values[next:], bucket)
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	bucketSort(values)
	bucketSort(nil)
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
    /** Spreads the values over equal ranges, sorts each range and joins them. */
    static void bucketSort(int[] values) {
        if (values.length == 0) return;
        long lowest = Arrays.stream(values).min().getAsInt();
        long range = Arrays.stream(values).max().getAsInt() - lowest + 1;
        java.util.List<java.util.List<Integer>> buckets = new java.util.ArrayList<>();
        for (int index = 0; index < values.length; index++) buckets.add(new java.util.ArrayList<>());
        for (int value : values) buckets.get((int) ((value - lowest) * values.length / range)).add(value);
        int next = 0;
        for (java.util.List<Integer> bucket : buckets) {
            bucket.sort(null); // usually insertion sort: buckets are small
            for (int value : bucket) values[next++] = value;
        }
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        bucketSort(values);
        bucketSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Spreads the values over equal ranges, sorts each range and joins them. */
function bucketSort(values) {
  if (values.length === 0) return;
  const lowest = values.reduce((first, second) => Math.min(first, second));
  const range = values.reduce((first, second) => Math.max(first, second)) - lowest + 1;
  const buckets = Array.from(values, () => []);
  for (const value of values) buckets[Math.floor(((value - lowest) * buckets.length) / range)].push(value);
  let next = 0;
  for (const bucket of buckets) {
    bucket.sort((first, second) => first - second); // usually insertion sort: buckets are small
    for (const value of bucket) values[next++] = value;
  }
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
bucketSort(values);
bucketSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Spreads the values over equal ranges, sorts each range and joins them.
fn bucket_sort(values: &mut [i32]) {
    let (Some(&lowest), Some(&highest)) = (values.iter().min(), values.iter().max()) else {
        return; // nothing to sort
    };
    let range = (highest - lowest) as usize + 1;
    let mut buckets = vec![Vec::new(); values.len()];
    for &value in values.iter() {
        buckets[(value - lowest) as usize * values.len() / range].push(value);
    }
    let mut next = 0;
    for mut bucket in buckets {
        bucket.sort(); // usually insertion sort: buckets are small
        values[next..next + bucket.len()].copy_from_slice(&bucket);
        next += bucket.len();
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    bucket_sort(&mut values);
    bucket_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **Counting sort**: the extreme case of one bucket per possible value.
- **Radix sort**: repeats bucketing for each digit.
- **Sample sort**: picks the ranges from a sample of the data, so uneven data still spreads well. Used on parallel systems.
- **Buckets without sorting**: the maximum gap problem needs only the minimum and maximum of each bucket.

## When to use / signals in a problem

- Floating-point values spread evenly over a known range.
- Top k frequent items: use the frequency as the bucket index, for O(n).
- Data too big for memory: write buckets to files and sort each file.

## Pitfalls

- Uneven data puts most items in a few buckets.
- The largest value gives a share of exactly 1.0, which is one bucket too far. Clamp it, as above.
- Dividing by zero when all values are equal.
- Creating the buckets with `[[]] * b` in Python, which makes b references to one list.

## Notes

**Comparison of the sorts in this library**

| Sort | Average | Worst | Extra space | Stable |
| --- | --- | --- | --- | --- |
| bubble | O(n^2) | O(n^2) | O(1) | yes |
| selection | O(n^2) | O(n^2) | O(1) | no |
| insertion | O(n^2) | O(n^2) | O(1) | yes |
| merge | O(n log n) | O(n log n) | O(n) | yes |
| quick | O(n log n) | O(n^2) | O(log n) | no |
| heap | O(n log n) | O(n log n) | O(1) | no |
| counting | O(n + k) | O(n + k) | O(n + k) | yes |
| radix | O(d(n + b)) | O(d(n + b)) | O(n + b) | yes |
| bucket | O(n) if evenly spread | O(n^2) | O(n + b) | yes, with a stable inner sort |
