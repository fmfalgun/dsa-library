---
slug: red-black-tree
kind: concept
title: Red-black tree
summary: A binary search tree that colours nodes red or black and follows simple colour rules to keep its height O(log n).
type: data-structure
aliases: [symmetric binary b-tree]
complexity:
  search: {time: "O(log n)", space: "O(1)"}
  insert: {time: "O(log n)", space: "O(1)"}
  delete: {time: "O(log n)", space: "O(1)"}
prerequisites: [binary-search-tree]
related: [avl-tree]
variant_of: binary-search-tree
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

An AVL tree is strict about balance, so it rotates often. A red-black tree accepts being a bit uneven: the longest path may be up to twice the shortest. In return, changes need very few rotations.

## How it works

**The rules**

1. Every node is red or black.
2. The root is black.
3. Empty links count as black leaves.
4. A red node has only black children.
5. From any node, every path down to an empty link passes the same number of black nodes. This number is the **black height**.

**Why the height is O(log n).** By rule 5, all paths have the same number of black nodes. By rule 4, red nodes can at most alternate with black ones. So the longest path is at most twice the shortest. With black height b the tree has at least 2^b - 1 nodes, which gives height <= 2 log2(n + 1).

**Insert.** Add the key as in a plain search tree and colour it red. Red never breaks rule 5. It can only break rule 4, when the parent is red too. Then the grandparent is black, and the uncle decides:

| Case | Situation | Fix |
| --- | --- | --- |
| 1 | uncle is red | colour parent and uncle black and the grandparent red, then continue from the grandparent |
| 2 | uncle is black, node is an inner grandchild | rotate at the parent, which turns it into case 3 |
| 3 | uncle is black, node is an outer grandchild | colour the parent black and the grandparent red, then rotate at the grandparent; done |

At the end, colour the root black.

Inserting 10, 20, 30: 30 is red under red 20, and the uncle (empty) is black. Case 3 makes 20 a black root with red children 10 and 30. Inserting 40 then meets a red uncle, so case 1 recolours 10 and 30 to black.

**Delete.** Remove the node as in a plain search tree. Removing a red node breaks nothing. Removing a black one leaves a path that is one black short. This is repaired by recolouring and at most three rotations, depending on the colour of the sibling and its children.

**Connection to 2-3-4 trees.** Merge every red node into its black parent. The result is a B-tree with 1 to 3 keys per node and all leaves on one level. Case 1 is splitting a full node.

## Operations and complexity

| Operation | Time | Rotations |
| --- | --- | --- |
| search | O(log n) | 0 |
| insert | O(log n) | at most 2 |
| delete | O(log n) | at most 3 |

Colour changes may travel up to the root, but they take amortized O(1) per operation. Each node needs one extra bit.

## Implementation

Insertion, with a function that checks all rules:

```python
"""Red-black tree insertion with parent links."""

RED, BLACK = "red", "black"


class ColourNode:
    """A key with a colour, a parent, and children indexed by side: 0 left, 1 right."""

    def __init__(self, key, parent=None):
        """Create a red leaf."""
        self.key = key
        self.colour = RED
        self.parent = parent
        self.children = [None, None]

    def side(self):
        """Return 0 if this node is a left child and 1 if it is a right child."""
        return int(self.parent.children[1] is self)


class RedBlackTree:
    """Ordered set of keys."""

    def __init__(self):
        """Start empty."""
        self.root = None

    def insert(self, key):
        """Add key; return False if it was already present."""
        parent, node = None, self.root
        while node is not None:
            if key == node.key:
                return False
            parent, node = node, node.children[int(key > node.key)]
        added = ColourNode(key, parent)
        if parent is None:
            self.root = added
        else:
            parent.children[int(key > parent.key)] = added
        self._repair(added)
        return True

    def _repair(self, node):
        """Fix a red node under a red parent, moving upwards when needed."""
        while node.parent is not None and node.parent.colour == RED:
            parent, grandparent = node.parent, node.parent.parent
            side = parent.side()
            uncle = grandparent.children[1 - side]
            if uncle is not None and uncle.colour == RED:  # case 1
                parent.colour = uncle.colour = BLACK
                grandparent.colour = RED
                node = grandparent
                continue
            if node.side() != side:  # case 2
                self._rotate(parent, side)
                parent = node
            parent.colour, grandparent.colour = BLACK, RED  # case 3
            self._rotate(grandparent, 1 - side)
            break
        self.root.colour = BLACK

    def _rotate(self, node, side):
        """Move node down to the given side and lift its child from the other side."""
        lifted = node.children[1 - side]
        inner = lifted.children[side]
        node.children[1 - side] = inner
        if inner is not None:
            inner.parent = node
        lifted.parent = node.parent
        if node.parent is None:
            self.root = lifted
        else:
            node.parent.children[node.side()] = lifted
        lifted.children[side] = node
        node.parent = lifted


def black_height(node):
    """Assert the colour rules below node and return its black height."""
    if node is None:
        return 1
    left, right = (black_height(child) for child in node.children)
    assert left == right
    if node.colour == RED:
        assert all(child is None or child.colour == BLACK for child in node.children)
    return left + int(node.colour == BLACK)


def in_order(node):
    """Yield the keys in sorted order."""
    if node is not None:
        yield from in_order(node.children[0])
        yield node.key
        yield from in_order(node.children[1])


tree = RedBlackTree()
for key in (10, 20, 30, 40):
    tree.insert(key)
assert tree.root.key == 20 and [child.colour for child in tree.root.children] == [BLACK, BLACK]

mixed = RedBlackTree()
for index in range(1000):
    assert mixed.insert(index * 37 % 1000)  # visits 0 .. 999 in a scattered order
assert not mixed.insert(5)
assert mixed.root.colour == BLACK and black_height(mixed.root) > 0
assert list(in_order(mixed.root)) == list(range(1000))
```

