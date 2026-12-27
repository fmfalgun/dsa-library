---
slug: leetcode-0079-word-search
kind: problem
title: "Word Search"
summary: "Check whether a word can be traced through neighbouring cells of a letter grid."
source: leetcode
source_id: "79"
url: https://leetcode.com/problems/word-search/
difficulty: Medium
uses: [backtracking, depth-first-search]
languages: [python]
tags: [backtracking, matrices]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Starting anywhere in a grid of letters, move up, down, left or right to spell a word. No cell may be used twice for the same word.

## Constraints

A grid of up to about 6 by 6 and a word of up to about 15 letters. Check the judge page for the exact limits.

## Key observation

Whether a cell may be used depends on the current path, not on earlier searches. So a cell is marked when the path enters it and unmarked when the path leaves it.

## Approaches

### Brute force

List all paths of the right length and compare each with the word. This follows many paths whose first letter is already wrong.

### Optimal: depth-first search with undo

From each cell, follow the word letter by letter and stop at the first mismatch. O(cells * 3^length) time in the worst case, because the path never goes straight back. O(length) space.

## Solution

```python
def word_exists(grid: list[list[str]], word: str) -> bool:
    """Return whether word can be traced through neighbouring cells."""

    def follow(row: int, column: int, matched: int) -> bool:
        """Return whether word[matched:] can start at this cell."""
        if matched == len(word):
            return True
        inside = 0 <= row < len(grid) and 0 <= column < len(grid[0])
        if not inside or grid[row][column] != word[matched]:
            return False
        grid[row][column] = ""  # used by the current path
        steps = ((row + 1, column), (row - 1, column), (row, column + 1), (row, column - 1))
        found = any(follow(*step, matched + 1) for step in steps)
        grid[row][column] = word[matched]
        return found

    return any(follow(row, column, 0) for row in range(len(grid)) for column in range(len(grid[0])))


letters = [list("ABCE"), list("SFCS"), list("ADEE")]
assert word_exists(letters, "ABCCED") and word_exists(letters, "SEE")
assert not word_exists(letters, "ABCB")
assert letters[0] == list("ABCE")
```

## Edge cases and pitfalls

- Restore the cell after the search, also when it fails.
- Check the limits before reading a cell; in Python a negative index silently reads the other end.
- A word longer than the number of cells cannot fit.

## What this problem teaches

`backtracking` is `depth-first-search` with an undo step. A plain visited set that is never cleared gives wrong answers here.
