---
slug: z-algorithm
kind: concept
title: Z-algorithm
summary: Computes, for every position, how long the text from there matches the beginning of the string, in O(n) total.
type: algorithm
aliases: [z-function, z-array]
complexity:
  build: {time: "O(n)", space: "O(n)"}
  pattern-search: {time: "O(n + m)", space: "O(n + m)"}
prerequisites: [arrays, two-pointers]
related: [kmp, rabin-karp]
tags: [strings, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

At every position, ask: how many characters from here are the same as at the start of the string? Counting each time from zero is slow. But if you already know that a stretch of text equals the beginning, you can copy answers from the beginning.

## How it works

`z[i]` is the length of the longest common prefix of the string and its part starting at i. By convention `z[0]` is set to the full length or 0. Here it is the length.

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| string | a | a | b | c | a | a | b |
| z | 7 | 1 | 0 | 0 | 3 | 1 | 0 |

At position 4, `aab` matches the beginning `aab`, so z is 3.

**The window.** Keep the match `[left, right)` that reaches furthest to the right. Its text equals the beginning of the string. For a new position i:

1. If i is inside the window, position `i - left` at the beginning has the same surroundings. Start with `min(right - i, z[i - left])`.
2. Extend by comparing characters one by one.
3. If the match goes past `right`, it becomes the new window.

In the example, at i = 5 the window is [4, 7). Then `z[5 - 4] = z[1] = 1`, and `right - i = 2`. The value 1 is copied, and the next comparison (b with a) fails at once.

**Pattern search.** Build `pattern + separator + text`, where the separator appears in neither. Every position with z equal to the pattern's length is a match.

## Operations and complexity

Every successful comparison moves `right` forward, and it can move at most n times. Each position has at most one failed comparison. So the total is O(n).

| | Z-algorithm | KMP |
| --- | --- | --- |
| tells you | match length starting here | border length ending here |
| pattern search | O(n + m) | O(n + m) |
| memory for a search | O(n + m), or O(m) with care | O(m) |
| text as a stream | needs changes | natural |

## Implementation

```python
"""Z-algorithm and two of its uses."""


def z_array(text):
    """Return, for each position, the length of the match with the start of text."""
    lengths = [0] * len(text)
    if text:
        lengths[0] = len(text)
    left = right = 0
    for index in range(1, len(text)):
        if index < right:
            lengths[index] = min(right - index, lengths[index - left])
        while index + lengths[index] < len(text) and text[lengths[index]] == text[index + lengths[index]]:
            lengths[index] += 1
        if index + lengths[index] > right:
            left, right = index, index + lengths[index]
    return lengths


def find_all(text, pattern, separator="\0"):
    """Return the start of every occurrence; separator must appear in neither string."""
    lengths = z_array(pattern + separator + text)
    offset = len(pattern) + len(separator)
    return [index - offset for index in range(offset, len(lengths)) if lengths[index] == len(pattern)]


def smallest_period(text):
    """Return the length of the shortest block that repeats to give text exactly."""
    lengths = z_array(text)
    return next(
        (size for size in range(1, len(text)) if len(text) % size == 0 and size + lengths[size] == len(text)),
        len(text),
    )


assert z_array("aabcaab") == [7, 1, 0, 0, 3, 1, 0]
assert z_array("aaaa") == [4, 3, 2, 1] and z_array("") == []
assert find_all("abracadabra", "abra") == [0, 7]
assert smallest_period("ababab") == 2 and smallest_period("abcab") == 5
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <string.h>

/* Fills z[i] with the length of the longest common prefix of text and text + i. */
void z_array(const char *text, size_t length, size_t *z) {
    if (length > 0) z[0] = length;
    for (size_t index = 1, left = 0, right = 0; index < length; index++) { /* [left, right) matches a prefix */
        size_t matched = 0;
        if (index < right) matched = z[index - left] < right - index ? z[index - left] : right - index;
        while (index + matched < length && text[matched] == text[index + matched]) matched++;
        z[index] = matched;
        if (index + matched > right) {
            left = index;
            right = index + matched;
        }
    }
}

int main(void) {
    size_t z[7], expected[] = {7, 1, 0, 0, 3, 1, 0};
    z_array("aabcaab", 7, z);
    assert(memcmp(z, expected, sizeof z) == 0);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <string>
#include <vector>

/// Returns, for each position, the longest common prefix of text and its suffix from there.
std::vector<std::size_t> z_array(const std::string& text) {
    std::vector<std::size_t> z(text.size());
    if (!text.empty()) z[0] = text.size();
    for (std::size_t index = 1, left = 0, right = 0; index < text.size(); ++index) {
        if (index < right) z[index] = std::min(z[index - left], right - index);
        while (index + z[index] < text.size() && text[z[index]] == text[index + z[index]]) ++z[index];
        if (index + z[index] > right) left = index, right = index + z[index];
    }
    return z;
}

/// Returns every position of a non-empty pattern in text; neither may contain a zero character.
std::vector<std::size_t> find_all(const std::string& text, const std::string& pattern) {
    const auto z = z_array(pattern + '\0' + text);
    std::vector<std::size_t> found;
    for (std::size_t start = 0; start < text.size(); ++start)
        if (z[start + pattern.size() + 1] == pattern.size()) found.push_back(start);
    return found;
}

int main() {
    assert((z_array("aabcaab") == std::vector<std::size_t>{7, 1, 0, 0, 3, 1, 0}));
    assert((find_all("abababa", "aba") == std::vector<std::size_t>{0, 2, 4}));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(ZArray("aabcaab").SequenceEqual([7, 1, 0, 0, 3, 1, 0]));
Check(SmallestPeriod("abcabcabc") == 3 && SmallestPeriod("abcab") == 5);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns, for each position, the longest common prefix of text and its suffix from there.
    public static int[] ZArray(string text)
    {
        var z = new int[text.Length];
        if (text.Length > 0) z[0] = text.Length;
        for (int index = 1, left = 0, right = 0; index < text.Length; index++)
        {
            if (index < right) z[index] = Math.Min(z[index - left], right - index);
            while (index + z[index] < text.Length && text[z[index]] == text[index + z[index]]) z[index]++;
            if (index + z[index] > right) (left, right) = (index, index + z[index]);
        }
        return z;
    }

    // Returns the length of the shortest block whose repetition gives text.
    public static int SmallestPeriod(string text)
    {
        var z = ZArray(text);
        return Enumerable.Range(1, text.Length - 1)
            .FirstOrDefault(period => text.Length % period == 0 && period + z[period] == text.Length, text.Length);
    }
}
```

### Go

```go
package main

import "slices"

// zArray returns, for each position, the longest common prefix of text and its suffix from there.
func zArray(text string) []int {
	z := make([]int, len(text))
	left, right := 0, 0 // text[left:right] matches a prefix
	for index := range z {
		if index == 0 {
			z[0] = len(text)
			continue
		}
		if index < right {
			z[index] = min(z[index-left], right-index)
		}
		for index+z[index] < len(text) && text[z[index]] == text[index+z[index]] {
			z[index]++
		}
		if index+z[index] > right {
			left, right = index, index+z[index]
		}
	}
	return z
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(slices.Equal(zArray("aabcaab"), []int{7, 1, 0, 0, 3, 1, 0}))
	check(slices.Equal(zArray("aaaa"), []int{4, 3, 2, 1}))
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns, for each position, the longest common prefix of text and its suffix from there. */
    static int[] zArray(String text) {
        int length = text.length();
        int[] z = new int[length];
        if (length > 0) z[0] = length;
        for (int index = 1, left = 0, right = 0; index < length; index++) {
            if (index < right) z[index] = Math.min(z[index - left], right - index);
            while (index + z[index] < length && text.charAt(z[index]) == text.charAt(index + z[index])) z[index]++;
            if (index + z[index] > right) {
                left = index;
                right = index + z[index];
            }
        }
        return z;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(Arrays.equals(zArray("aabcaab"), new int[] {7, 1, 0, 0, 3, 1, 0}));
        check(Arrays.equals(zArray("aaaa"), new int[] {4, 3, 2, 1}) && zArray("").length == 0);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns, for each position, the longest common prefix of text and its suffix from there. */
function zArray(text) {
  const z = new Array(text.length).fill(0);
  if (text.length > 0) z[0] = text.length;
  let [left, right] = [0, 0]; // text.slice(left, right) matches a prefix
  for (let index = 1; index < text.length; index += 1) {
    if (index < right) z[index] = Math.min(z[index - left], right - index);
    while (index + z[index] < text.length && text[z[index]] === text[index + z[index]]) z[index] += 1;
    if (index + z[index] > right) [left, right] = [index, index + z[index]];
  }
  return z;
}

/** Returns every position of a non-empty pattern in text; neither may contain a zero character. */
function findAll(text, pattern) {
  const z = zArray(`${pattern}\0${text}`).slice(pattern.length + 1);
  return [...z.keys()].filter((start) => z[start] === pattern.length);
}

assert.deepEqual(zArray('aabcaab'), [7, 1, 0, 0, 3, 1, 0]);
assert.deepEqual(findAll('abababa', 'aba'), [0, 2, 4]);
```

### Rust

```rust
/// Returns, for each position, the longest common prefix of text and its suffix from there.
fn z_array(text: &[u8]) -> Vec<usize> {
    let mut z = vec![0; text.len()];
    let (mut left, mut right) = (0, 0); // text[left..right] matches a prefix
    for index in 1..text.len() {
        let mut matched = if index < right { z[index - left].min(right - index) } else { 0 };
        while index + matched < text.len() && text[matched] == text[index + matched] {
            matched += 1;
        }
        z[index] = matched;
        if index + matched > right {
            (left, right) = (index, index + matched);
        }
    }
    if let Some(first) = z.first_mut() {
        *first = text.len();
    }
    z
}

fn main() {
    assert_eq!(z_array(b"aabcaab"), [7, 1, 0, 0, 3, 1, 0]);
    assert_eq!(z_array(b"aaaa"), [4, 3, 2, 1]);
}
```

## Variants

- **On the reversed string**: gives matches with the end, for finding patterns with one wrong character.
- **Number of different substrings**: add characters one at a time, O(n^2) in total.
- **Manacher's algorithm**: uses the same window idea to find all palindromes in O(n).

## When to use / signals in a problem

- Searching for a pattern, when you want code that is short and easy to check.
- Comparing the beginning of a string with all its later parts.
- Periods and repeated blocks.
- Works on lists of numbers too.

## Pitfalls

- Forgetting the limit `right - index`. Beyond the window nothing is known yet.
- A separator that also appears in the text.
- Different conventions for `z[0]`.
- Updating the window even when the new match does not reach further right.

## Notes

The Z-array and the prefix function of KMP hold the same information, and each can be computed from the other in O(n). Choose the one whose meaning fits the question better.