Deletion is much longer. For real use, take a tested library: Python has no built-in sorted map, but the `sortedcontainers` package provides one.

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>

/* The left-leaning variant: red links only go left, which removes most cases. */
typedef struct Node {
    struct Node *left, *right;
    int key;
    bool red;
} Node;

static bool is_red(const Node *node) { return node != NULL && node->red; }

/* Turns a red right link into a red left link; returns the new top. */
static Node *rotate_left(Node *node) {
    Node *top = node->right;
    node->right = top->left;
    top->left = node;
    top->red = node->red;
    node->red = true;
    return top;
}

/* Turns a red left link into a red right link; returns the new top. */
static Node *rotate_right(Node *node) {
    Node *top = node->left;
    node->left = top->right;
    top->right = node;
    top->red = node->red;
    node->red = true;
    return top;
}

/* Inserts key (once) below node; returns the new top. Aborts when out of memory. */
static Node *insert_below(Node *node, int key) {
    if (node == NULL) {
        Node *leaf = calloc(1, sizeof *leaf);
        if (leaf == NULL) abort();
        leaf->key = key;
        leaf->red = true; /* a red leaf keeps all black heights */
        return leaf;
    }
    if (key < node->key) node->left = insert_below(node->left, key);
    else if (key > node->key) node->right = insert_below(node->right, key);
    if (is_red(node->right) && !is_red(node->left)) node = rotate_left(node);
    if (is_red(node->left) && is_red(node->left->left)) node = rotate_right(node);
    if (is_red(node->left) && is_red(node->right)) { /* split: pass the red upwards */
        node->left->red = node->right->red = false;
        node->red = true;
    }
    return node;
}

/* Inserts key and returns the new, black root. */
Node *insert(Node *root, int key) {
    root = insert_below(root, key);
    root->red = false;
    return root;
}

/* Returns the number of black nodes on every path down; asserts the colour rules. */
int black_height(const Node *node) {
    if (node == NULL) return 0;
    assert(!is_red(node->right) && !(node->red && is_red(node->left)));
    int height = black_height(node->left);
    assert(height == black_height(node->right));
    return height + !node->red;
}

/* Frees a whole tree. */
void free_tree(Node *node) {
    if (node == NULL) return;
    free_tree(node->left);
    free_tree(node->right);
    free(node);
}

