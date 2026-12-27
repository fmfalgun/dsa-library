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
