---
slug: b-tree
kind: concept
title: B-tree and B+ tree
summary: Balanced search trees with many keys per node, built to need very few disk reads; the standard database index.
type: data-structure
aliases: [b+ tree, multiway search tree]
complexity:
  search: {time: "O(log n)", space: "O(1)"}
  insert: {time: "O(log n)", space: "O(log n)"}
  delete: {time: "O(log n)", space: "O(log n)"}
prerequisites: [binary-search-tree, binary-search]
related: [red-black-tree]
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

Reading from a disk is thousands of times slower than reading from memory, and a disk always reads a whole block. So put hundreds of keys in one node that fills a block. With 200 children per node, three levels already reach 8 million keys.

## How it works

**B-tree of order m** (m = the most children a node may have):

- every node has at most m children and m - 1 keys
- every node except the root has at least ceil(m/2) children, or ceil(m/2) - 1 keys if it is a leaf
- the root has at least 2 children, unless it is a leaf
- a node with k children has k - 1 sorted keys, which separate the children's ranges
- all leaves are on the same level

**Search**: find the place among the node's keys, then follow one child.

**Insert**: add the key to the right leaf. If it now has m keys, split it: the middle key moves up to the parent, and the two halves become separate nodes. The parent may overflow in turn. When the root splits, the tree grows by one level. It always grows at the top, which is why all leaves stay level.

Order 3 (at most 2 keys), inserting 10, 20, 30, 40, 50:

```text
10, 20         [10 20]
30             [10 20 30] splits, 20 moves up:

                  [20]
                 /    \
              [10]    [30]

40             [30 40]
50             [30 40 50] splits, 40 moves up:

                 [20 40]
                /   |   \
             [10] [30] [50]
```

**Delete**: remove the key from a leaf. An inner key is first replaced by its predecessor or successor, which is in a leaf. If a node gets too small, borrow a key from a sibling through the parent. If neither sibling can spare one, merge with a sibling and pull the separating key down.

**B+ tree** changes two things:

| | B-tree | B+ tree |
| --- | --- | --- |
| records are in | all nodes | leaves only; inner nodes hold only guide keys |
| leaves linked together | no | yes, in sorted order |
| children per inner node | fewer | more, because keys are small, so the tree is flatter |
| range scan | walks up and down the tree | finds the start, then follows the links |
| leaf split | middle key moves up | middle key is **copied** up |

Databases and file systems mostly use B+ trees.

## Operations and complexity

With t = ceil(m/2) and n keys, the height is at most log base t of (n + 1)/2, counted in edges.

| Operation | Disk reads | CPU time |
| --- | --- | --- |
| search | O(log base m of n) | O(log n), with binary search inside nodes |
| insert, delete | O(log base m of n) | O(m log base m of n) |
| range of r records in a B+ tree | O(log base m of n + r / records per leaf) | |

**Finding the order from the block size** is a standard exam task. For a B+ tree inner node with p child pointers: `p * pointer_size + (p - 1) * key_size <= block_size`. With a 4096-byte block, 8-byte keys and 8-byte pointers: 16p - 8 <= 4096, so p = 256.

## Implementation

