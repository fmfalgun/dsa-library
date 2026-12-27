---
slug: rabin-karp
kind: concept
title: Rabin-Karp algorithm
summary: Finds a pattern by comparing a rolling hash of each text window with the pattern's hash, in O(n + m) expected time.
type: algorithm
aliases: [rolling hash, string hashing, polynomial hash]
complexity:
  average: {time: "O(n + m)", space: "O(1)"}
  worst: {time: "O(n * m)", space: "O(1)"}
prerequisites: [hash-table, sliding-window]
related: [kmp]
tags: [strings, hashing, sliding-window]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Comparing two long texts letter by letter is slow. Comparing two numbers is fast. So give every piece of text a number, its fingerprint, and compare letters only when the fingerprints are equal. The trick is to get the next window's fingerprint from the last one without reading the whole window again.

## How it works

Treat the characters as digits in base b, modulo a large prime q:

```text
hash(c0 c1 ... c(m-1)) = (c0 * b^(m-1) + c1 * b^(m-2) + ... + c(m-1)) mod q
```

**Rolling.** To move the window by one: remove the leading character, shift by one digit, and add the new character.

```text
new = ((old - leading * b^(m-1)) * b + added) mod q
```

With digits, b = 10 and q = 13, the pattern `31` has hash 31 mod 13 = 5. In the text `2314`:

| Window | Value | Hash | Decision |
| --- | --- | --- | --- |
| 23 | 23 | 10 | different, skip |
| 31 | ((10 - 2 * 10) * 10 + 1) mod 13 = 5 | 5 | equal: compare, match |
| 14 | ((5 - 3 * 10) * 10 + 4) mod 13 = 1 | 1 | different, skip |

**Equal hashes do not prove equal text.** Different pieces can have the same hash, which is called a spurious hit. So compare the characters after a hash match. Different hashes do prove that the pieces are different.

## Operations and complexity

| Case | Time |
| --- | --- |
| hash of the pattern and the first window | O(m) |
| each move | O(1) |
| expected total, with few matches | O(n + m) |
| worst case: every window needs a check | O(n * m) |

The worst case happens with many real matches, such as `aa` in `aaaa...`, or when someone chooses the input to cause collisions. A random base prevents the second.

**Prefix hashes** answer more: after O(n) preparation, the hash of any substring takes O(1).

## Implementation

