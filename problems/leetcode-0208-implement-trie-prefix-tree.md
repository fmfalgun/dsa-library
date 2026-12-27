---
slug: leetcode-0208-implement-trie-prefix-tree
kind: problem
title: "Implement Trie (Prefix Tree)"
summary: "Build a trie that stores words and answers word and prefix queries."
source: leetcode
source_id: "208"
url: https://leetcode.com/problems/implement-trie-prefix-tree/
difficulty: Medium
uses: [trie]
languages: [python]
tags: [tries, strings]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Build a class that can insert a word, tell whether exactly this word was inserted, and tell whether any inserted word starts with a given prefix.

## Constraints

Words of up to about 2000 lowercase letters and up to about 3 * 10^4 calls. Check the judge page for the exact limits.

## Key observation

Words with a common beginning share the same path from the root. A query only walks along its own letters, so its time does not depend on how many words are stored.

## Approaches

### Brute force

Keep a list of words and scan it. O(n * length) per query. A set makes word queries fast, but not prefix queries.

### Optimal: trie

Each node maps a letter to a child node and has a mark for the end of a word. O(length) per call.

## Solution

```python
class Trie:
    """Stores words by sharing their common beginnings."""

    def __init__(self) -> None:
        self.children: dict[str, "Trie"] = {}
        self.ends_word = False

    def insert(self, word: str) -> None:
        """Add a word."""
        node = self
        for letter in word:
            node = node.children.setdefault(letter, Trie())
        node.ends_word = True

    def search(self, word: str) -> bool:
        """Return whether exactly this word was inserted."""
        node = self._follow(word)
        return node is not None and node.ends_word

    def starts_with(self, prefix: str) -> bool:
        """Return whether some inserted word starts with prefix."""
        return self._follow(prefix) is not None

    def _follow(self, text: str) -> "Trie | None":
        """Return the node reached by text, or None."""
        node = self
        for letter in text:
            node = node.children.get(letter)
            if node is None:
                return None
        return node


trie = Trie()
trie.insert("apple")
assert trie.search("apple") and not trie.search("app") and trie.starts_with("app")
trie.insert("app")
assert trie.search("app") and not trie.starts_with("b")
```

## Edge cases and pitfalls

- Without the end mark, `app` seems to be stored after inserting only `apple`.
- Every stored word is also a prefix of itself.
- Both queries share the same walk, so write it once.

## What this problem teaches

How a `trie` works and why it beats a `hash-table` when questions are about prefixes.