```python
"""B-tree search and insertion."""

from bisect import bisect_left


class BTreeNode:
    """Sorted keys, and one more child than keys unless it is a leaf."""

    def __init__(self, keys, children=()):
        """Store the keys and children."""
        self.keys = list(keys)
        self.children = list(children)


class BTree:
    """Ordered set of keys; each node has at most `order` children."""

    def __init__(self, order):
        """Start with one empty leaf; order must be at least 3."""
        if order < 3:
            raise ValueError("order must be at least 3")
        self._order = order
        self.root = BTreeNode([])

    def __contains__(self, key):
        """Return whether key is stored."""
        node = self.root
        while True:
            place = bisect_left(node.keys, key)
            if place < len(node.keys) and node.keys[place] == key:
                return True
            if not node.children:
                return False
            node = node.children[place]

    def insert(self, key):
        """Add key unless it is present; the tree grows only when the root splits."""
        if key in self:
            return
        split = self._insert_below(self.root, key)
        if split is not None:
            middle, right = split
            self.root = BTreeNode([middle], [self.root, right])

    def _insert_below(self, node, key):
        """Insert key under node; return (key to move up, new right node) if it split."""
        place = bisect_left(node.keys, key)
        if not node.children:
            node.keys.insert(place, key)
        else:
            split = self._insert_below(node.children[place], key)
            if split is not None:
                middle, right = split
                node.keys.insert(place, middle)
                node.children.insert(place + 1, right)
        return self._split(node) if len(node.keys) == self._order else None

    @staticmethod
    def _split(node):
        """Cut an overfull node in two; return (middle key, new right node)."""
        middle = len(node.keys) // 2
        right = BTreeNode(node.keys[middle + 1 :], node.children[middle + 1 :])
        middle_key = node.keys[middle]
        node.keys = node.keys[:middle]
        node.children = node.children[: middle + 1]
        return middle_key, right


def leaf_depths(node, depth=0):
    """Return the set of depths at which leaves occur."""
    if not node.children:
        return {depth}
    return set().union(*(leaf_depths(child, depth + 1) for child in node.children))


tree = BTree(order=3)
for key in (10, 20, 30, 40, 50):
    tree.insert(key)
assert tree.root.keys == [20, 40]
assert [child.keys for child in tree.root.children] == [[10], [30], [50]]

large = BTree(order=5)
for key in range(1000):
    large.insert(key * 37 % 1000)
assert all(key in large for key in range(1000)) and 1000 not in large
assert len(leaf_depths(large.root)) == 1  # every leaf is on the same level
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>

enum { ORDER = 4 }; /* at most ORDER children and ORDER - 1 keys per node */

typedef struct Node {
    int count, keys[ORDER];           /* one spare key while a node is too full */
    struct Node *children[ORDER + 1]; /* all NULL in a leaf */
} Node;

/* Returns an empty node. Aborts when out of memory. */
static Node *new_node(void) {
    Node *node = calloc(1, sizeof *node);
    if (node == NULL) abort();
    return node;
}

/* Puts key at place, with right as the child after it. */
static void put(Node *node, int place, int key, Node *right) {
    for (int index = node->count++; index > place; index--) {
        node->keys[index] = node->keys[index - 1];
        node->children[index + 1] = node->children[index];
    }
    node->keys[place] = key;
    node->children[place + 1] = right;
}

/* Moves the upper half of a too full node to a new one; *middle gets the key between them. */
static Node *split(Node *node, int *middle) {
    Node *right = new_node();
    int half = node->count / 2;
    *middle = node->keys[half];
    right->count = node->count - half - 1;
    for (int index = 0; index < right->count; index++) right->keys[index] = node->keys[half + 1 + index];
    for (int index = 0; index <= right->count; index++) right->children[index] = node->children[half + 1 + index];
    node->count = half;
    return right;
}

/* Inserts key; returns the new right neighbour if node was split, else NULL. */
static Node *insert_below(Node *node, int key, int *middle) {
    int place = 0;
    while (place < node->count && node->keys[place] < key) place++;
    if (place < node->count && node->keys[place] == key) return NULL;
    if (node->children[0] == NULL) put(node, place, key, NULL);
    else {
        int raised;
        Node *right = insert_below(node->children[place], key, &raised);
        if (right != NULL) put(node, place, raised, right);
    }
    return node->count < ORDER ? NULL : split(node, middle);
}

/* Inserts key and returns the root; only here does the tree grow in height. */
Node *insert(Node *root, int key) {
    int middle;
    Node *right = insert_below(root, key, &middle);
    if (right == NULL) return root;
    Node *top = new_node();
    top->children[0] = root;
    put(top, 0, middle, right);
    return top;
}

/* Returns the number of levels; asserts that all leaves are on the same one. */
int levels(const Node *node) {
    if (node == NULL) return 0;
    int below = levels(node->children[0]);
    for (int index = 1; index <= node->count; index++) assert(levels(node->children[index]) == below);
    return below + 1;
}

/* Frees a whole tree. */
void free_tree(Node *node) {
    if (node == NULL) return;
    for (int index = 0; index <= node->count; index++) free_tree(node->children[index]);
    free(node);
}

int main(void) {
    Node *root = new_node();
    for (int step = 0; step < 1000; step++) root = insert(root, step * 37 % 1000);
    int height = levels(root);
    assert(height >= 5 && height <= 9);
    free_tree(root);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <memory>
#include <utility>
#include <vector>

class BTree {
public:
    /// order is the largest number of children per node (at least 3).
    explicit BTree(std::size_t order) : order_(order), root_(std::make_unique<Node>()) {}

    /// Inserts key once; the tree grows only at the root.
    void insert(int key) {
        insert(*root_, key);
        if (root_->keys.size() < order_) return;
        auto top = std::make_unique<Node>();
        top->children.push_back(std::move(root_));
        split(*top, 0);
        root_ = std::move(top);
    }

    /// Returns whether key is stored.
    bool contains(int key) const {
        const Node* node = root_.get();
        while (true) {
            const std::size_t place = node->place(key);
            if (place < node->keys.size() && node->keys[place] == key) return true;
            if (node->children.empty()) return false;
            node = node->children[place].get();
        }
    }

private:
    struct Node {
        std::vector<int> keys;
        std::vector<std::unique_ptr<Node>> children;  // empty in a leaf

        /// Returns the position of the first key that is not smaller.
        std::size_t place(int key) const { return std::lower_bound(keys.begin(), keys.end(), key) - keys.begin(); }
    };

    /// Inserts key below node; node itself may become too full.
    void insert(Node& node, int key) {
        const std::size_t place = node.place(key);
        if (place < node.keys.size() && node.keys[place] == key) return;
        if (node.children.empty()) {
            node.keys.insert(node.keys.begin() + place, key);
            return;
        }
        insert(*node.children[place], key);
        if (node.children[place]->keys.size() == order_) split(node, place);
    }

    /// Splits a too full child: its middle key moves up into parent.
    static void split(Node& parent, std::size_t place) {
        Node& left = *parent.children[place];
        auto right = std::make_unique<Node>();
        const std::size_t half = left.keys.size() / 2;
        parent.keys.insert(parent.keys.begin() + place, left.keys[half]);
        right->keys.assign(left.keys.begin() + half + 1, left.keys.end());
        left.keys.resize(half);
        for (std::size_t index = half + 1; index < left.children.size(); ++index)
            right->children.push_back(std::move(left.children[index]));
        if (!left.children.empty()) left.children.resize(half + 1);
        parent.children.insert(parent.children.begin() + place + 1, std::move(right));
    }

    std::size_t order_;
    std::unique_ptr<Node> root_;
};

int main() {
    BTree tree(4);
    for (int step = 0; step < 1000; ++step) tree.insert(step * 37 % 1000 * 2);  // even keys only
    for (int key = 0; key < 2000; ++key) assert(tree.contains(key) == (key % 2 == 0));
}
```

