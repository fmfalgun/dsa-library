---
slug: longest-common-subsequence
kind: concept
title: Longest common subsequence
summary: Finds the longest sequence of characters that appears in the same order in two strings, in O(mn).
type: algorithm
aliases: [lcs]
complexity:
  length-and-string: {time: "O(m * n)", space: "O(m * n)"}
  length-only: {time: "O(m * n)", space: "O(min(m, n))"}
prerequisites: [dynamic-programming]
tags: [dynamic-programming, strings]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

When you compare two versions of a file, the lines that stayed the same, in the same order, are a common subsequence. Everything else was added or removed. The longest one gives the smallest list of changes.

A **subsequence** keeps the order but may skip characters. A **substring** must be in one piece.

## How it works

Let `L[i][j]` be the length for the first i characters of a and the first j characters of b.

```text
L[i][j] = 0                              if i = 0 or j = 0
L[i][j] = L[i-1][j-1] + 1                if a[i-1] == b[j-1]
L[i][j] = max(L[i-1][j], L[i][j-1])      otherwise
```

If the last characters match, using them together is never worse. If they differ, at least one of them is not used, so drop one or the other.

For a = `ABCB` and b = `BDCB`:

| | none | B | D | C | B |
| --- | --- | --- | --- | --- | --- |
| none | 0 | 0 | 0 | 0 | 0 |
| A | 0 | 0 | 0 | 0 | 0 |
| B | 0 | 1 | 1 | 1 | 1 |
| C | 0 | 1 | 1 | 2 | 2 |
| B | 0 | 1 | 1 | 2 | 3 |

The length is 3, and the subsequence is `BCB`.

**To recover it**, start at the bottom right. On a match, take the character and move diagonally. Otherwise move to the larger neighbour, up or left.

## Operations and complexity

| Task | Time | Space |
| --- | --- | --- |
| length and one subsequence | O(m * n) | O(m * n) |
| length only, two rows | O(m * n) | O(min(m, n)) |
| one subsequence in little space (Hirschberg) | O(m * n) | O(min(m, n)) |
| trying all subsequences | O(n * 2^m) | |

## Implementation

```python
"""Longest common subsequence, with recovery and with one-row memory."""


def longest_common_subsequence(first, second):
    """Return one longest common subsequence of two strings."""
    lengths = [[0] * (len(second) + 1) for _ in range(len(first) + 1)]
    for row, first_char in enumerate(first, start=1):
        for column, second_char in enumerate(second, start=1):
            if first_char == second_char:
                lengths[row][column] = lengths[row - 1][column - 1] + 1
            else:
                lengths[row][column] = max(lengths[row - 1][column], lengths[row][column - 1])

    row, column, letters = len(first), len(second), []
    while row > 0 and column > 0:
        if first[row - 1] == second[column - 1]:
            letters.append(first[row - 1])
            row, column = row - 1, column - 1
        elif lengths[row - 1][column] >= lengths[row][column - 1]:
            row -= 1
        else:
            column -= 1
    return "".join(reversed(letters))


def common_length(first, second):
    """Return only the length, keeping two rows of the table."""
    previous = [0] * (len(second) + 1)
    for first_char in first:
        current = [0]
        for column, second_char in enumerate(second):
            if first_char == second_char:
                current.append(previous[column] + 1)
            else:
                current.append(max(previous[column + 1], current[column]))
        previous = current
    return previous[-1]


assert longest_common_subsequence("ABCB", "BDCB") == "BCB"
assert len(longest_common_subsequence("ABCBDAB", "BDCABA")) == 4 == common_length("ABCBDAB", "BDCABA")
assert longest_common_subsequence("abc", "xyz") == ""
```

## Variants

| Problem | Relation |
| --- | --- |
| longest common substring | reset to 0 on a mismatch; the answer is the largest cell |
| shortest common supersequence | length m + n - LCS |
| insertions and deletions to turn a into b | m + n - 2 * LCS |
| longest palindromic subsequence | LCS of the string and its reverse |
| edit distance | also allows replacing a character |
| three strings | a table with three dimensions, O(m * n * k) |

## When to use / signals in a problem

- Two sequences, where order matters but gaps are allowed.
- Comparing files or DNA, finding similar texts.
- Lengths up to a few thousand.

## Pitfalls

- Mixing up subsequence and substring.
- Being off by one between table indices and string indices.
- Expecting only one answer. `ABCBDAB` and `BDCABA` have several of length 4.
- Recovering the sequence after keeping only two rows. The information is gone.

## Notes

If one of the sequences has no repeated items, LCS becomes a longest increasing subsequence problem: replace each item by its position in that sequence. This gives O(n log n).