int main(void) {
    Node *root = NULL;
    for (int step = 0; step < 1000; step++) root = insert(root, step * 37 % 1000);
    int height = black_height(root); /* the longest path has at most twice as many nodes */
    assert(height >= 5 && height <= 10);
    free_tree(root);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <map>
#include <memory>
#include <set>
#include <utility>
#include <vector>

/// The left-leaning variant: red links only go left, which removes most cases.
class RedBlackTree {
public:
    /// Inserts key once.
    void insert(int key) {
        insert(root_, key);
        root_->red = false;
    }

    /// Returns the keys in order.
    std::vector<int> keys() const {
        std::vector<int> found;
        collect(root_, found);
        return found;
    }

    /// Returns the common number of black nodes per path, or -1 if a rule is broken.
    int black_height() const { return black_height(root_); }

private:
    struct Node {
        int key;
        bool red = true;  // a red leaf keeps all black heights
        std::unique_ptr<Node> left = nullptr, right = nullptr;
    };
    using Link = std::unique_ptr<Node>;

    static bool is_red(const Link& node) { return node && node->red; }

    /// Lifts the child at lifted above node and keeps the colour of the top.
    static void rotate(Link& node, Link Node::*lifted, Link Node::*other) {
        Link top = std::move((*node).*lifted);
        (*node).*lifted = std::move((*top).*other);
        top->red = std::exchange(node->red, true);
        (*top).*other = std::move(node);
        node = std::move(top);
    }

    /// Inserts key below node and repairs the colours on the way up.
    static void insert(Link& node, int key) {
        if (!node) {
            node = std::make_unique<Node>(Node{key});
            return;
        }
        if (key != node->key) insert(key < node->key ? node->left : node->right, key);
        if (is_red(node->right) && !is_red(node->left)) rotate(node, &Node::right, &Node::left);
        if (is_red(node->left) && is_red(node->left->left)) rotate(node, &Node::left, &Node::right);
        if (is_red(node->left) && is_red(node->right)) {  // split: pass the red upwards
            node->left->red = node->right->red = false;
            node->red = true;
        }
    }

    static void collect(const Link& node, std::vector<int>& found) {
        if (!node) return;
        collect(node->left, found);
        found.push_back(node->key);
        collect(node->right, found);
    }

    static int black_height(const Link& node) {
        if (!node) return 0;
        const int left = black_height(node->left), right = black_height(node->right);
        const bool broken = is_red(node->right) || (node->red && is_red(node->left));
        return broken || left < 0 || left != right ? -1 : left + !node->red;
    }

    Link root_;
};

int main() {
    RedBlackTree tree;
    for (int step = 0; step < 1000; ++step) tree.insert(step * 37 % 1000);
    const auto keys = tree.keys();
    assert(keys.size() == 1000 && std::is_sorted(keys.begin(), keys.end()));
    assert(tree.black_height() >= 5);
    // In real code, use std::set or std::map, which are usually red-black trees.
}
```

### C# (.NET)

```csharp
using static Algorithms;

Node? root = null;
for (var step = 0; step < 1000; step++) root = Insert(root, step * 37 % 1000);
Check(BlackHeight(root) >= 5);
Check(new SortedSet<int> { 3, 1, 2 }.SequenceEqual([1, 2, 3])); // the library's red-black tree

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Inserts key once and returns the new, black root.
    public static Node Insert(Node? root, int key) => InsertBelow(root, key) with { Red = false };

    // Returns the common number of black nodes per path; throws if a rule is broken.
    public static int BlackHeight(Node? node)
    {
        if (node == null) return 0;
        var height = BlackHeight(node.Left);
        if (height != BlackHeight(node.Right) || IsRed(node.Right) || (node.Red && IsRed(node.Left)))
            throw new InvalidOperationException("a rule is broken");
        return node.Red ? height : height + 1;
    }

    // Returns whether node exists and is red.
    private static bool IsRed(Node? node) => node is { Red: true };

    // Inserts key below node, repairing colours on the way up. Left-leaning: red links only go left.
    private static Node InsertBelow(Node? node, int key)
    {
        if (node == null) return new Node(null, key, null, Red: true); // red keeps all black heights
        if (key < node.Key) node = node with { Left = InsertBelow(node.Left, key) };
        else if (key > node.Key) node = node with { Right = InsertBelow(node.Right, key) };
        if (node.Right is { Red: true } right && !IsRed(node.Left)) // rotate left
            node = right with { Left = node with { Right = right.Left, Red = true }, Red = node.Red };
        if (node.Left is { Red: true } left && IsRed(left.Left)) // rotate right
            node = left with { Right = node with { Left = left.Right, Red = true }, Red = node.Red };
        if (node.Left is { Red: true } first && node.Right is { Red: true } second) // split: pass the red upwards
            node = new Node(first with { Red = false }, node.Key, second with { Red = false }, Red: true);
        return node;
    }
}

record Node(Node? Left, int Key, Node? Right, bool Red);
```

### Go

```go
package main

// node belongs to a left-leaning red-black tree: red links only go left.
type node struct {
	left, right *node
	key         int
	red         bool
}

// isRed reports whether n exists and is red.
func isRed(n *node) bool { return n != nil && n.red }

// rotateLeft turns a red right link into a red left link and returns the new top.
func rotateLeft(n *node) *node {
	top := n.right
	n.right, top.left = top.left, n
	top.red, n.red = n.red, true
	return top
}

