---
slug: binary-search-tree
kind: concept
title: Binary search tree
summary: A binary tree where smaller keys go left and larger keys go right, so search, insert and delete follow one path.
type: data-structure
aliases: [bst]
complexity:
  search: {time: "O(h)", space: "O(1)"}
  insert: {time: "O(h)", space: "O(1)"}
  delete: {time: "O(h)", space: "O(1)"}
  sorted-traversal: {time: "O(n)", space: "O(h)"}
variant_of: binary-tree
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

It is binary search turned into a structure. At each node you ask "smaller or larger?" and drop one whole side. Unlike a sorted array, inserting does not shift anything: you only attach a new leaf.

## How it works

**The rule**: for every node, all keys in its left subtree are smaller and all keys in its right subtree are larger. This covers whole subtrees, not just the direct children. As a result, inorder traversal gives sorted keys.

Inserting 50, 30, 70, 20, 40, 60, 80 gives:

```text
          50
        /    \
      30      70
     /  \    /  \
   20   40  60   80
```

**Search 60**: 60 > 50 go right, 60 < 70 go left, found. Three comparisons for seven keys.

**Insert**: search for the key, and attach a new node where the search falls off the tree.

**Delete** has three cases:

1. Leaf: remove it.
2. One child: replace the node with that child.
3. Two children: copy in the inorder successor (the smallest key of the right subtree), then delete the successor. It has no left child, so this is case 1 or 2.

Deleting 50 above puts 60 at the root and removes the old 60, which was a leaf.

**Successor of a node**: if it has a right subtree, the leftmost node there. Otherwise, the closest ancestor for which the node lies in the left subtree.

## Operations and complexity

| Operation | Average (random inserts) | Worst case |
| --- | --- | --- |
| search, insert, delete | O(log n) | O(n) |
| minimum, maximum, successor | O(log n) | O(n) |
| sorted traversal | O(n) | O(n) |
| range query with k results | O(log n + k) | O(n) |
| space | O(n) | O(n) |

The worst case happens when keys arrive already sorted: every node goes right and the tree becomes a linked list. Self-balancing trees prevent this.

| Compared with | Better at | Worse at |
| --- | --- | --- |
| sorted array | insert and delete | cache use, O(log n) guarantee |
| hash table | order, ranges, nearest key | plain lookup |

## Implementation

```python
"""Binary search tree with distinct keys."""


class SearchNode:
    """A key with links to smaller keys (left) and larger keys (right)."""

    def __init__(self, key):
        """Create a leaf."""
        self.key = key
        self.left = None
        self.right = None


def contains(root, key):
    """Return whether key is in the tree."""
    node = root
    while node is not None and node.key != key:
        node = node.left if key < node.key else node.right
    return node is not None


def insert(node, key):
    """Insert key (ignored if present) and return the root of this subtree."""
    if node is None:
        return SearchNode(key)
    if key < node.key:
        node.left = insert(node.left, key)
    elif key > node.key:
        node.right = insert(node.right, key)
    return node


def delete(node, key):
    """Delete key if present and return the root of this subtree."""
    if node is None:
        return None
    if key < node.key:
        node.left = delete(node.left, key)
    elif key > node.key:
        node.right = delete(node.right, key)
    elif node.left is None or node.right is None:
        return node.left or node.right
    else:
        node.key = smallest_key(node.right)
        node.right = delete(node.right, node.key)
    return node


def smallest_key(node):
    """Return the smallest key of a non-empty subtree."""
    while node.left is not None:
        node = node.left
    return node.key


def in_order(node):
    """Yield the keys in sorted order."""
    if node is not None:
        yield from in_order(node.left)
        yield node.key
        yield from in_order(node.right)


def is_search_tree(node, low=float("-inf"), high=float("inf")):
    """Return whether every key lies strictly between the limits set by its ancestors."""
    if node is None:
        return True
    if not low < node.key < high:
        return False
    return is_search_tree(node.left, low, node.key) and is_search_tree(node.right, node.key, high)


root = None
for key in [50, 30, 70, 20, 40, 60, 80]:
    root = insert(root, key)
assert contains(root, 60) and not contains(root, 65)
root = delete(root, 50)
assert root.key == 60
root = delete(root, 20)
assert list(in_order(root)) == [30, 40, 60, 70, 80]
assert is_search_tree(root)
root.left.right.key = 65  # larger than its parent 30, but in the left subtree of 60
assert not is_search_tree(root)
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>

typedef struct Node {
    int key;
    struct Node *left, *right;
} Node;

/* Returns the link that points to key's node, or the empty link where key belongs. */
Node **find_link(Node **link, int key) {
    while (*link != NULL && (*link)->key != key) link = key < (*link)->key ? &(*link)->left : &(*link)->right;
    return link;
}

/* Inserts key; returns false if it was present. Aborts when out of memory. */
bool insert(Node **root, int key) {
    Node **link = find_link(root, key);
    if (*link != NULL) return false;
    *link = calloc(1, sizeof **link);
    if (*link == NULL) abort();
    (*link)->key = key;
    return true;
}

/* Deletes key; returns whether it was present. */
bool delete_key(Node **root, int key) {
    Node **link = find_link(root, key), *found = *link;
    if (found == NULL) return false;
    if (found->left != NULL && found->right != NULL) {
        link = &found->right; /* go to the smallest key of the right subtree */
        while ((*link)->left != NULL) link = &(*link)->left;
        found->key = (*link)->key;
        found = *link;
    }
    *link = found->left != NULL ? found->left : found->right;
    free(found);
    return true;
}

/* Writes the keys in sorted order at out; returns the position after the last one. */
int *in_order(const Node *node, int *out) {
    if (node == NULL) return out;
    out = in_order(node->left, out);
    *out++ = node->key;
    return in_order(node->right, out);
}

int main(void) {
    int keys[] = {50, 30, 70, 20, 40, 60, 80}, sorted[7], expected[] = {30, 40, 60, 70, 80};
    Node *root = NULL;
    for (int index = 0; index < 7; index++) assert(insert(&root, keys[index]));
    assert(!insert(&root, 60) && *find_link(&root, 65) == NULL);
    assert(delete_key(&root, 50) && root->key == 60 && delete_key(&root, 20));
    assert(in_order(root, sorted) == sorted + 5);
    for (int index = 0; index < 5; index++) assert(sorted[index] == expected[index]);
    while (root != NULL) delete_key(&root, root->key);
    return 0;
}
```