### C# (.NET)

```csharp
using static Algorithms;

var tree = new BTree(order: 4);
for (var step = 0; step < 1000; step++) tree.Insert(step * 37 % 1000 * 2); // even keys only
Check(Enumerable.Range(0, 2000).All(key => tree.Contains(key) == (key % 2 == 0)));
Check(LeafDepths(tree.Root).Count == 1);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the depths at which leaves occur; a valid B-tree has only one.
    public static HashSet<int> LeafDepths(BTreeNode node, int depth = 0) =>
        node.Children.Count == 0 ? [depth] : [.. node.Children.SelectMany(child => LeafDepths(child, depth + 1))];
}

class BTreeNode
{
    public List<int> Keys { get; init; } = [];
    public List<BTreeNode> Children { get; init; } = []; // empty in a leaf
}

class BTree(int order)
{
    public BTreeNode Root { get; private set; } = new();

    // Returns whether key is stored.
    public bool Contains(int key)
    {
        for (var node = Root; ;)
        {
            var place = node.Keys.BinarySearch(key);
            if (place >= 0) return true;
            if (node.Children.Count == 0) return false;
            node = node.Children[~place];
        }
    }

    // Inserts key once; the tree grows only at the root.
    public void Insert(int key)
    {
        InsertBelow(Root, key);
        if (Root.Keys.Count < order) return;
        Root = new BTreeNode { Children = [Root] };
        Split(Root, 0);
    }

    // Inserts key below node; node itself may become too full.
    private void InsertBelow(BTreeNode node, int key)
    {
        var place = node.Keys.BinarySearch(key);
        if (place >= 0) return;
        place = ~place; // where the key belongs
        if (node.Children.Count == 0)
        {
            node.Keys.Insert(place, key);
            return;
        }
        InsertBelow(node.Children[place], key);
        if (node.Children[place].Keys.Count == order) Split(node, place);
    }

    // Splits a too full child: its middle key moves up into parent.
    private static void Split(BTreeNode parent, int place)
    {
        var full = parent.Children[place];
        var half = full.Keys.Count / 2;
        parent.Keys.Insert(place, full.Keys[half]);
        parent.Children[place] = new() { Keys = full.Keys[..half], Children = [.. full.Children.Take(half + 1)] };
        parent.Children.Insert(place + 1, new() { Keys = full.Keys[(half + 1)..], Children = [.. full.Children.Skip(half + 1)] });
    }
}
```

### Go

