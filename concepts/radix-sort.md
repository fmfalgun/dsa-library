---
slug: radix-sort
kind: concept
title: Radix sort
summary: Sorts integers or fixed-length strings one digit at a time using a stable sort for each digit, in O(d(n + b)).
type: algorithm
aliases: [digital sort, lsd radix sort, msd radix sort]
complexity:
  best: {time: "O(d(n + b))", space: "O(n + b)"}
  average: {time: "O(d(n + b))", space: "O(n + b)"}
  worst: {time: "O(d(n + b))", space: "O(n + b)"}
prerequisites: [counting-sort]
tags: [sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

To sort dates, sort by day, then by month, then by year. If each round keeps the order of ties, the last round leaves everything right. Radix sort does this with the digits of a number.

## How it works

Start with the least significant digit (LSD). Sort by that digit with a **stable** sort, then move to the next digit.

Sorting `[170, 45, 75, 90, 802, 24, 2, 66]`:

| After sorting by | Array |
| --- | --- |
| ones | 170 90 802 2 24 45 75 66 |
| tens | 802 2 24 45 66 170 75 90 |
| hundreds | 2 24 45 66 75 90 170 802 |

**Why it works.** After round i, the numbers are sorted by their last i digits. In round i + 1, numbers with different new digits are placed correctly by that digit. Numbers with the same new digit keep their earlier order, which was already right. This is why each round must be stable.

## Operations and complexity

Let d be the number of digits, b the base, and n the number of items. Each round is a counting sort in O(n + b), so the total is O(d(n + b)).

A larger base means fewer rounds but more counters. For 32-bit integers, base 256 needs only 4 rounds.

Stable: yes. In place: no.

**Compared with O(n log n).** For numbers up to n^c with base n, d is about c, so the time is O(c * n), which is linear for constant c. But for n distinct numbers, d must be at least log base b of n, so it is not linear in general.

## Implementation

```python
"""Radix sort for non-negative integers, least significant digit first."""


def sort_by_digit(values, place, base):
    """Return values stably sorted by the digit whose weight is place."""
    buckets = [[] for _ in range(base)]
    for value in values:
        buckets[value // place % base].append(value)
    return [value for bucket in buckets for value in bucket]


def radix_sort(values, base=10):
    """Return a sorted copy of values; raise ValueError for negative numbers."""
    if any(value < 0 for value in values):
        raise ValueError("radix_sort needs non-negative integers")
    result = list(values)
    largest = max(result, default=0)
    place = 1
    while place <= largest:
        result = sort_by_digit(result, place, base)
        place *= base
    return result


numbers = [170, 45, 75, 90, 802, 24, 2, 66]
assert sort_by_digit(numbers, 1, 10) == [170, 90, 802, 2, 24, 45, 75, 66]
assert radix_sort(numbers) == sorted(numbers)
assert radix_sort(numbers, base=256) == sorted(numbers)
assert radix_sort([]) == [] and radix_sort([0, 0]) == [0, 0]
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Sorts non-negative ints byte by byte, lowest byte first. Aborts when out of memory. */
void radix_sort(int *values, size_t count) {
    if (count == 0) return;
    int *buffer = malloc(count * sizeof *buffer);
    if (buffer == NULL) abort();
    for (int shift = 0; shift < 32; shift += 8) {
        size_t starts[257] = {0};
        for (size_t index = 0; index < count; index++) starts[(values[index] >> shift & 255) + 1]++;
        for (int digit = 0; digit < 256; digit++) starts[digit + 1] += starts[digit];
        for (size_t index = 0; index < count; index++)
            buffer[starts[values[index] >> shift & 255]++] = values[index];
        memcpy(values, buffer, count * sizeof *values);
    }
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
    radix_sort(values, 300);
    assert(memcmp(values, expected, sizeof values) == 0);
    radix_sort(values, 0); /* an empty array must be fine too */
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

/// Sorts non-negative ints byte by byte, lowest byte first.
void radix_sort(std::vector<int>& values) {
    std::vector<int> buffer(values.size());
    for (int shift = 0; shift < 32; shift += 8) {
        std::vector<std::size_t> starts(257);
        for (int value : values) ++starts[(value >> shift & 255) + 1];
        for (int digit = 0; digit < 256; ++digit) starts[digit + 1] += starts[digit];
        for (int value : values) buffer[starts[value >> shift & 255]++] = value;
        values.swap(buffer);
    }
}

int main() {
    std::vector<int> values, empty;
    for (int index = 0; index < 300; ++index) values.push_back(index * 37 % 101);
    auto expected = values;
    std::sort(expected.begin(), expected.end());
    radix_sort(values);
    radix_sort(empty);
    assert(values == expected && empty.empty());
}
```

### C# (.NET)

```csharp
var values = Enumerable.Range(0, 300).Select(index => index * 37 % 101).ToArray();
var expected = values.Order().ToArray();
Sorter.RadixSort(values);
Sorter.RadixSort([]);
if (!values.SequenceEqual(expected)) throw new Exception("check failed");

static class Sorter
{
    // Sorts non-negative ints byte by byte, lowest byte first.
    public static void RadixSort(int[] values)
    {
        var buffer = new int[values.Length];
        for (var shift = 0; shift < 32; shift += 8)
        {
            var starts = new int[257];
            foreach (var value in values) starts[(value >> shift & 255) + 1]++;
            for (var digit = 0; digit < 256; digit++) starts[digit + 1] += starts[digit];
            foreach (var value in values) buffer[starts[value >> shift & 255]++] = value;
            buffer.CopyTo(values, 0);
        }
    }
}
```

### Go

```go
package main

import "slices"

// radixSort sorts non-negative ints below 2^32 byte by byte, lowest byte first.
func radixSort(values []int) {
	buffer := make([]int, len(values))
	for shift := 0; shift < 32; shift += 8 {
		var starts [257]int
		for _, value := range values {
			starts[value>>shift&255+1]++
		}
		for digit := range 256 {
			starts[digit+1] += starts[digit]
		}
		for _, value := range values {
			digit := value >> shift & 255
			buffer[starts[digit]] = value
			starts[digit]++
		}
		copy(values, buffer)
	}
}

func main() {
	var values []int
	for index := range 300 {
		values = append(values, index*37%101)
	}
	expected := slices.Sorted(slices.Values(values))
	radixSort(values)
	radixSort(nil)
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
    /** Sorts non-negative ints byte by byte, lowest byte first. */
    static void radixSort(int[] values) {
        int[] buffer = new int[values.length];
        for (int shift = 0; shift < 32; shift += 8) {
            int[] starts = new int[257];
            for (int value : values) starts[(value >> shift & 255) + 1]++;
            for (int digit = 0; digit < 256; digit++) starts[digit + 1] += starts[digit];
            for (int value : values) buffer[starts[value >> shift & 255]++] = value;
            System.arraycopy(buffer, 0, values, 0, values.length);
        }
    }

    public static void main(String[] args) {
        int[] values = IntStream.range(0, 300).map(index -> index * 37 % 101).toArray();
        int[] expected = values.clone();
        Arrays.sort(expected);
        radixSort(values);
        radixSort(new int[0]);
        if (!Arrays.equals(values, expected)) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Sorts non-negative integers below 2^31 byte by byte, lowest byte first. */
function radixSort(values) {
  for (let shift = 0; shift < 32; shift += 8) {
    const buckets = Array.from({ length: 256 }, () => []);
    for (const value of values) buckets[(value >> shift) & 255].push(value);
    let next = 0;
    for (const value of buckets.flat()) values[next++] = value;
  }
}

const values = Array.from({ length: 300 }, (_, index) => (index * 37) % 101);
const expected = values.toSorted((first, second) => first - second);
radixSort(values);
radixSort([]);
assert.deepEqual(values, expected);
```

### Rust

```rust
/// Sorts non-negative numbers byte by byte, lowest byte first.
fn radix_sort(values: &mut [i32]) {
    let mut buffer = vec![0; values.len()];
    for shift in (0..32).step_by(8) {
        let digit = |value: i32| (value >> shift & 255) as usize;
        let mut starts = [0usize; 257];
        for &value in values.iter() {
            starts[digit(value) + 1] += 1;
        }
        for index in 0..256 {
            starts[index + 1] += starts[index];
        }
        for &value in values.iter() {
            buffer[starts[digit(value)]] = value;
            starts[digit(value)] += 1;
        }
        values.copy_from_slice(&buffer);
    }
}

fn main() {
    let mut values: Vec<i32> = (0..300).map(|index| index * 37 % 101).collect();
    let mut expected = values.clone();
    expected.sort();
    radix_sort(&mut values);
    radix_sort(&mut []);
    assert_eq!(values, expected);
}
```

## Variants

- **MSD radix sort**: starts from the most significant digit and recurses into each bucket. Good for strings of different lengths, and it can stop early.
- **American flag sort**: an in-place MSD version.
- **Negative numbers**: sort by absolute value in two groups, or add an offset to make everything non-negative.
- **Strings**: use character codes as digits.

## When to use / signals in a problem

- Many integers or fixed-length keys: phone numbers, IP addresses, dates, IDs.
- Building suffix arrays.
- Not worth it for small n or very long keys.

## Pitfalls

- Using an unstable sort for a round destroys the earlier rounds.
- Starting from the most significant digit without splitting into buckets gives a wrong order.
- Forgetting negative numbers.
- Calling it O(n) without stating the limits on d and b.

## Notes

A common exam question: sort n integers in the range 0 to n^2 - 1 in O(n). Write each number in base n. It has two digits, so two counting sort rounds of O(n + n) are enough.
