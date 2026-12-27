---
slug: sliding-window
kind: concept
title: Sliding window
summary: Maintain a contiguous range and update its answer incrementally as the range moves.
type: technique
aliases: [moving window]
prerequisites: [arrays]
related: [two-pointers]
complexity:
  slide-one-step: {time: "O(1) amortized", space: "O(1)"}
tags: [arrays, strings, sliding-window]
status: draft
show_on: [portfolio]
created: 2026-11-18
updated: 2026-12-27
---

## Intuition

When the question is about every contiguous range of some kind, consecutive ranges share almost all their elements. Reuse the previous answer: add the element that enters, remove the one that leaves.

## How it works

Keep `left` and `right` indices and a summary of the elements between them (a sum, a count map, a deque). Extend `right` one step at a time; move `left` forward while the window breaks the condition (variable size) or after every step (fixed size).

## Operations and complexity

Each index moves at most n times, so the whole scan is O(n) time. Space depends on the summary: O(1) for a sum, O(k) for a count map or deque.

## Implementation

```python
"""Sliding windows: fixed size, longest valid, and shortest valid."""

from collections import Counter


def largest_window_sum(values, size):
    """Return the largest sum of size neighbouring values (1 <= size <= len(values))."""
    current = best = sum(values[:size])
    for right in range(size, len(values)):
        current += values[right] - values[right - size]
        best = max(best, current)
    return best


def longest_unique_substring(text):
    """Return the length of the longest part of text without a repeated character."""
    last_seen, left, best = {}, 0, 0
    for right, character in enumerate(text):
        left = max(left, last_seen.get(character, -1) + 1)
        last_seen[character] = right
        best = max(best, right - left + 1)
    return best


def shortest_with_sum(values, target):
    """Return the length of the shortest part with sum >= target > 0, or 0 if there is none.

    The values must not be negative.
    """
    left = current = 0
    best = len(values) + 1
    for right, value in enumerate(values):
        current += value
        while current >= target:
            best = min(best, right - left + 1)
            current -= values[left]
            left += 1
    return best if best <= len(values) else 0


def smallest_covering_window(text, required):
    """Return the shortest part of text holding every character of required, with counts."""
    missing, still_needed = Counter(required), len(required)
    left, best = 0, None
    for right, character in enumerate(text):
        still_needed -= missing[character] > 0
        missing[character] -= 1
        while still_needed == 0:
            if best is None or right - left < best[1] - best[0]:
                best = (left, right)
            missing[text[left]] += 1
            still_needed += missing[text[left]] > 0
            left += 1
    return "" if best is None else text[best[0] : best[1] + 1]


assert largest_window_sum([2, 1, 5, 1, 3, 2], 3) == 9
assert longest_unique_substring("abcabcbb") == 3 and longest_unique_substring("abba") == 2
assert shortest_with_sum([2, 3, 1, 2, 4, 3], 7) == 2 and shortest_with_sum([1, 1], 5) == 0
assert smallest_covering_window("ADOBECODEBANC", "ABC") == "BANC"
```

For a **longest** window, shrink while it is invalid and record after shrinking. For a **shortest** window, shrink while it is valid and record before each step.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>

/* Returns the length of the longest part of text without a repeated byte. */
size_t longest_unique(const char *text) {
    size_t next_start[256] = {0}, start = 0, longest = 0; /* next_start: just after the last use */
    for (size_t end = 0; text[end] != '\0'; end++) {
        unsigned char letter = (unsigned char)text[end];
        if (next_start[letter] > start) start = next_start[letter];
        next_start[letter] = end + 1;
        if (end + 1 - start > longest) longest = end + 1 - start;
    }
    return longest;
}