```go
package main

import "slices"

const order = 4 // at most this many children per node

type node struct {
	keys     []int
	children []*node // empty in a leaf
}

// contains reports whether key is stored at or below n.
func (n *node) contains(key int) bool {
	place, found := slices.BinarySearch(n.keys, key)
	if found || len(n.children) == 0 {
		return found
	}
	return n.children[place].contains(key)
}

// insertBelow adds key once; n itself may become too full.
func (n *node) insertBelow(key int) {
	place, found := slices.BinarySearch(n.keys, key)
	switch {
	case found:
		return
	case len(n.children) == 0:
		n.keys = slices.Insert(n.keys, place, key)
	default:
		n.children[place].insertBelow(key)
		n.splitIfFull(place)
	}
}

// splitIfFull splits a too full child: its middle key moves up into n.
func (n *node) splitIfFull(place int) {
	left := n.children[place]
	if len(left.keys) < order {
		return
	}
	half := len(left.keys) / 2
	middle, right := left.keys[half], &node{keys: slices.Clone(left.keys[half+1:])}
	left.keys = left.keys[:half]
	if len(left.children) > 0 {
		right.children = slices.Clone(left.children[half+1:])
		left.children = left.children[:half+1]
	}
	n.keys = slices.Insert(n.keys, place, middle)
	n.children = slices.Insert(n.children, place+1, right)
}

// insert returns the new root; only here does the tree grow in height.
func insert(root *node, key int) *node {
	root.insertBelow(key)
	if len(root.keys) < order {
		return root
	}
	top := &node{children: []*node{root}}
	top.splitIfFull(0)
	return top
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	root := &node{}
	for step := range 1000 {
		root = insert(root, step*37%1000*2) // even keys only
	}
	for key := range 2000 {
		check(root.contains(key) == (key%2 == 0))
	}
}
```

### Java

```java
import java.util.*;

public class Main {
    private static final int ORDER = 4; // at most this many children per node

    /** A node; children is empty in a leaf. */
    record Node(List<Integer> keys, List<Node> children) {
        /** Returns whether key is stored at or below this node. */
        boolean contains(int key) {
            int place = Collections.binarySearch(keys, key);
            if (place >= 0) return true;
            return !children.isEmpty() && children.get(-place - 1).contains(key);
        }

        /** Inserts key once; this node itself may become too full. */
        void insertBelow(int key) {
            int found = Collections.binarySearch(keys, key);
            if (found >= 0) return;
            int place = -found - 1; // where the key belongs
            if (children.isEmpty()) {
                keys.add(place, key);
                return;
            }
            children.get(place).insertBelow(key);
            if (children.get(place).keys().size() == ORDER) split(place);
        }

        /** Splits a too full child: its middle key moves up into this node. */
        void split(int place) {
            Node full = children.get(place);
            int half = full.keys().size() / 2;
            boolean leaf = full.children().isEmpty();
            List<Node> left = leaf ? List.of() : full.children().subList(0, half + 1);
            List<Node> right = leaf ? List.of() : full.children().subList(half + 1, full.children().size());
            keys.add(place, full.keys().get(half));
            children.set(place, copyOf(full.keys().subList(0, half), left));
            children.add(place + 1, copyOf(full.keys().subList(half + 1, full.keys().size()), right));
        }

        /** Returns a node with its own, changeable lists. */
        static Node copyOf(List<Integer> keys, List<Node> children) {
            return new Node(new ArrayList<>(keys), new ArrayList<>(children));
        }
    }

    /** Inserts key and returns the root; only here does the tree grow in height. */
    static Node insert(Node root, int key) {
        root.insertBelow(key);
        if (root.keys().size() < ORDER) return root;
        Node top = Node.copyOf(List.of(), List.of(root));
        top.split(0);
        return top;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Node root = Node.copyOf(List.of(), List.of());
        for (int step = 0; step < 1000; step++) root = insert(root, step * 37 % 1000 * 2); // even keys only
        for (int key = 0; key < 2000; key++) check(root.contains(key) == (key % 2 == 0));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

const ORDER = 4; // at most this many children per node

/** Returns the position of the first key that is not smaller; a node is small, so scanning is fine. */
function placeOf(node, key) {
  const place = node.keys.findIndex((other) => other >= key);
  return place < 0 ? node.keys.length : place;
}

/** Returns whether key is stored at or below node. */
function contains(node, key) {
  const place = placeOf(node, key);
  if (node.keys[place] === key) return true;
  return node.children.length > 0 && contains(node.children[place], key);
}

/** Splits a too full child: its middle key moves up into parent. */
function split(parent, place) {
  const { keys, children } = parent.children[place];
  const half = keys.length >> 1;
  const left = { keys: keys.slice(0, half), children: children.slice(0, half + 1) };
  const right = { keys: keys.slice(half + 1), children: children.slice(half + 1) };
  parent.keys.splice(place, 0, keys[half]);
  parent.children.splice(place, 1, left, right);
}

/** Inserts key once; node itself may become too full. */
function insertBelow(node, key) {
  const place = placeOf(node, key);
  if (node.keys[place] === key) return;
  if (node.children.length === 0) {
    node.keys.splice(place, 0, key);
    return;
  }
  insertBelow(node.children[place], key);
  if (node.children[place].keys.length === ORDER) split(node, place);
}

/** Inserts key and returns the root; only here does the tree grow in height. */
function insert(root, key) {
  insertBelow(root, key);
  if (root.keys.length < ORDER) return root;
  const top = { keys: [], children: [root] };
  split(top, 0);
  return top;
}

let root = { keys: [], children: [] };
for (let step = 0; step < 1000; step += 1) root = insert(root, ((step * 37) % 1000) * 2); // even keys only
for (let key = 0; key < 2000; key += 1) assert.equal(contains(root, key), key % 2 === 0);
```