```python
"""Rabin-Karp search, and prefix hashes for comparing any two substrings."""

import random

MODULUS = (1 << 61) - 1  # a large prime, so accidental collisions are very unlikely
BASE = random.randrange(256, MODULUS)


def polynomial_hash(text):
    """Return the hash of text, reading its characters as digits in BASE."""
    value = 0
    for character in text:
        value = (value * BASE + ord(character)) % MODULUS
    return value


def find_all(text, pattern):
    """Return the start of every occurrence of a non-empty pattern."""
    length = len(pattern)
    if length == 0:
        raise ValueError("pattern must not be empty")
    if length > len(text):
        return []
    wanted, window = polynomial_hash(pattern), polynomial_hash(text[:length])
    leading_weight = pow(BASE, length - 1, MODULUS)
    starts = []
    for start in range(len(text) - length + 1):
        if window == wanted and text[start : start + length] == pattern:
            starts.append(start)
        if start + length < len(text):
            window -= ord(text[start]) * leading_weight
            window = (window * BASE + ord(text[start + length])) % MODULUS
    return starts


class PrefixHashes:
    """Hashes of all prefixes, giving the hash of any substring in O(1)."""

    def __init__(self, text):
        """Prepare in O(n)."""
        self._hashes, self._powers = [0], [1]
        for character in text:
            self._hashes.append((self._hashes[-1] * BASE + ord(character)) % MODULUS)
            self._powers.append(self._powers[-1] * BASE % MODULUS)

    def substring(self, start, stop):
        """Return the hash of text[start:stop]."""
        return (self._hashes[stop] - self._hashes[start] * self._powers[stop - start]) % MODULUS


assert find_all("abracadabra", "abra") == [0, 7]
assert find_all("aaaa", "aa") == [0, 1, 2]
assert find_all("abc", "abcd") == [] and find_all("abc", "x") == []
hashes = PrefixHashes("banana")
assert hashes.substring(1, 4) == hashes.substring(3, 6) == polynomial_hash("ana")
assert hashes.substring(0, 3) != hashes.substring(1, 4)
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdint.h>
#include <string.h>

/* Returns the first position of a non-empty pattern in text, or -1. */
long find_first(const char *text, const char *pattern) {
    const uint64_t base = 256, modulus = 1000000007;
    size_t length = strlen(pattern), text_length = strlen(text);
    if (length > text_length) return -1;
    uint64_t wanted = 0, window = 0, highest = 1; /* highest = base^(length - 1) */
    for (size_t index = 0; index < length; index++) {
        wanted = (wanted * base + (unsigned char)pattern[index]) % modulus;
        window = (window * base + (unsigned char)text[index]) % modulus;
        if (index > 0) highest = highest * base % modulus;
    }
    for (size_t start = 0;; start++) {
        /* Equal hashes can be a coincidence, so compare the text too. */
        if (window == wanted && memcmp(text + start, pattern, length) == 0) return (long)start;
        if (start + length == text_length) return -1;
        window = (window + modulus - (unsigned char)text[start] * highest % modulus) % modulus;
        window = (window * base + (unsigned char)text[start + length]) % modulus;
    }
}

int main(void) {
    assert(find_first("the cat sat", "sat") == 8 && find_first("aaaa", "ab") == -1);
    assert(find_first("abc", "abc") == 0 && find_first("a", "abc") == -1);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <cstdint>
#include <string>
#include <vector>

/// Hashes of all prefixes: the hash of any substring then takes O(1).
class PrefixHashes {
public:
    explicit PrefixHashes(const std::string& text) : prefix_(text.size() + 1), power_(text.size() + 1, 1) {
        for (std::size_t index = 0; index < text.size(); ++index) {
            prefix_[index + 1] = (prefix_[index] * base + static_cast<unsigned char>(text[index]) + 1) % modulus;
            power_[index + 1] = power_[index] * base % modulus;
        }
    }

    /// Returns the hash of text[start, stop).
    std::uint64_t substring(std::size_t start, std::size_t stop) const {
        return (prefix_[stop] + modulus - prefix_[start] * power_[stop - start] % modulus) % modulus;
    }

private:
    static constexpr std::uint64_t base = 911, modulus = 1'000'000'007;
    std::vector<std::uint64_t> prefix_, power_;
};

int main() {
    const std::string text = "banana bandana";
    PrefixHashes hashes(text);
    assert(hashes.substring(1, 4) == hashes.substring(3, 6));   // "ana" twice
    assert(hashes.substring(0, 3) == hashes.substring(7, 10));  // "ban" twice
    assert(hashes.substring(0, 3) != hashes.substring(1, 4));
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(FindAll("abababa", "aba").SequenceEqual([0, 2, 4]));
Check(!FindAll("aaaa", "ab").Any() && !FindAll("a", "abc").Any());

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Yields every position of a non-empty pattern in text.
    public static IEnumerable<int> FindAll(string text, string pattern)
    {
        const long numberBase = 65536, modulus = 1_000_000_007;
        if (pattern.Length > text.Length) yield break;
        long wanted = 0, window = 0, highest = 1; // highest = numberBase^(pattern.Length - 1)
        for (var index = 0; index < pattern.Length; index++)
        {
            wanted = (wanted * numberBase + pattern[index]) % modulus;
            window = (window * numberBase + text[index]) % modulus;
            if (index > 0) highest = highest * numberBase % modulus;
        }
        for (var start = 0; ; start++)
        {
            // Equal hashes can be a coincidence, so compare the text too.
            if (window == wanted && string.CompareOrdinal(text, start, pattern, 0, pattern.Length) == 0) yield return start;
            if (start + pattern.Length == text.Length) yield break;
            window = (window + modulus - text[start] * highest % modulus) % modulus;
            window = (window * numberBase + text[start + pattern.Length]) % modulus;
        }
    }
}
```

### Go

```go
package main

import "slices"

const (
	base    = 256
	modulus = 1_000_000_007
)

// findAll returns every position of a non-empty pattern in text.
func findAll(text, pattern string) []int {
	if len(pattern) > len(text) {
		return nil
	}
	wanted, window, highest := 0, 0, 1 // highest = base^(len(pattern)-1)
	for index := range len(pattern) {
		wanted = (wanted*base + int(pattern[index])) % modulus
		window = (window*base + int(text[index])) % modulus
		if index > 0 {
			highest = highest * base % modulus
		}
	}
	var found []int
	for start := 0; ; start++ {
		end := start + len(pattern)
		if window == wanted && text[start:end] == pattern { // equal hashes can be a coincidence
			found = append(found, start)
		}
		if end == len(text) {
			return found
		}
		window = (window + modulus - int(text[start])*highest%modulus) % modulus
		window = (window*base + int(text[end])) % modulus
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	check(slices.Equal(findAll("abababa", "aba"), []int{0, 2, 4}))
	check(findAll("aaaa", "ab") == nil && findAll("a", "abc") == nil)
}
```

### Java