int main(void) {
    assert(longest_unique("abcabcbb") == 3 && longest_unique("bbbb") == 1);
    assert(longest_unique("abba") == 2 && longest_unique("") == 0);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <numeric>
#include <vector>

/// Returns the largest sum of size neighbouring values (1 <= size <= number of values).
int largest_window_sum(const std::vector<int>& values, std::size_t size) {
    int sum = std::accumulate(values.begin(), values.begin() + size, 0), largest = sum;
    for (std::size_t end = size; end < values.size(); ++end) {
        sum += values[end] - values[end - size];  // one enters, one leaves
        largest = std::max(largest, sum);
    }
    return largest;
}

/// Returns the shortest range of positive values with a sum of at least target, or 0.
std::size_t shortest_with_sum(const std::vector<int>& values, int target) {
    std::size_t start = 0, shortest = 0;
    int sum = 0;
    for (std::size_t end = 0; end < values.size(); ++end) {
        sum += values[end];
        for (; sum >= target; sum -= values[start++])
            if (shortest == 0 || end + 1 - start < shortest) shortest = end + 1 - start;
    }
    return shortest;
}

int main() {
    assert(largest_window_sum({2, 1, 5, 1, 3, 2}, 3) == 9);
    assert(shortest_with_sum({2, 3, 1, 2, 4, 3}, 7) == 2 && shortest_with_sum({1, 1}, 5) == 0);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(LongestUnique("abcabcbb") == "abc" && LongestUnique("abba") == "ab");
Check(LongestUnique("") == "");

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the longest part of text without a repeated character.
    public static string LongestUnique(string text)
    {
        var lastSeen = new Dictionary<char, int>();
        var start = 0;
        var longest = "";
        for (var end = 0; end < text.Length; end++)
        {
            // Math.Max: an old position left of the window must not move start back.
            if (lastSeen.TryGetValue(text[end], out var position)) start = Math.Max(start, position + 1);
            lastSeen[text[end]] = end;
            if (end + 1 - start > longest.Length) longest = text[start..(end + 1)];
        }
        return longest;
    }
}
```

### Go

```go
package main

// shortestWithSum returns the length of the shortest range of positive values
// with a sum of at least target, or 0 if there is none.
func shortestWithSum(values []int, target int) int {
	start, sum, shortest := 0, 0, 0
	for end, value := range values {
		sum += value
		for ; sum >= target; start++ {
			if length := end + 1 - start; shortest == 0 || length < shortest {
				shortest = length
			}
			sum -= values[start]
		}
	}
	return shortest
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(shortestWithSum([]int{2, 3, 1, 2, 4, 3}, 7) == 2)
	check(shortestWithSum([]int{1, 1}, 5) == 0)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** Returns the shortest part of text with all letters of required (with repeats), or "". */
    static String smallestCoveringWindow(String text, String required) {
        Map<Character, Integer> missing = new HashMap<>(); // below 0: more than needed
        for (char letter : required.toCharArray()) missing.merge(letter, 1, Integer::sum);
        int lettersLeft = required.length();
        int start = 0;
        String best = "";
        for (int end = 0; end < text.length(); end++) {
            if (missing.merge(text.charAt(end), -1, Integer::sum) >= 0) lettersLeft--;
            while (lettersLeft == 0 && start <= end) {
                if (best.isEmpty() || end + 1 - start < best.length()) best = text.substring(start, end + 1);
                if (missing.merge(text.charAt(start++), 1, Integer::sum) > 0) lettersLeft++;
            }
        }
        return best;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(smallestCoveringWindow("ADOBECODEBANC", "ABC").equals("BANC"));
        check(smallestCoveringWindow("a", "aa").isEmpty());
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the longest part of text without a repeated character. */
function longestUnique(text) {
  const lastSeen = new Map();
  let start = 0;
  let longest = '';
  for (let end = 0; end < text.length; end += 1) {
    // Math.max: an old position left of the window must not move start back.
    start = Math.max(start, (lastSeen.get(text[end]) ?? -1) + 1);
    lastSeen.set(text[end], end);
    if (end + 1 - start > longest.length) longest = text.slice(start, end + 1);
  }
  return longest;
}

assert.equal(longestUnique('abcabcbb'), 'abc');
assert.equal(longestUnique('abba'), 'ab');
assert.equal(longestUnique(''), '');
```

### Rust

```rust
use std::collections::HashMap;

/// Returns the largest sum of size neighbouring values, or None if there are too few.
fn largest_window_sum(values: &[i32], size: usize) -> Option<i32> {
    let mut sum: i32 = values.get(..size)?.iter().sum();
    let mut largest = sum;
    for end in size..values.len() {
        sum += values[end] - values[end - size]; // one enters, one leaves
        largest = largest.max(sum);
    }
    Some(largest)
}

/// Returns the length of the longest part of text without a repeated character.
fn longest_unique(text: &str) -> usize {
    let mut last_seen = HashMap::new();
    let (mut start, mut longest) = (0, 0);
    for (end, letter) in text.chars().enumerate() {
        if let Some(position) = last_seen.insert(letter, end) {
            start = start.max(position + 1);
        }
        longest = longest.max(end + 1 - start);
    }
    longest
}

fn main() {
    assert_eq!(largest_window_sum(&[2, 1, 5, 1, 3, 2], 3), Some(9));
    assert_eq!(largest_window_sum(&[1], 3), None);
    assert_eq!((longest_unique("abcabcbb"), longest_unique("abba")), (3, 2));
}
```

## Variants

- Fixed-size window.
- Variable-size window (longest or shortest range satisfying a condition).
- Windows whose summary is not invertible (maximum, minimum): use a `monotonic-deque`.

## When to use / signals in a problem

"Subarray" or "substring", "every window of size k", "longest/shortest range such that...", and all elements non-negative when sums are involved.

## Pitfalls

- Variable windows with negative numbers: shrinking no longer restores validity, so use prefix sums instead.
- Off-by-one when removing `a[i - k]`.

## Notes

Closely related to `two-pointers`: a variable window is two pointers moving the same way.