// rotateRight turns a red left link into a red right link and returns the new top.
func rotateRight(n *node) *node {
	top := n.left
	n.left, top.right = top.right, n
	top.red, n.red = n.red, true
	return top
}

// insertBelow adds key once and repairs the colours on the way up.
func insertBelow(n *node, key int) *node {
	if n == nil {
		return &node{key: key, red: true} // a red leaf keeps all black heights
	}
	if key < n.key {
		n.left = insertBelow(n.left, key)
	} else if key > n.key {
		n.right = insertBelow(n.right, key)
	}
	if isRed(n.right) && !isRed(n.left) {
		n = rotateLeft(n)
	}
	if isRed(n.left) && isRed(n.left.left) {
		n = rotateRight(n)
	}
	if isRed(n.left) && isRed(n.right) { // split: pass the red upwards
		n.left.red, n.right.red, n.red = false, false, true
	}
	return n
}

// insert returns the new, black root.
func insert(root *node, key int) *node {
	root = insertBelow(root, key)
	root.red = false
	return root
}

// blackHeight returns the common number of black nodes per path and panics if a rule is broken.
func blackHeight(n *node) int {
	if n == nil {
		return 0
	}
	height := blackHeight(n.left)
	check(height == blackHeight(n.right) && !isRed(n.right) && !(n.red && isRed(n.left)))
	if n.red {
		return height
	}
	return height + 1
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	var root *node
	for step := range 1000 {
		root = insert(root, step*37%1000)
	}
	check(blackHeight(root) >= 5)
}
```

### Java

```java
import java.util.*;

public class Main {
    /** A node of the left-leaning variant: red links only go left. */
    private static final class Node {
        final int key;
        Node left;
        Node right;
        boolean red = true; // a red leaf keeps all black heights

        Node(int key) {
            this.key = key;
        }
    }

    private static boolean isRed(Node node) {
        return node != null && node.red;
    }

    /** Turns a red right link into a red left link; returns the new top. */
    private static Node rotateLeft(Node node) {
        Node top = node.right;
        node.right = top.left;
        top.left = node;
        top.red = node.red;
        node.red = true;
        return top;
    }

    /** Turns a red left link into a red right link; returns the new top. */
    private static Node rotateRight(Node node) {
        Node top = node.left;
        node.left = top.right;
        top.right = node;
        top.red = node.red;
        node.red = true;
        return top;
    }

    /** Inserts key once below node and repairs the colours on the way up. */
    private static Node insertBelow(Node node, int key) {
        if (node == null) return new Node(key);
        if (key < node.key) node.left = insertBelow(node.left, key);
        else if (key > node.key) node.right = insertBelow(node.right, key);
        if (isRed(node.right) && !isRed(node.left)) node = rotateLeft(node);
        if (isRed(node.left) && isRed(node.left.left)) node = rotateRight(node);
        if (isRed(node.left) && isRed(node.right)) { // split: pass the red upwards
            node.left.red = false;
            node.right.red = false;
            node.red = true;
        }
        return node;
    }

    /** Inserts key and returns the new, black root. */
    static Node insert(Node root, int key) {
        Node top = insertBelow(root, key);
        top.red = false;
        return top;
    }

