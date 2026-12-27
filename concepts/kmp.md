---
slug: kmp
kind: concept
title: Knuth-Morris-Pratt algorithm
summary: Finds a pattern in a text in O(n + m) by using the pattern's own repeated beginnings to never re-read the text.
type: algorithm
aliases: [knuth-morris-pratt, prefix function, failure function]
complexity:
  build-table: {time: "O(m)", space: "O(m)"}
  search: {time: "O(n)", space: "O(m)"}
prerequisites: [arrays, amortized-analysis]
tags: [strings, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You look for `ABABC` and have matched `ABAB`, but the next letter is wrong. The simple method starts again one position later. But you already know that the text just showed `ABAB`, whose end `AB` is also the start of the pattern. So continue with two letters already matched.

## How it works

**Prefix function.** `border[i]` is the length of the longest proper prefix of the pattern's first i + 1 characters that is also a suffix of them. Proper means not the whole part.

| i | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| pattern | A | B | A | B | C |
| border | 0 | 0 | 1 | 2 | 0 |

**Search.** Keep `matched`, the number of pattern characters matched so far. For each text character:

1. While it does not match the next pattern character and `matched > 0`, set `matched = border[matched - 1]`.
2. If it matches, add 1 to `matched`.
3. If `matched` is the full length, report a match and continue with `matched = border[matched - 1]`.

Searching for `ABABC` in `ABABABC`:

| Text character | matched after | Note |
| --- | --- | --- |
| A B A B | 4 | |
| A | 3 | expected C; fall back to 2, then A matches |
| B | 4 | |
| C | 5 | found, starting at index 2 |

The table is built the same way, by matching the pattern against itself.

## Operations and complexity

**Why it is linear.** `matched` grows by at most 1 per text character and never goes below 0. Every fallback makes it smaller. So there are at most n fallbacks in total, and at most 2n comparisons.

| Algorithm | Preparation | Search | Note |
| --- | --- | --- | --- |
| simple | none | O(n * m) worst | fast on normal text |
| KMP | O(m) | O(n) | never moves back in the text |
| Rabin-Karp | O(m) | O(n) expected | good for many patterns |
| Z-algorithm | O(n + m) in total | | easier to remember |
| Boyer-Moore | O(m + alphabet) | often less than n | skips ahead; used in practice |

## Implementation

```python
"""Knuth-Morris-Pratt string search."""


def border_lengths(pattern):
    """Return, for each prefix, the length of its longest proper prefix that is also a suffix."""
    borders = [0] * len(pattern)
    matched = 0
    for index in range(1, len(pattern)):
        while matched > 0 and pattern[index] != pattern[matched]:
            matched = borders[matched - 1]
        if pattern[index] == pattern[matched]:
            matched += 1
        borders[index] = matched
    return borders


def find_all(text, pattern):
    """Return the start of every occurrence of a non-empty pattern, including overlaps."""
    if not pattern:
        raise ValueError("pattern must not be empty")
    borders = border_lengths(pattern)
    starts, matched = [], 0
    for index, character in enumerate(text):
        while matched > 0 and character != pattern[matched]:
            matched = borders[matched - 1]
        if character == pattern[matched]:
            matched += 1
        if matched == len(pattern):
            starts.append(index - matched + 1)
            matched = borders[matched - 1]
    return starts


def smallest_period(text):
    """Return the length of the shortest block that repeats to give text exactly."""
    period = len(text) - border_lengths(text)[-1]
    return period if len(text) % period == 0 else len(text)


assert border_lengths("ABABC") == [0, 0, 1, 2, 0]
assert border_lengths("aabaaab") == [0, 1, 0, 1, 2, 2, 3]
assert find_all("ABABABC", "ABABC") == [2]
assert find_all("aaaa", "aa") == [0, 1, 2]
assert smallest_period("abcabcabc") == 3 and smallest_period("abcab") == 5
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>
#include <string.h>

/* Fills border[i] with the longest proper prefix of pattern[0..i] that is also its suffix. */
void border_lengths(const char *pattern, size_t length, size_t *border) {
    border[0] = 0;
    for (size_t index = 1, matched = 0; index < length; index++) {
        while (matched > 0 && pattern[index] != pattern[matched]) matched = border[matched - 1];
        if (pattern[index] == pattern[matched]) matched++;
        border[index] = matched;
    }
}

/* Returns the first position of a non-empty pattern in text, or -1. Aborts when out of memory. */
long find_first(const char *text, const char *pattern) {
    size_t length = strlen(pattern), matched = 0;
    size_t *border = malloc(length * sizeof *border);
    if (border == NULL) abort();
    border_lengths(pattern, length, border);
    long found = -1;
    for (size_t index = 0; text[index] != '\0' && found < 0; index++) {
        while (matched > 0 && text[index] != pattern[matched]) matched = border[matched - 1];
        if (text[index] == pattern[matched]) matched++;
        if (matched == length) found = (long)(index + 1 - length);
    }
    free(border);
    return found;
}

int main(void) {
    size_t border[7], expected[] = {0, 0, 1, 2, 3, 0, 1};
    border_lengths("ababaca", 7, border);
    assert(memcmp(border, expected, sizeof border) == 0);
    assert(find_first("abababaca", "ababaca") == 2 && find_first("aaaa", "ab") == -1);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <string>
#include <vector>

/// Returns, for each prefix, the longest proper prefix that is also its suffix.
std::vector<std::size_t> border_lengths(const std::string& pattern) {
    std::vector<std::size_t> border(pattern.size());
    for (std::size_t index = 1, matched = 0; index < pattern.size(); ++index) {
        while (matched > 0 && pattern[index] != pattern[matched]) matched = border[matched - 1];
        if (pattern[index] == pattern[matched]) ++matched;
        border[index] = matched;
    }
    return border;
}

/// Returns every position of a non-empty pattern in text, overlaps included.
std::vector<std::size_t> find_all(const std::string& text, const std::string& pattern) {
    const auto border = border_lengths(pattern);
    std::vector<std::size_t> found;
    std::size_t matched = 0;
    for (std::size_t index = 0; index < text.size(); ++index) {
        while (matched > 0 && (matched == pattern.size() || text[index] != pattern[matched]))
            matched = border[matched - 1];
        if (text[index] == pattern[matched]) ++matched;
        if (matched == pattern.size()) found.push_back(index + 1 - matched);
    }
    return found;
}

int main() {
    assert((border_lengths("ababaca") == std::vector<std::size_t>{0, 0, 1, 2, 3, 0, 1}));
    assert((find_all("abababa", "aba") == std::vector<std::size_t>{0, 2, 4}));
    assert((find_all("aaa", "a") == std::vector<std::size_t>{0, 1, 2}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(BorderLengths("ababaca").SequenceEqual([0, 0, 1, 2, 3, 0, 1]));
Check(FindAll("abababa", "aba").SequenceEqual([0, 2, 4]) && !FindAll("aaaa", "ab").Any());

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns, for each prefix, the longest proper prefix that is also its suffix.
    public static int[] BorderLengths(string pattern)
    {
        var border = new int[pattern.Length];
        for (int index = 1, matched = 0; index < pattern.Length; index++)
        {
            while (matched > 0 && pattern[index] != pattern[matched]) matched = border[matched - 1];
            if (pattern[index] == pattern[matched]) matched++;
            border[index] = matched;
        }
        return border;
    }

    // Yields every position of a non-empty pattern in text, overlaps included.
    public static IEnumerable<int> FindAll(string text, string pattern)
    {
        var border = BorderLengths(pattern);
        var matched = 0;
        for (var index = 0; index < text.Length; index++)
        {
            while (matched > 0 && text[index] != pattern[matched]) matched = border[matched - 1];
            if (text[index] == pattern[matched]) matched++;
            if (matched < pattern.Length) continue;
            yield return index + 1 - matched;
            matched = border[matched - 1]; // go on with the longest border
        }
    }
}
```

### Go

```go
package main

import "slices"

// borderLengths returns, for each prefix, the longest proper prefix that is also its suffix.
func borderLengths(pattern string) []int {
	border := make([]int, len(pattern))
	matched := 0
	for index := 1; index < len(pattern); index++ {
		for matched > 0 && pattern[index] != pattern[matched] {
			matched = border[matched-1]
		}
		if pattern[index] == pattern[matched] {
			matched++
		}
		border[index] = matched
	}
	return border
}

// findAll returns every position of a non-empty pattern in text, overlaps included.
func findAll(text, pattern string) []int {
	var found []int
	border, matched := borderLengths(pattern), 0
	for index := range len(text) {
		for matched > 0 && text[index] != pattern[matched] {
			matched = border[matched-1]
		}
		if text[index] == pattern[matched] {
			matched++
		}
		if matched == len(pattern) {
			found = append(found, index+1-matched)
			matched = border[matched-1] // go on with the longest border
		}
	}
	return found
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(slices.Equal(borderLengths("ababaca"), []int{0, 0, 1, 2, 3, 0, 1}))
	check(slices.Equal(findAll("abababa", "aba"), []int{0, 2, 4}))
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns, for each prefix, the longest proper prefix that is also its suffix. */
    static int[] borderLengths(String pattern) {
        int[] border = new int[pattern.length()];
        for (int index = 1, matched = 0; index < pattern.length(); index++) {
            while (matched > 0 && pattern.charAt(index) != pattern.charAt(matched)) matched = border[matched - 1];
            if (pattern.charAt(index) == pattern.charAt(matched)) matched++;
            border[index] = matched;
        }
        return border;
    }

    /** Returns every position of a non-empty pattern in text, overlaps included. */
    static List<Integer> findAll(String text, String pattern) {
        int[] border = borderLengths(pattern);
        List<Integer> found = new ArrayList<>();
        int matched = 0;
        for (int index = 0; index < text.length(); index++) {
            while (matched > 0 && text.charAt(index) != pattern.charAt(matched)) matched = border[matched - 1];
            if (text.charAt(index) == pattern.charAt(matched)) matched++;
            if (matched < pattern.length()) continue;
            found.add(index + 1 - matched);
            matched = border[matched - 1]; // go on with the longest border
        }
        return found;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(Arrays.equals(borderLengths("ababaca"), new int[] {0, 0, 1, 2, 3, 0, 1}));
        check(findAll("abababa", "aba").equals(List.of(0, 2, 4)) && findAll("aaaa", "ab").isEmpty());
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns, for each prefix, the longest proper prefix that is also its suffix. */
function borderLengths(pattern) {
  const border = [0];
  let matched = 0;
  for (let index = 1; index < pattern.length; index += 1) {
    while (matched > 0 && pattern[index] !== pattern[matched]) matched = border[matched - 1];
    if (pattern[index] === pattern[matched]) matched += 1;
    border.push(matched);
  }
  return border;
}

/** Returns every position of a non-empty pattern in text, overlaps included. */
function findAll(text, pattern) {
  const border = borderLengths(pattern);
  const found = [];
  let matched = 0;
  for (let index = 0; index < text.length; index += 1) {
    while (matched > 0 && text[index] !== pattern[matched]) matched = border[matched - 1];
    if (text[index] === pattern[matched]) matched += 1;
    if (matched === pattern.length) {
      found.push(index + 1 - matched);
      matched = border[matched - 1]; // go on with the longest border
    }
  }
  return found;
}

assert.deepEqual(borderLengths('ababaca'), [0, 0, 1, 2, 3, 0, 1]);
assert.deepEqual(findAll('abababa', 'aba'), [0, 2, 4]);
assert.deepEqual(findAll('aaaa', 'ab'), []);
```

### Rust

```rust
/// Returns, for each prefix, the longest proper prefix that is also its suffix.
fn border_lengths(pattern: &[u8]) -> Vec<usize> {
    let mut border = vec![0; pattern.len()];
    let mut matched = 0;
    for index in 1..pattern.len() {
        while matched > 0 && pattern[index] != pattern[matched] {
            matched = border[matched - 1];
        }
        matched += usize::from(pattern[index] == pattern[matched]);
        border[index] = matched;
    }
    border
}

/// Returns every position of a non-empty pattern in text, overlaps included.
fn find_all(text: &str, pattern: &str) -> Vec<usize> {
    let pattern = pattern.as_bytes();
    let border = border_lengths(pattern);
    let (mut found, mut matched) = (Vec::new(), 0);
    for (index, &letter) in text.as_bytes().iter().enumerate() {
        while matched > 0 && letter != pattern[matched] {
            matched = border[matched - 1];
        }
        matched += usize::from(letter == pattern[matched]);
        if matched == pattern.len() {
            found.push(index + 1 - matched);
            matched = border[matched - 1]; // go on with the longest border
        }
    }
    found
}

fn main() {
    assert_eq!(border_lengths(b"ababaca"), [0, 0, 1, 2, 3, 0, 1]);
    assert_eq!(find_all("abababa", "aba"), [0, 2, 4]);
}
```

## Variants

- **Automaton**: a table with the next state for every state and character. Exactly one step per character.
- **Aho-Corasick**: KMP on a trie, to find many patterns at once.
- **Shortest palindrome**: the border of `s + "#" + reverse(s)` gives the longest palindrome at the start of s.
- **Counting prefixes**: use the borders to count how often each prefix occurs.

## When to use / signals in a problem

- Exact search where the worst case matters, or the text is a stream that cannot be re-read.
- "Is this string made of a repeated part?"
- Longest prefix that is also a suffix.
- For everyday work, use the built-in search, such as `str.find`.

## Pitfalls

- Falling back to `borders[matched]` instead of `borders[matched - 1]`.
- Using `if` instead of `while` for the fallback. One step may not be enough.
- Setting `matched = 0` after a match, which misses overlapping matches.
- Counting the whole string as its own border.
- Exams sometimes start the table at -1 or use 1-based positions. Check the definition.

## Notes

If b is the longest border of a string of length n, then n - b is its smallest period. If that divides n, the string is a repetition of its first n - b characters.