### Rust

```rust
const ORDER: usize = 4; // at most this many children per node

#[derive(Default)]
struct Node {
    keys: Vec<i32>,
    children: Vec<Node>, // empty in a leaf
}

impl Node {
    /// Returns whether key is stored at or below this node.
    fn contains(&self, key: i32) -> bool {
        match self.keys.binary_search(&key) {
            Ok(_) => true,
            Err(place) => self.children.get(place).is_some_and(|child| child.contains(key)),
        }
    }

    /// Inserts key once; this node itself may become too full.
    fn insert_below(&mut self, key: i32) {
        let Err(place) = self.keys.binary_search(&key) else { return };
        if self.children.is_empty() {
            self.keys.insert(place, key);
            return;
        }
        self.children[place].insert_below(key);
        if self.children[place].keys.len() == ORDER {
            self.split(place);
        }
    }

    /// Splits a too full child: its middle key moves up into this node.
    fn split(&mut self, place: usize) {
        let left = &mut self.children[place];
        let half = left.keys.len() / 2;
        let keys = left.keys.split_off(half + 1);
        let children = if left.children.is_empty() { Vec::new() } else { left.children.split_off(half + 1) };
        let middle = left.keys.remove(half);
        self.keys.insert(place, middle);
        self.children.insert(place + 1, Node { keys, children });
    }
}

/// Inserts key and returns the root; only here does the tree grow in height.
fn insert(mut root: Node, key: i32) -> Node {
    root.insert_below(key);
    if root.keys.len() < ORDER {
        return root;
    }
    let mut top = Node { keys: Vec::new(), children: vec![root] };
    top.split(0);
    top
}

fn main() {
    let mut root = Node::default();
    for step in 0..1000 {
        root = insert(root, step * 37 % 1000 * 2); // even keys only
    }
    assert!((0..2000).all(|key| root.contains(key) == (key % 2 == 0)));
}
```

## Variants

- **B-star tree**: keeps nodes at least two thirds full by sharing keys with siblings before splitting.
- **2-3 tree**: a B-tree of order 3. **2-3-4 tree**: order 4, equivalent to a red-black tree.
- **LSM tree**: collects writes in memory and merges sorted files. Faster writes, used by RocksDB and Cassandra.
- **Bulk loading**: builds a B+ tree from sorted data, bottom up, much faster than single inserts.

## When to use / signals in a problem

- Data on disk or SSD: database indexes (PostgreSQL, MySQL InnoDB, SQLite) and file systems.
- Range queries and sorted scans over large data.
- For exact lookups only, a hash index may be faster, but it cannot do ranges.
- In memory, nodes sized to cache lines can beat binary trees. Rust's `BTreeMap` does this.

## Pitfalls

- Different definitions of "order". Some books use the minimum number of keys or children. Always read the question.
- In a B+ tree leaf split, the key must also stay in the leaf. In an inner node split it moves up and does not stay.
- Splitting the root without creating a new root.
- Random insert order, such as random UUID keys, causes many page splits in databases.

## Notes

For exams, a B-tree of order m and height h (edges) holds at most m^(h+1) - 1 keys and at least 2 * t^h - 1 keys, with t = ceil(m/2). For m = 3 and h = 1 that is 3 to 8 keys.
