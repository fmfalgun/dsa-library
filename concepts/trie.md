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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>

typedef struct Node {
    struct Node *children[26]; /* one slot per letter a..z */
    bool ends_word;
} Node;

/* Returns an empty node. Aborts when out of memory. */
Node *new_node(void) {
    Node *node = calloc(1, sizeof *node);
    if (node == NULL) abort();
    return node;
}

/* Adds a word of the letters a..z. */
void insert(Node *root, const char *word) {
    for (; *word != '\0'; word++) {
        Node **child = &root->children[*word - 'a'];
        if (*child == NULL) *child = new_node();
        root = *child;
    }
    root->ends_word = true;
}

/* Returns the node reached by text, or NULL. */
const Node *follow(const Node *root, const char *text) {
    for (; root != NULL && *text != '\0'; text++) root = root->children[*text - 'a'];
    return root;
}

/* Returns whether the word itself was inserted. */
bool contains(const Node *root, const char *word) {
    const Node *node = follow(root, word);
    return node != NULL && node->ends_word;
}

/* Frees a whole trie. */
void free_trie(Node *root) {
    if (root == NULL) return;
    for (int letter = 0; letter < 26; letter++) free_trie(root->children[letter]);
    free(root);
}

int main(void) {
    Node *root = new_node();
    insert(root, "car");
    insert(root, "cart");
    assert(contains(root, "car") && !contains(root, "ca") && !contains(root, "dog"));
    assert(follow(root, "ca") != NULL); /* a prefix, but not a word */
    free_trie(root);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <map>
#include <memory>
#include <string>
#include <vector>

class Trie {
public:
    /// Adds a word.
    void insert(const std::string& word) {
        Node* node = &root_;
        for (char letter : word) {
            auto& child = node->children[letter];
            if (!child) child = std::make_unique<Node>();
            node = child.get();
        }
        node->ends_word = true;
    }

    /// Returns all words that start with prefix, in alphabetical order.
    std::vector<std::string> with_prefix(const std::string& prefix) const {
        const Node* node = &root_;
        for (char letter : prefix) {
            auto child = node->children.find(letter);
            if (child == node->children.end()) return {};
            node = child->second.get();
        }
        std::vector<std::string> words;
        collect(*node, prefix, words);
        return words;
    }

private:
    struct Node {
        std::map<char, std::unique_ptr<Node>> children;
        bool ends_word = false;
    };

    /// Adds every word at or below node.
    static void collect(const Node& node, const std::string& text, std::vector<std::string>& words) {
        if (node.ends_word) words.push_back(text);
        for (const auto& [letter, child] : node.children) collect(*child, text + letter, words);
    }

    Node root_;
};

int main() {
    Trie trie;
    for (const char* word : {"cat", "car", "cart", "dog"}) trie.insert(word);
    assert((trie.with_prefix("car") == std::vector<std::string>{"car", "cart"}));
    assert(trie.with_prefix("").size() == 4 && trie.with_prefix("x").empty());
}
```

### C# (.NET)

```csharp
using static Algorithms;

var root = new TrieNode();
foreach (var word in new[] { "cat", "car", "cart", "dog" }) root.Insert(word);
Check(Follow(root, "car")!.Words("car").SequenceEqual(["car", "cart"]));
Check(Follow(root, "ca") is { EndsWord: false } && Follow(root, "x") == null);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the node reached by text, or null.
    public static TrieNode? Follow(TrieNode root, string text)
    {
        TrieNode? node = root;
        foreach (var letter in text) node = node?.Children.GetValueOrDefault(letter);
        return node;
    }
}

class TrieNode
{
    public SortedDictionary<char, TrieNode> Children { get; } = [];
    public bool EndsWord { get; set; }

    // Adds a word below this node.
    public void Insert(string word)
    {
        var node = this;
        foreach (var letter in word)
        {
            if (!node.Children.TryGetValue(letter, out var child)) node.Children[letter] = child = new TrieNode();
            node = child;
        }
        node.EndsWord = true;
    }

    // Yields every word at or below this node; text is the way to it.
    public IEnumerable<string> Words(string text)
    {
        if (EndsWord) yield return text;
        foreach (var (letter, child) in Children)
            foreach (var word in child.Words(text + letter)) yield return word;
    }
}
```

### Go

```go
package main

type trie struct {
	children map[rune]*trie
	endsWord bool
}

