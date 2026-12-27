---
slug: leetcode-0049-group-anagrams
kind: problem
title: "Group Anagrams"
summary: "Group the words that consist of the same letters."
source: leetcode
source_id: "49"
url: https://leetcode.com/problems/group-anagrams/
difficulty: Medium
uses: [hash-table]
languages: [python]
tags: [strings, hashing]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Given a list of lowercase words, put words that are rearrangements of each other into the same group. The order of the groups does not matter.

## Constraints

Up to about 10^4 words of up to about 100 letters. Check the judge page for the exact limits.

## Key observation

Two words belong together exactly when their sorted letters are equal. Sorted letters are therefore a key that is the same for the whole group.

## Approaches

### Brute force

Compare every word with every group. O(n^2 * k) time for n words of length k.

### Optimal: hash table with a common key

Use the sorted letters as the key of a dictionary of lists. O(n * k log k) time, O(n * k) space. Counting the 26 letters instead of sorting gives O(n * k).

## Solution

```python
from collections import defaultdict


def group_anagrams(words: list[str]) -> list[list[str]]:
    """Return the words in groups with equal letters."""
    groups: defaultdict[str, list[str]] = defaultdict(list)
    for word in words:
        groups["".join(sorted(word))].append(word)
    return list(groups.values())


assert group_anagrams(["eat", "tea", "tan", "ate", "nat", "bat"]) == [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
assert group_anagrams([""]) == [[""]]
assert group_anagrams(["aab", "abb"]) == [["aab"], ["abb"]]
```

## Edge cases and pitfalls

- The empty word is an anagram of itself.
- Dictionary keys must not be changeable, so use a string or a tuple and not a list.
- A set of letters is not enough as a key, because counts matter: `aab` and `abb` differ.

## What this problem teaches

Finding a canonical form, one representative for all equal things, turns grouping into a `hash-table` lookup.
