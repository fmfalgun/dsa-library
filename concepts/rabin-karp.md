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