### C++

```cpp
#include <cassert>
#include <memory>
#include <vector>

/// Ordered set of keys. In real code, use std::set, which stays balanced.
class SearchTree {
public:
    /// Inserts key; returns false if it was present.
    bool insert(int key) {
        Link& link = find(key);
        if (link) return false;
        link = std::make_unique<Node>(Node{key, nullptr, nullptr});
        return true;
    }

    bool contains(int key) { return find(key) != nullptr; }

    /// Deletes key; returns whether it was present.
    bool erase(int key) {
        Link* link = &find(key);
        if (!*link) return false;
        if ((*link)->left && (*link)->right) {
            Link* successor = &(*link)->right;
            while ((*successor)->left) successor = &(*successor)->left;
            (*link)->key = (*successor)->key;
            link = successor;
        }
        Link child = std::move((*link)->left ? (*link)->left : (*link)->right);
        *link = std::move(child);
        return true;
    }

    /// Returns all keys in sorted order.
    std::vector<int> keys() const {
        std::vector<int> result;
        collect(root_.get(), result);
        return result;
    }

private:
    struct Node;
    using Link = std::unique_ptr<Node>;
    struct Node {
        int key;
        Link left, right;
    };

    /// Returns the link to key's node, or the empty link where key belongs.
    Link& find(int key) {
        Link* link = &root_;
        while (*link && (*link)->key != key) link = key < (*link)->key ? &(*link)->left : &(*link)->right;
        return *link;
    }

    /// Appends the keys below node in sorted order.
    static void collect(const Node* node, std::vector<int>& result) {
        if (!node) return;
        collect(node->left.get(), result);
        result.push_back(node->key);
        collect(node->right.get(), result);
    }

    Link root_;
};

int main() {
    SearchTree tree;
    for (int key : {50, 30, 70, 20, 40, 60, 80}) assert(tree.insert(key));
    assert(!tree.insert(60) && tree.contains(60) && !tree.contains(65));
    assert(tree.erase(50) && tree.erase(20) && !tree.erase(20));
    assert((tree.keys() == std::vector{30, 40, 60, 70, 80}));
}
```

### C# (.NET)

