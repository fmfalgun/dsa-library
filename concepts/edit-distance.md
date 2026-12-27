---
slug: edit-distance
kind: concept
title: Edit distance
summary: Counts the fewest insertions, deletions and replacements that turn one string into another, in O(mn).
type: algorithm
aliases: [levenshtein distance]
complexity:
  distance: {time: "O(m * n)", space: "O(min(m, n))"}
  with-steps: {time: "O(m * n)", space: "O(m * n)"}
prerequisites: [dynamic-programming]
related: [longest-common-subsequence]
tags: [dynamic-programming, strings]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A spell checker sees "graet" and must guess what you meant. It looks for the dictionary word that needs the fewest typing corrections. Edit distance is that number of corrections.

## How it works

Let `D[i][j]` be the distance between the first i characters of a and the first j characters of b.

```text
D[i][0] = i          delete everything
D[0][j] = j          insert everything
D[i][j] = D[i-1][j-1]                         if a[i-1] == b[j-1]
D[i][j] = 1 + min(D[i-1][j],                  delete a[i-1]
                  D[i][j-1],                  insert b[j-1]
                  D[i-1][j-1])                replace
```

Turning `cat` into `cute`:

| | none | c | u | t | e |
| --- | --- | --- | --- | --- | --- |
| none | 0 | 1 | 2 | 3 | 4 |
| c | 1 | 0 | 1 | 2 | 3 |
| a | 2 | 1 | 1 | 2 | 3 |
| t | 3 | 2 | 2 | 1 | 2 |

The distance is 2: replace a by u, and insert e.

**To list the steps**, walk back from the bottom right. Go to the neighbour that explains the cell's value.

## Operations and complexity

| Task | Time | Space |
| --- | --- | --- |
| distance only, one row at a time | O(m * n) | O(min(m, n)) |
| distance and the steps | O(m * n) | O(m * n) |
| only checking distance <= k | O(k * min(m, n)) | O(k) |

The last row uses only the cells within k of the diagonal, since moving away from it costs at least 1 per step.

**Bounds**: at least the difference of the lengths, and at most the larger length. It is a true distance: symmetric, zero only for equal strings, and the triangle inequality holds.

## Implementation

```python
"""Edit distance, with and without the list of steps."""


def edit_table(source, target):
    """Return the full table of distances between all prefixes."""
    table = [list(range(len(target) + 1))]
    for row, source_char in enumerate(source, start=1):
        current = [row]
        for column, target_char in enumerate(target, start=1):
            if source_char == target_char:
                current.append(table[-1][column - 1])
            else:
                current.append(1 + min(table[-1][column], current[-1], table[-1][column - 1]))
        table.append(current)
    return table


def edit_distance(source, target):
    """Return the fewest single-character edits that turn source into target."""
    return edit_table(source, target)[-1][-1]


def edit_steps(source, target):
    """Return the edits of one best solution, from left to right."""
    table = edit_table(source, target)
    row, column, steps = len(source), len(target), []
    while row > 0 or column > 0:
        here = table[row][column]
        if row > 0 and column > 0 and source[row - 1] == target[column - 1]:
            row, column = row - 1, column - 1
        elif row > 0 and column > 0 and here == table[row - 1][column - 1] + 1:
            steps.append(f"replace {source[row - 1]} by {target[column - 1]}")
            row, column = row - 1, column - 1
        elif row > 0 and here == table[row - 1][column] + 1:
            steps.append(f"delete {source[row - 1]}")
            row -= 1
        else:
            steps.append(f"insert {target[column - 1]}")
            column -= 1
    return steps[::-1]


assert edit_distance("kitten", "sitting") == 3
assert edit_distance("", "abc") == 3 and edit_distance("same", "same") == 0
assert edit_steps("cat", "cute") == ["replace a by u", "insert e"]
assert len(edit_steps("intention", "execution")) == edit_distance("intention", "execution") == 5
```

For long strings, keep only the previous row in `edit_table` when you need just the distance.

## Variants

- **Damerau-Levenshtein**: swapping two neighbouring characters also counts as one edit. Good for typing errors.
- **Hamming distance**: only replacements, for strings of equal length.
- **Only insert and delete**: m + n - 2 * LCS.
- **Weighted**: each operation, or each pair of characters, has its own cost.
- **Local alignment (Smith-Waterman)**: finds the best matching parts of two DNA sequences.
- **Fuzzy search**: start the first row with zeros, so that a match can begin anywhere in the text.

## When to use / signals in a problem

- "Fewest operations to turn one string into another".
- Spell checking, matching names with typing errors, comparing DNA.
- "Are they one edit apart?" needs no table. Two indices are enough.

## Pitfalls

- Forgetting to fill the first row and column.
- Adding 1 even when the characters match.
- Mixing up insert and delete when listing the steps. It depends on which string is changed.
- Comparing distances without looking at length. Two edits matter more in a word of 3 letters than in one of 20.

## Notes

When the characters match, taking the diagonal is always at least as good as the other options, because neighbouring cells differ by at most 1. So no minimum is needed in that case.