```java
import java.util.*;

public class Main {
    private static final long BASE = 65_536;
    private static final long MODULUS = 1_000_000_007;

    /** Returns every position of a non-empty pattern in text. */
    static List<Integer> findAll(String text, String pattern) {
        List<Integer> found = new ArrayList<>();
        int length = pattern.length();
        if (length > text.length()) return found;
        long wanted = 0;
        long window = 0;
        long highest = 1; // BASE^(length - 1)
        for (int index = 0; index < length; index++) {
            wanted = (wanted * BASE + pattern.charAt(index)) % MODULUS;
            window = (window * BASE + text.charAt(index)) % MODULUS;
            if (index > 0) highest = highest * BASE % MODULUS;
        }
        for (int start = 0; ; start++) {
            // Equal hashes can be a coincidence, so compare the text too.
            if (window == wanted && text.startsWith(pattern, start)) found.add(start);
            if (start + length == text.length()) return found;
            window = (window + MODULUS - text.charAt(start) * highest % MODULUS) % MODULUS;
            window = (window * BASE + text.charAt(start + length)) % MODULUS;
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        check(findAll("abababa", "aba").equals(List.of(0, 2, 4)));
        check(findAll("aaaa", "ab").isEmpty() && findAll("a", "abc").isEmpty());
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

const BASE = 257;
const MODULUS = 1_000_003; // small enough that products stay exact (below 2^53)

/** Returns every position of a non-empty pattern in text. */
function findAll(text, pattern) {
  if (pattern.length > text.length) return [];
  const add = (hash, letter) => (hash * BASE + letter.charCodeAt(0)) % MODULUS;
  const wanted = [...pattern].reduce(add, 0);
  let window = [...text.slice(0, pattern.length)].reduce(add, 0);
  let highest = 1; // BASE^(pattern.length - 1)
  for (let count = 1; count < pattern.length; count += 1) highest = (highest * BASE) % MODULUS;
  const found = [];
  for (let start = 0; ; start += 1) {
    // Equal hashes can be a coincidence, so compare the text too.
    if (window === wanted && text.startsWith(pattern, start)) found.push(start);
    if (start + pattern.length === text.length) return found;
    const without = (window + MODULUS - ((text.charCodeAt(start) * highest) % MODULUS)) % MODULUS;
    window = add(without, text[start + pattern.length]);
  }
}

assert.deepEqual(findAll('abababa', 'aba'), [0, 2, 4]);
assert.deepEqual(findAll('aaaa', 'ab'), []);
assert.deepEqual(findAll('a', 'abc'), []);
```

### Rust

```rust
const BASE: u64 = 256;
const MODULUS: u64 = 1_000_000_007;

/// Returns the hash of a byte string.
fn hash(text: &[u8]) -> u64 {
    text.iter().fold(0, |hash, &letter| (hash * BASE + u64::from(letter)) % MODULUS)
}

/// Returns every position of a non-empty pattern in text.
fn find_all(text: &str, pattern: &str) -> Vec<usize> {
    let (text, pattern) = (text.as_bytes(), pattern.as_bytes());
    if pattern.len() > text.len() {
        return Vec::new();
    }
    let highest = (1..pattern.len()).fold(1, |power, _| power * BASE % MODULUS);
    let (wanted, mut window) = (hash(pattern), hash(&text[..pattern.len()]));
    let mut found = Vec::new();
    for (start, candidate) in text.windows(pattern.len()).enumerate() {
        if start > 0 {
            window = (window + MODULUS - u64::from(text[start - 1]) * highest % MODULUS) % MODULUS;
            window = (window * BASE + u64::from(text[start + pattern.len() - 1])) % MODULUS;
        }
        if window == wanted && candidate == pattern {
            found.push(start); // equal hashes alone can be a coincidence
        }
    }
    found
}

fn main() {
    assert_eq!(find_all("abababa", "aba"), [0, 2, 4]);
    assert!(find_all("aaaa", "ab").is_empty() && find_all("a", "abc").is_empty());
}
```

## Variants

- **Many patterns of the same length**: put their hashes in a set and scan the text once.
- **Longest repeated substring**: binary search on the length, and store the window hashes in a set.
- **Double hashing**: two moduli, when no final comparison is made.
- **Two dimensions**: hash the rows, then the columns, to find a small grid in a large one.
- **Palindromes**: compare a forward hash with a backward hash.
- **Rolling checksums**: `rsync` and backup tools use the idea to find blocks that did not change.

## When to use / signals in a problem

- Many patterns, or many comparisons of substrings.
- Duplicate substrings of a fixed length, such as DNA sequences of length 10.
- Finding copied text.
- For one pattern with a guaranteed time, use KMP or the Z-algorithm.

## Pitfalls

- Skipping the final comparison when correctness must be guaranteed.
- Negative results of `%` in C, C++ and Java. Add the modulus before taking the remainder. Python always gives a non-negative result here.
- Overflow when multiplying two 61-bit numbers. In C++, use `__int128`.
- A small modulus, or giving a character the value 0: then `a` and `aa` have the same hash.
- A fixed, known base in contests, where others can prepare inputs with collisions.

## Notes

With a random base and a prime modulus q, two different strings of length m have the same hash with probability at most (m - 1) / q, because a polynomial of degree m - 1 has at most m - 1 roots.