```csharp
Node? root = null;
foreach (var key in new[] { 50, 30, 70, 20, 40, 60, 80 }) root = SearchTree.Insert(root, key);
Check(SearchTree.Contains(root, 60) && !SearchTree.Contains(root, 65));
root = SearchTree.Delete(SearchTree.Delete(root, 50), 20);
Check(root!.Key == 60);
Check(SearchTree.Keys(root).SequenceEqual([30, 40, 60, 70, 80]));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

class Node(int key)
{
    public int Key = key;
    public Node? Left, Right;
}

// Functions on a binary search tree. In real code, use SortedSet<T>, which stays balanced.
static class SearchTree
{
    // Returns whether key is in the tree.
    public static bool Contains(Node? node, int key)
    {
        while (node != null && node.Key != key) node = key < node.Key ? node.Left : node.Right;
        return node != null;
    }

    // Inserts key (ignored if present) and returns the root of this subtree.
    public static Node Insert(Node? node, int key)
    {
        if (node == null) return new Node(key);
        if (key < node.Key) node.Left = Insert(node.Left, key);
        else if (key > node.Key) node.Right = Insert(node.Right, key);
        return node;
    }

    // Deletes key if present and returns the root of this subtree.
    public static Node? Delete(Node? node, int key)
    {
        if (node == null) return null;
        if (key < node.Key) node.Left = Delete(node.Left, key);
        else if (key > node.Key) node.Right = Delete(node.Right, key);
        else if (node.Left == null || node.Right == null) return node.Left ?? node.Right;
        else
        {
            node.Key = Keys(node.Right).First(); // the inorder successor
            node.Right = Delete(node.Right, node.Key);
        }
        return node;
    }

    // Yields the keys in sorted order.
    public static IEnumerable<int> Keys(Node? node)
    {
        if (node == null) yield break;
        foreach (var key in Keys(node.Left)) yield return key;
        yield return node.Key;
        foreach (var key in Keys(node.Right)) yield return key;
    }
}
```

### Go

```go
package main

import "slices"

type node struct {
	key         int
	left, right *node
}

// find returns the link to key's node, or the empty link where key belongs.
func find(link **node, key int) **node {
	for *link != nil && (*link).key != key {
		if key < (*link).key {
			link = &(*link).left
		} else {
			link = &(*link).right
		}
	}
	return link
}

// insert adds key and reports false if it was present.
func insert(root **node, key int) bool {
	link := find(root, key)
	if *link != nil {
		return false
	}
	*link = &node{key: key}
	return true
}

// remove deletes key and reports whether it was present.
func remove(root **node, key int) bool {
	link := find(root, key)
	found := *link
	if found == nil {
		return false
	}
	if found.left != nil && found.right != nil {
		link = &found.right // go to the smallest key of the right subtree
		for (*link).left != nil {
			link = &(*link).left
		}
		found.key = (*link).key
	}
	if (*link).left != nil {
		*link = (*link).left
	} else {
		*link = (*link).right
	}
	return true
}

// keys returns the keys in sorted order.
func (n *node) keys() []int {
	if n == nil {
		return nil
	}
	return append(append(n.left.keys(), n.key), n.right.keys()...)
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	var root *node
	for _, key := range []int{50, 30, 70, 20, 40, 60, 80} {
		check(insert(&root, key))
	}
	check(!insert(&root, 60) && *find(&root, 65) == nil)
	check(remove(&root, 50) && root.key == 60)
	check(remove(&root, 20) && !remove(&root, 20))
	check(slices.Equal(root.keys(), []int{30, 40, 60, 70, 80}))
}
```

### Java

```java
import java.util.ArrayList;
import java.util.List;

/** Functions on a binary search tree. In real code, use TreeSet, which stays balanced. */
public class Main {
    static class Node {
        int key;
        Node left;
        Node right;

        Node(int key) {
            this.key = key;
        }
    }

    /** Returns whether key is in the tree. */
    static boolean contains(Node node, int key) {
        while (node != null && node.key != key) node = key < node.key ? node.left : node.right;
        return node != null;
    }

    /** Inserts key (ignored if present) and returns the root of this subtree. */
    static Node insert(Node node, int key) {
        if (node == null) return new Node(key);
        if (key < node.key) node.left = insert(node.left, key);
        else if (key > node.key) node.right = insert(node.right, key);
        return node;
    }

    /** Deletes key if present and returns the root of this subtree. */
    static Node delete(Node node, int key) {
        if (node == null) return null;
        if (key < node.key) {
            node.left = delete(node.left, key);
        } else if (key > node.key) {
            node.right = delete(node.right, key);
        } else if (node.left == null || node.right == null) {
            return node.left != null ? node.left : node.right;
        } else {
            Node successor = node.right;
            while (successor.left != null) successor = successor.left;
            node.key = successor.key;
            node.right = delete(node.right, successor.key);
        }
        return node;
    }

    /** Adds the keys in sorted order to out. */
    static void inorder(Node node, List<Integer> out) {
        if (node == null) return;
        inorder(node.left, out);
        out.add(node.key);
        inorder(node.right, out);
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Node root = null;
        for (int key : new int[] {50, 30, 70, 20, 40, 60, 80}) root = insert(root, key);
        check(contains(root, 60) && !contains(root, 65));
        root = delete(delete(root, 50), 20);
        check(root.key == 60);
        List<Integer> keys = new ArrayList<>();
        inorder(root, keys);
        check(keys.equals(List.of(30, 40, 60, 70, 80)));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns whether key is in the tree. */
function contains(node, key) {
  while (node && node.key !== key) node = key < node.key ? node.left : node.right;
  return node !== null;
}

/** Inserts key (ignored if present) and returns the root of this subtree. */
function insert(node, key) {
  if (!node) return { key, left: null, right: null };
  if (key < node.key) node.left = insert(node.left, key);
  else if (key > node.key) node.right = insert(node.right, key);
  return node;
}

/** Deletes key if present and returns the root of this subtree. */
function remove(node, key) {
  if (!node) return null;
  if (key < node.key) node.left = remove(node.left, key);
  else if (key > node.key) node.right = remove(node.right, key);
  else if (!node.left || !node.right) return node.left ?? node.right;
  else {
    let successor = node.right;
    while (successor.left) successor = successor.left;
    node.key = successor.key;
    node.right = remove(node.right, successor.key);
  }
  return node;
}

/** Yields the keys in sorted order. */
function* keys(node) {
  if (!node) return;
  yield* keys(node.left);
  yield node.key;
  yield* keys(node.right);
}

let root = null;
for (const key of [50, 30, 70, 20, 40, 60, 80]) root = insert(root, key);
assert.ok(contains(root, 60) && !contains(root, 65));
root = remove(remove(root, 50), 20);
assert.equal(root.key, 60);
assert.deepEqual([...keys(root)], [30, 40, 60, 70, 80]);
```