// newTrie returns an empty trie.
func newTrie() *trie { return &trie{children: map[rune]*trie{}} }

// insert adds a word.
func (t *trie) insert(word string) {
	for _, letter := range word {
		if t.children[letter] == nil {
			t.children[letter] = newTrie()
		}
		t = t.children[letter]
	}
	t.endsWord = true
}

// follow returns the node reached by text, or nil.
func (t *trie) follow(text string) *trie {
	for _, letter := range text {
		if t = t.children[letter]; t == nil {
			return nil
		}
	}
	return t
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	root := newTrie()
	for _, word := range []string{"cat", "car", "cart"} {
		root.insert(word)
	}
	check(root.follow("car").endsWord && !root.follow("ca").endsWord)
	check(root.follow("dog") == nil)
}
```

### Java

```java
import java.util.*;

public class Main {
    private final Map<Character, Main> children = new TreeMap<>(); // each object is one node
    private boolean endsWord = false;

    /** Adds a word below this node. */
    void insert(String word) {
        Main node = this;
        for (char letter : word.toCharArray()) {
            node = node.children.computeIfAbsent(letter, key -> new Main());
        }
        node.endsWord = true;
    }

    /** Returns all words that start with prefix, in alphabetical order. */
    List<String> withPrefix(String prefix) {
        Main node = this;
        for (char letter : prefix.toCharArray()) {
            node = node.children.get(letter);
            if (node == null) return List.of();
        }
        List<String> words = new ArrayList<>();
        node.collect(prefix, words);
        return words;
    }

    /** Adds every word at or below this node; text is the way to it. */
    private void collect(String text, List<String> words) {
        if (endsWord) words.add(text);
        children.forEach((letter, child) -> child.collect(text + letter, words));
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main trie = new Main();
        for (String word : List.of("cat", "car", "cart", "dog")) trie.insert(word);
        check(trie.withPrefix("car").equals(List.of("car", "cart")));
        check(trie.withPrefix("").size() == 4 && trie.withPrefix("x").isEmpty());
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

class Trie {
  #children = new Map();
  #endsWord = false;

  /** Adds a word below this node. */
  insert(word) {
    let node = this;
    for (const letter of word) {
      if (!node.#children.has(letter)) node.#children.set(letter, new Trie());
      node = node.#children.get(letter);
    }
    node.#endsWord = true;
  }

  /** Returns all words that start with prefix, in order of insertion. */
  withPrefix(prefix) {
    let node = this;
    for (const letter of prefix) node = node?.#children.get(letter);
    return node ? [...node.#words(prefix)] : [];
  }

  /** Yields every word at or below this node; text is the way to it. */
  * #words(text) {
    if (this.#endsWord) yield text;
    for (const [letter, child] of this.#children) yield* child.#words(text + letter);
  }
}

const trie = new Trie();
for (const word of ['cat', 'car', 'cart', 'dog']) trie.insert(word);
assert.deepEqual(trie.withPrefix('car'), ['car', 'cart']);
assert.deepEqual(trie.withPrefix('x'), []);
```

### Rust

```rust
use std::collections::BTreeMap;

#[derive(Default)]
struct Trie {
    children: BTreeMap<char, Trie>,
    ends_word: bool,
}

impl Trie {
    /// Adds a word below this node.
    fn insert(&mut self, word: &str) {
        let mut node = self;
        for letter in word.chars() {
            node = node.children.entry(letter).or_default();
        }
        node.ends_word = true;
    }

    /// Returns the node reached by text.
    fn follow(&self, text: &str) -> Option<&Trie> {
        text.chars().try_fold(self, |node, letter| node.children.get(&letter))
    }

    /// Adds every word at or below this node; text is the way to it.
    fn collect(&self, text: &str, words: &mut Vec<String>) {
        if self.ends_word {
            words.push(text.to_string());
        }
        for (letter, child) in &self.children {
            child.collect(&format!("{text}{letter}"), words);
        }
    }
}

fn main() {
    let mut trie = Trie::default();
    for word in ["cat", "car", "cart", "dog"] {
        trie.insert(word);
    }
    let mut words = Vec::new();
    trie.follow("car").expect("the prefix exists").collect("car", &mut words);
    assert_eq!(words, ["car", "cart"]);
    assert!(trie.follow("x").is_none() && trie.follow("ca").is_some_and(|node| !node.ends_word));
}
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
