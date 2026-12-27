---
slug: trie
kind: concept
title: Trie
summary: A tree where each edge is a character, so words with the same beginning share a path and lookups depend only on word length.
type: data-structure
aliases: [prefix tree, digital tree]
complexity:
  insert: {time: "O(L)", space: "O(L)"}
  search: {time: "O(L)", space: "O(1)"}
  prefix-search: {time: "O(L)", space: "O(1)"}
prerequisites: [binary-tree, hash-table]
tags: [tries, strings, trees]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

When your phone suggests words, it follows your letters one by one: c, a, r. Everything below that point starts with "car". Words that begin the same share the same path, so the beginning is stored only once.

## How it works

The root stands for the empty string. Each edge has a character. A node spells the characters on its path from the root, and a mark shows whether a word ends there.

Storing `car`, `cat`, `care`, `do`; `*` marks the end of a word:

```text
root
 |- c - a - r*  - e*
 |       \- t*
 |- d - o*
```

- **Insert**: follow the characters, creating missing nodes, and mark the last one.
- **Search**: follow the characters. The word exists if the path exists and the last node is marked.
- **Prefix search**: the same, without checking the mark.
- **Delete**: remove the mark, then remove nodes going up that have no children and no mark.

In the example, "ca" is a prefix but not a word, because its node has no mark.

## Operations and complexity

L is the length of the word. The number of stored words does not matter.

| Operation | Time |
| --- | --- |
| insert, search, delete | O(L) |
| prefix check | O(L) |
| list all k characters of matches below a prefix | O(L + size of that subtree) |

| Children stored as | Per step | Memory per node |
| --- | --- | --- |
| array of 26 or 256 | O(1) | large, mostly empty |
| hash table | O(1) expected | only what is used |
| sorted list | O(log alphabet) | small |

| Compared with a hash table | |
| --- | --- |
| Trie | finds by prefix, gives sorted order, no collisions |
| Hash table | less memory, faster for exact lookups; hashing also reads all L characters |

## Implementation

```python
"""Trie with exact search, prefix listing and deletion."""


class TrieNode:
    """Links by character, and whether a word ends here."""

    def __init__(self):
        """Create a node without children."""
        self.children = {}
        self.is_word = False


class Trie:
    """Set of words that can be searched by prefix."""

    def __init__(self, words=()):
        """Insert all the given words."""
        self._root = TrieNode()
        for word in words:
            self.insert(word)

    def insert(self, word):
        """Add word."""
        node = self._root
        for character in word:
            node = node.children.setdefault(character, TrieNode())
        node.is_word = True

    def _follow(self, text):
        """Return the node reached by text, or None if the path does not exist."""
        node = self._root
        for character in text:
            node = node.children.get(character)
            if node is None:
                return None
        return node

    def __contains__(self, word):
        """Return whether word was inserted."""
        node = self._follow(word)
        return node is not None and node.is_word

    def with_prefix(self, prefix):
        """Return all words that start with prefix, in alphabetical order."""
        found = []
        start = self._follow(prefix)
        waiting = [(prefix, start)] if start is not None else []
        while waiting:
            text, node = waiting.pop()
            if node.is_word:
                found.append(text)
            for character in sorted(node.children, reverse=True):
                waiting.append((text + character, node.children[character]))
        return found

    def delete(self, word):
        """Remove word and the nodes only it needed; return whether it was present."""
        if word not in self:
            return False
        path = [self._root]
        for character in word:
            path.append(path[-1].children[character])
        path[-1].is_word = False
        for character in reversed(word):
            node = path.pop()
            if node.children or node.is_word:
                break
            del path[-1].children[character]
        return True


words = Trie(["car", "cat", "care", "do"])
assert "car" in words and "ca" not in words and "dog" not in words
assert words.with_prefix("ca") == ["car", "care", "cat"]
assert words.with_prefix("x") == []
assert words.delete("care") and not words.delete("care")
assert words.with_prefix("") == ["car", "cat", "do"]
```

## Variants

- **Compressed trie (radix tree)**: joins chains with only one child into one edge. Linux uses radix trees, and IP routing uses them for the longest matching prefix.
- **Binary trie**: stores numbers bit by bit. Finds the largest XOR with a given number.
- **Ternary search tree**: three children per node (smaller, equal, larger). Less memory.
- **Suffix trie and suffix tree**: hold all suffixes of a text, for substring search.
- **Aho-Corasick**: a trie with failure links that finds many words in a text at once.
- **Counting trie**: each node stores how many words pass through it.

## When to use / signals in a problem

- Autocomplete, spell checking, dictionaries.
- "Starts with", longest common prefix, shortest unique prefix.
- Word search in a grid: the trie stops a path early when no word begins that way.
- Maximum XOR of two numbers.

## Pitfalls

- Forgetting the end mark, so that every prefix counts as a word.
- Deleting nodes that other words still use.
- Memory: a 26-slot array per node, with 8-byte pointers, costs over 200 bytes for each character stored.
- In Python, writing `children = {}` as a class attribute makes all nodes share one dictionary.

## Notes

For words with a total of T characters, a trie has at most T + 1 nodes. The more the words share prefixes, the fewer it has: the example has 12 characters in total but only 7 nodes besides the root.