### Rust

```rust
type Link = Option<Box<Node>>;

struct Node {
    key: i32,
    left: Link,
    right: Link,
}

/// Returns whether key is in the tree.
fn contains(mut link: &Link, key: i32) -> bool {
    while let Some(node) = link {
        if key == node.key {
            return true;
        }
        link = if key < node.key { &node.left } else { &node.right };
    }
    false
}

/// Inserts key; returns false if it was present.
fn insert(link: &mut Link, key: i32) -> bool {
    match link {
        None => {
            *link = Some(Box::new(Node { key, left: None, right: None }));
            true
        }
        Some(node) if key < node.key => insert(&mut node.left, key),
        Some(node) if key > node.key => insert(&mut node.right, key),
        Some(_) => false,
    }
}

/// Removes and returns the smallest key of a subtree, or None when it is empty.
fn take_smallest(link: &mut Link) -> Option<i32> {
    if link.as_ref()?.left.is_some() {
        return take_smallest(&mut link.as_mut()?.left);
    }
    let node = link.take()?;
    *link = node.right;
    Some(node.key)
}

/// Deletes key if present and returns what is left of this subtree.
fn delete(link: Link, key: i32) -> Link {
    let mut node = link?;
    if key < node.key {
        node.left = delete(node.left.take(), key);
    } else if key > node.key {
        node.right = delete(node.right.take(), key);
    } else if node.left.is_none() {
        return node.right;
    } else {
        match take_smallest(&mut node.right) {
            Some(successor) => node.key = successor,
            None => return node.left,
        }
    }
    Some(node)
}

/// Appends the keys in sorted order.
fn in_order(link: &Link, out: &mut Vec<i32>) {
    if let Some(node) = link {
        in_order(&node.left, out);
        out.push(node.key);
        in_order(&node.right, out);
    }
}

fn main() {
    let mut root = None;
    for key in [50, 30, 70, 20, 40, 60, 80] {
        assert!(insert(&mut root, key));
    }
    assert!(!insert(&mut root, 60) && contains(&root, 60) && !contains(&root, 65));
    root = delete(delete(root, 50), 20);
    assert_eq!(root.as_ref().unwrap().key, 60);
    let mut keys = Vec::new();
    in_order(&root, &mut keys);
    assert_eq!(keys, [30, 40, 60, 70, 80]);
}
```

## Variants

- **AVL tree**: strictly balanced, so lookups are fast.
- **Red-black tree**: looser balance and fewer rotations. Usual base of `std::map` and Java's `TreeMap`.
- **Splay tree**: moves accessed keys to the root; amortized O(log n).
- **Treap**: random priorities keep it balanced with high probability.
- **B-tree**: many keys per node, for disks and databases.
- **Order-statistics tree**: stores subtree sizes, so the k-th smallest is O(h).

## When to use / signals in a problem

- You need sorted order and frequent changes at the same time.
- Queries such as "smallest key at least x", or all keys in a range.
- "Validate", "k-th smallest" or "lowest common ancestor" in a search tree.

## Pitfalls

- Checking only direct children when validating. The last assertion above shows a tree where that check passes but the tree is wrong.
- Assuming O(log n) on sorted input. It is O(n) without balancing.
- Not deciding what to do with duplicates: ignore them, count them, or always send them to one side.
- Forgetting to reattach the returned subtree: `insert(node.left, key)` alone loses the new node.

## Notes

- Preorder alone is enough to rebuild a search tree, because sorting it gives the inorder.
- The number of different search trees on n distinct keys is the Catalan number: 5 for n = 3, 14 for n = 4.
- To check whether a search sequence is possible, keep a low and high limit. Every key must lie within them, and each step narrows one limit.
