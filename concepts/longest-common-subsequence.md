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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <string.h>

enum { MAX_LENGTH = 100 };

/* Returns the length of the longest common subsequence, keeping only one row. */
int common_length(const char *first, const char *second) {
    int row[MAX_LENGTH + 1] = {0};
    size_t columns = strlen(second);
    for (; *first != '\0'; first++) {
        int diagonal = 0; /* the value up and to the left */
        for (size_t column = 1; column <= columns; column++) {
            int above = row[column];
            if (*first == second[column - 1]) row[column] = diagonal + 1;
            else if (row[column - 1] > above) row[column] = row[column - 1];
            diagonal = above;
        }
    }
    return row[columns];
}

int main(void) {
    assert(common_length("AGGTAB", "GXTXAYB") == 4);
    assert(common_length("ABC", "XYZ") == 0 && common_length("", "ABC") == 0);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <string>
#include <vector>

/// Returns one longest common subsequence.
std::string longest_common_subsequence(const std::string& first, const std::string& second) {
    std::vector length(first.size() + 1, std::vector<int>(second.size() + 1));
    for (std::size_t i = 1; i <= first.size(); ++i)
        for (std::size_t j = 1; j <= second.size(); ++j)
            length[i][j] = first[i - 1] == second[j - 1] ? length[i - 1][j - 1] + 1
                                                         : std::max(length[i - 1][j], length[i][j - 1]);
    std::string common;
    for (std::size_t i = first.size(), j = second.size(); i > 0 && j > 0;) {  // walk back
        if (first[i - 1] == second[j - 1]) {
            common.push_back(first[i - 1]);
            --i, --j;
        } else if (length[i - 1][j] >= length[i][j - 1]) --i;
        else --j;
    }
    return {common.rbegin(), common.rend()};
}

int main() {
    assert(longest_common_subsequence("AGGTAB", "GXTXAYB") == "GTAB");
    assert(longest_common_subsequence("ABC", "XYZ").empty());
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(LongestCommonSubsequence("AGGTAB", "GXTXAYB") == "GTAB");
Check(LongestCommonSubsequence("ABC", "XYZ") == "");

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns one longest common subsequence.
    public static string LongestCommonSubsequence(string first, string second)
    {
        // length[i, j] belongs to first[i..] and second[j..], so the answer reads forwards.
        var length = new int[first.Length + 1, second.Length + 1];
        for (var i = first.Length - 1; i >= 0; i--)
            for (var j = second.Length - 1; j >= 0; j--)
                length[i, j] = first[i] == second[j] ? length[i + 1, j + 1] + 1 : Math.Max(length[i + 1, j], length[i, j + 1]);
        var common = "";
        for (int i = 0, j = 0; i < first.Length && j < second.Length;)
        {
            if (first[i] == second[j]) (common, i, j) = (common + first[i], i + 1, j + 1);
            else if (length[i + 1, j] >= length[i, j + 1]) i++;
            else j++;
        }
        return common;
    }
}
```

### Go

```go
package main

// commonLength returns the length of the longest common subsequence, keeping two rows.
func commonLength(first, second string) int {
	previous := make([]int, len(second)+1)
	for i := range len(first) {
		current := make([]int, len(second)+1)
		for j := range len(second) {
			if first[i] == second[j] {
				current[j+1] = previous[j] + 1
			} else {
				current[j+1] = max(previous[j+1], current[j])
			}
		}
		previous = current
	}
	return previous[len(second)]
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(commonLength("AGGTAB", "GXTXAYB") == 4)
	check(commonLength("ABC", "XYZ") == 0 && commonLength("", "ABC") == 0)
}
```

### Java

```java
public class Main {
    /** Returns one longest common subsequence. */
    static String longestCommonSubsequence(String first, String second) {
        // length[i][j] belongs to the suffixes from i and j, so the answer reads forwards.
        int[][] length = new int[first.length() + 1][second.length() + 1];
        for (int i = first.length() - 1; i >= 0; i--) {
            for (int j = second.length() - 1; j >= 0; j--) {
                length[i][j] = first.charAt(i) == second.charAt(j)
                        ? length[i + 1][j + 1] + 1 : Math.max(length[i + 1][j], length[i][j + 1]);
            }
        }
        StringBuilder common = new StringBuilder();
        int i = 0;
        int j = 0;
        while (length[i][j] > 0) {
            if (first.charAt(i) == second.charAt(j)) {
                common.append(first.charAt(i));
                i++;
                j++;
            } else if (length[i + 1][j] >= length[i][j + 1]) i++;
            else j++;
        }
        return common.toString();
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(longestCommonSubsequence("AGGTAB", "GXTXAYB").equals("GTAB"));
        check(longestCommonSubsequence("ABC", "XYZ").isEmpty());
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the length of the longest common subsequence, keeping two rows. */
function commonLength(first, second) {
  let previous = new Array(second.length + 1).fill(0);
  for (const letter of first) {
    const current = [0];
    for (let column = 1; column <= second.length; column += 1) {
      current[column] = letter === second[column - 1]
        ? previous[column - 1] + 1
        : Math.max(previous[column], current[column - 1]);
    }
    previous = current;
  }
  return previous.at(-1);
}

assert.equal(commonLength('AGGTAB', 'GXTXAYB'), 4);
assert.equal(commonLength('ABC', 'XYZ'), 0);
```

### Rust

```rust
/// Returns the length of the longest common subsequence, keeping two rows.
fn common_length<T: PartialEq>(first: &[T], second: &[T]) -> usize {
    let mut previous = vec![0; second.len() + 1];
    for left in first {
        let mut current = vec![0];
        for (column, right) in second.iter().enumerate() {
            current.push(if left == right {
                previous[column] + 1
            } else {
                previous[column + 1].max(current[column])
            });
        }
        previous = current;
    }
    previous[second.len()]
}

fn main() {
    assert_eq!(common_length(b"AGGTAB", b"GXTXAYB"), 4);
    assert_eq!(common_length(&[1, 2], &[3, 4]), 0);
}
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