    /** Returns the common number of black nodes per path; throws if a rule is broken. */
    static int blackHeight(Node node) {
        if (node == null) return 0;
        int height = blackHeight(node.left);
        check(height == blackHeight(node.right) && !isRed(node.right) && !(node.red && isRed(node.left)));
        return node.red ? height : height + 1;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Node root = null;
        for (int step = 0; step < 1000; step++) root = insert(root, step * 37 % 1000);
        check(blackHeight(root) >= 5); // in real code, use TreeMap or TreeSet
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns whether node exists and is red. */
const isRed = (node) => node?.red ?? false;

/** Lifts the child at side lifted ('left' or 'right') above node; returns the new top. */
function rotate(node, lifted, other) {
  const top = node[lifted];
  node[lifted] = top[other];
  top[other] = node;
  top.red = node.red;
  node.red = true;
  return top;
}

/** Inserts key once, repairing colours on the way up. Left-leaning: red links only go left. */
function insertBelow(node, key) {
  if (!node) return { key, red: true, left: null, right: null }; // red keeps all black heights
  if (key < node.key) node.left = insertBelow(node.left, key);
  else if (key > node.key) node.right = insertBelow(node.right, key);
  let top = node;
  if (isRed(top.right) && !isRed(top.left)) top = rotate(top, 'right', 'left');
  if (isRed(top.left) && isRed(top.left.left)) top = rotate(top, 'left', 'right');
  if (isRed(top.left) && isRed(top.right)) { // split: pass the red upwards
    top.left.red = false;
    top.right.red = false;
    top.red = true;
  }
  return top;
}

/** Inserts key and returns the new, black root. */
function insert(root, key) {
  const top = insertBelow(root, key);
  top.red = false;
  return top;
}

/** Returns the common number of black nodes per path; throws if a rule is broken. */
function blackHeight(node) {
  if (!node) return 0;
  const height = blackHeight(node.left);
  assert.equal(height, blackHeight(node.right));
  assert.ok(!isRed(node.right) && !(node.red && isRed(node.left)));
  return height + (node.red ? 0 : 1);
}

let root = null;
for (let step = 0; step < 1000; step += 1) root = insert(root, (step * 37) % 1000);
assert.ok(blackHeight(root) >= 5);
```

### Rust

```rust
type Link = Option<Box<Node>>;

/// A node of the left-leaning variant: red links only go left.
struct Node {
    left: Link,
    right: Link,
    key: i32,
    red: bool,
}

/// Returns whether the link leads to a red node.
fn is_red(link: &Link) -> bool {
    link.as_ref().is_some_and(|node| node.red)
}

/// Turns a red right link into a red left link; returns the new top.
fn rotate_left(mut node: Box<Node>) -> Box<Node> {
    let Some(mut top) = node.right.take() else { return node };
    node.right = top.left.take();
    top.red = std::mem::replace(&mut node.red, true);
    top.left = Some(node);
    top
}

/// Turns a red left link into a red right link; returns the new top.
fn rotate_right(mut node: Box<Node>) -> Box<Node> {
    let Some(mut top) = node.left.take() else { return node };
    node.left = top.right.take();
    top.red = std::mem::replace(&mut node.red, true);
    top.right = Some(node);
    top
}

/// Inserts key once and repairs the colours on the way up.
fn insert_below(link: Link, key: i32) -> Box<Node> {
    let Some(mut node) = link else {
        return Box::new(Node { left: None, right: None, key, red: true }); // red keeps black heights
    };
    if key < node.key {
        node.left = Some(insert_below(node.left.take(), key));
    } else if key > node.key {
        node.right = Some(insert_below(node.right.take(), key));
    }
    if is_red(&node.right) && !is_red(&node.left) {
        node = rotate_left(node);
    }
    if node.left.as_ref().is_some_and(|left| left.red && is_red(&left.left)) {
        node = rotate_right(node);
    }
    if is_red(&node.left) && is_red(&node.right) {
        for child in [&mut node.left, &mut node.right].into_iter().flatten() {
            child.red = false; // split: pass the red upwards
        }
        node.red = true;
    }
    node
}

/// Inserts key and returns the new, black root.
fn insert(root: Link, key: i32) -> Link {
    let mut top = insert_below(root, key);
    top.red = false;
    Some(top)
}

/// Returns the common number of black nodes per path; panics if a rule is broken.
fn black_height(link: &Link) -> usize {
    let Some(node) = link else { return 0 };
    let height = black_height(&node.left);
    assert_eq!(height, black_height(&node.right));
    assert!(!is_red(&node.right) && !(node.red && is_red(&node.left)));
    height + usize::from(!node.red)
}

fn main() {
    let mut root = None;
    for step in 0..1000 {
        root = insert(root, step * 37 % 1000);
    }
    assert!(black_height(&root) >= 5);
}
```

## Variants

- **Left-leaning red-black tree**: red links only to the left, which makes the code shorter.
- **AA tree**: red nodes only on the right side.
- **2-3-4 tree and B-tree**: the same idea with several keys per node.

| Where | Use |
| --- | --- |
| C++ | common implementations of `std::map` and `std::set` |
| Java | `TreeMap`, `TreeSet`, and long chains in `HashMap` |
| Linux kernel | `rbtree`, used among others by schedulers and memory management |

## When to use / signals in a problem

- An ordered map or set with frequent inserts and deletes.
- Range queries, or the nearest smaller or larger key.
- With far more reads than writes, an AVL tree is slightly better. On disk, use a B-tree.

## Pitfalls

- Colouring the new node black, which breaks rule 5 everywhere above it.
- Forgetting that an empty uncle counts as black.
- Not fixing the parent links during rotation.
- Forgetting to colour the root black at the end.
- Counting black height differently: some books leave out the node itself or the empty leaves.

## Notes

For exams: every AVL tree can be coloured to be a valid red-black tree, but not every red-black tree is an AVL tree. In a tree with black height b (not counting the empty leaves), there are between 2^b - 1 and 2^(2b) - 1 nodes.
