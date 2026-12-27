---
slug: avl-tree
kind: concept
title: AVL tree
summary: A binary search tree that keeps the heights of both sides within one of each other, guaranteeing O(log n) operations.
type: data-structure
aliases: [height-balanced tree]
complexity:
  search: {time: "O(log n)", space: "O(1)"}
  insert: {time: "O(log n)", space: "O(log n)"}
  delete: {time: "O(log n)", space: "O(log n)"}
prerequisites: [binary-search-tree]
variant_of: binary-search-tree
tags: [trees, searching]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A plain search tree can lean to one side until it is a linked list. An AVL tree checks its balance after every change. If one side becomes two levels deeper than the other, it rotates a few nodes to straighten up.

## How it works

**Balance factor** = height of left subtree minus height of right subtree. In an AVL tree it is always -1, 0 or 1. After an insert or delete, walk back up, update heights, and rotate where it becomes 2 or -2.

**Right rotation** lifts the left child. It keeps the sorted order, because B stays between x and y:

```text
      y                x
     / \              / \
    x   C    ->      A   y
   / \                  / \
  A   B                B   C
```

Left rotation is the mirror image.

**The four cases** at the lowest unbalanced node:

| Case | Shape | Fix |
| --- | --- | --- |
| LL | left side too deep, through its left child | rotate right |
| RR | right side too deep, through its right child | rotate left |
| LR | left side too deep, through its right child | rotate the left child left, then rotate right |
| RL | right side too deep, through its left child | rotate the right child right, then rotate left |

Inserting 10, 20, 30: at 10 the balance is -2 (RR), and a left rotation makes 20 the root with children 10 and 30. Inserting 30, 10, 20 is the LR case and ends with the same tree.

**Why the height is O(log n).** Let N(h) be the fewest nodes in an AVL tree of height h. It needs a root, one side of height h - 1 and another of at least h - 2:

```text
N(0) = 1,  N(1) = 2,  N(h) = 1 + N(h-1) + N(h-2)
```

This gives 1, 2, 4, 7, 12, 20, 33. It grows like the Fibonacci numbers, so the height is at most about 1.44 log2(n).

## Operations and complexity

| Operation | Time | Rotations |
| --- | --- | --- |
| search | O(log n) | none |
| insert | O(log n) | at most one single or double rotation |
| delete | O(log n) | up to O(log n), one per level |

Each node stores its height or balance factor.

| | AVL | Red-black |
| --- | --- | --- |
| maximum height | about 1.44 log2 n | about 2 log2 n |
| search | slightly faster | slightly slower |
| insert and delete | more balancing work | less balancing work |

## Implementation

```python
"""AVL tree insertion and deletion."""


class AvlNode:
    """A key, two children, and the height of this subtree in edges."""

    def __init__(self, key):
        """Create a leaf."""
        self.key = key
        self.left = None
        self.right = None
        self.height = 0


def height(node):
    """Return the height of a subtree; -1 when empty."""
    return -1 if node is None else node.height


def balance(node):
    """Return left height minus right height."""
    return height(node.left) - height(node.right)


def update_height(node):
    """Recompute the height from the children."""
    node.height = 1 + max(height(node.left), height(node.right))


def rotate_right(node):
    """Lift the left child over node and return it."""
    lifted = node.left
    node.left, lifted.right = lifted.right, node
    update_height(node)
    update_height(lifted)
    return lifted


def rotate_left(node):
    """Lift the right child over node and return it."""
    lifted = node.right
    node.right, lifted.left = lifted.left, node
    update_height(node)
    update_height(lifted)
    return lifted


def rebalance(node):
    """Restore the AVL rule at node and return the new root of its subtree."""
    update_height(node)
    if balance(node) > 1:
        if balance(node.left) < 0:
            node.left = rotate_left(node.left)
        return rotate_right(node)
    if balance(node) < -1:
        if balance(node.right) > 0:
            node.right = rotate_right(node.right)
        return rotate_left(node)
    return node


def insert(node, key):
    """Insert key (ignored if present) and return the root of this subtree."""
    if node is None:
        return AvlNode(key)
    if key < node.key:
        node.left = insert(node.left, key)
    elif key > node.key:
        node.right = insert(node.right, key)
    return rebalance(node)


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
        successor = node.right
        while successor.left is not None:
            successor = successor.left
        node.key = successor.key
        node.right = delete(node.right, successor.key)
    return rebalance(node)


def check(node, low=float("-inf"), high=float("inf")):
    """Assert order and balance everywhere; return the number of nodes."""
    if node is None:
        return 0
    assert low < node.key < high and abs(balance(node)) <= 1
    return 1 + check(node.left, low, node.key) + check(node.right, node.key, high)


for keys in ([10, 20, 30], [30, 20, 10], [30, 10, 20], [10, 30, 20]):  # RR, LL, LR, RL
    small = None
    for key in keys:
        small = insert(small, key)
    assert (small.key, small.left.key, small.right.key) == (20, 10, 30)

root = None
for key in range(1000):  # sorted input, the worst case for a plain search tree
    root = insert(root, key)
assert check(root) == 1000 and root.height <= 13
for key in range(0, 1000, 2):
    root = delete(root, key)
assert check(root) == 500
```

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>

typedef struct Node {
    struct Node *left, *right;
    int key, height;
} Node;

static int height(const Node *node) { return node == NULL ? 0 : node->height; }

/* Recomputes the height from the children. */
static void update_height(Node *node) {
    int left = height(node->left), right = height(node->right);
    node->height = 1 + (left > right ? left : right);
}

/* Lifts the left child above node and returns it. */
static Node *rotate_right(Node *node) {
    Node *pivot = node->left;
    node->left = pivot->right;
    pivot->right = node;
    update_height(node);
    update_height(pivot);
    return pivot;
}

/* Lifts the right child above node and returns it. */
static Node *rotate_left(Node *node) {
    Node *pivot = node->right;
    node->right = pivot->left;
    pivot->left = node;
    update_height(node);
    update_height(pivot);
    return pivot;
}

/* Restores the balance of node, whose subtrees are balanced; returns the new root. */
static Node *rebalance(Node *node) {
    update_height(node);
    int balance = height(node->left) - height(node->right);
    if (balance > 1) {
        if (height(node->left->left) < height(node->left->right)) node->left = rotate_left(node->left);
        return rotate_right(node);
    }
    if (balance < -1) {
        if (height(node->right->right) < height(node->right->left)) node->right = rotate_right(node->right);
        return rotate_left(node);
    }
    return node;
}

/* Inserts key (once) and returns the new root. Aborts when out of memory. */
Node *insert(Node *node, int key) {
    if (node == NULL) {
        node = calloc(1, sizeof *node);
        if (node == NULL) abort();
        node->key = key;
    } else if (key < node->key) node->left = insert(node->left, key);
    else if (key > node->key) node->right = insert(node->right, key);
    return rebalance(node);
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
    for (int key = 1; key <= 1000; key++) root = insert(root, key); /* a plain BST would have height 1000 */
    assert(height(root) == 10);
    free_tree(root);
    root = insert(insert(insert(NULL, 3), 1), 2); /* the left-right case */
    assert(root->key == 2 && root->left->key == 1 && root->right->key == 3);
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

struct Node;
using Link = std::unique_ptr<Node>;

struct Node {
    int key, height = 1;
    Link left = nullptr, right = nullptr;
};

int height(const Link& node) { return node ? node->height : 0; }

/// Lifts one child above node: rotate(node, &Node::left, &Node::right) is a right rotation.
void rotate(Link& node, Link Node::*lifted, Link Node::*other) {
    Link pivot = std::move((*node).*lifted);
    (*node).*lifted = std::move((*pivot).*other);
    node->height = 1 + std::max(height(node->left), height(node->right));
    (*pivot).*other = std::move(node);
    node = std::move(pivot);
    node->height = 1 + std::max(height(node->left), height(node->right));
}

/// Restores the balance of node, whose subtrees are balanced.
void rebalance(Link& node) {
    node->height = 1 + std::max(height(node->left), height(node->right));
    const int balance = height(node->left) - height(node->right);
    if (balance > 1) {
        if (height(node->left->left) < height(node->left->right)) rotate(node->left, &Node::right, &Node::left);
        rotate(node, &Node::left, &Node::right);
    } else if (balance < -1) {
        if (height(node->right->right) < height(node->right->left)) rotate(node->right, &Node::left, &Node::right);
        rotate(node, &Node::right, &Node::left);
    }
}

/// Inserts key once.
void insert(Link& node, int key) {
    if (!node) {
        node = std::make_unique<Node>(Node{key});
        return;
    }
    if (key == node->key) return;
    insert(key < node->key ? node->left : node->right, key);
    rebalance(node);
}

int main() {
    Link root;
    for (int key = 1; key <= 1000; ++key) insert(root, key);  // a plain BST would have height 1000
    assert(height(root) == 10);
    Link small;
    for (int key : {3, 1, 2}) insert(small, key);  // the left-right case
    assert(small->key == 2 && small->left->key == 1 && small->right->key == 3);
}
```

### C# (.NET)

```csharp
using static Algorithms;

Node? root = null;
for (var key = 1; key <= 1000; key++) root = Insert(root, key); // a plain BST would have height 1000
Check(Height(root) == 10);
var small = Insert(Insert(Insert(null, 3), 1), 2); // the left-right case
Check(small.Key == 2 && small.Left!.Key == 1 && small.Right!.Key == 3);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns the height of a tree; an empty one has height 0.
    public static int Height(Node? node) => node?.Height ?? 0;

    // Inserts key once and returns the new root; the old tree stays valid, because nodes never change.
    public static Node Insert(Node? node, int key)
    {
        if (node == null) return new Node(null, key, null);
        if (key == node.Key) return node;
        return key < node.Key
            ? Balanced(Insert(node.Left, key), node.Key, node.Right)
            : Balanced(node.Left, node.Key, Insert(node.Right, key));
    }

    // Builds a node from balanced parts whose heights differ by at most 2, rotating if needed.
    private static Node Balanced(Node? left, int key, Node? right)
    {
        if (Height(left) > Height(right) + 1)
        {
            var (outer, leftKey, inner) = left!;
            if (Height(outer) >= Height(inner)) return new(outer, leftKey, new(inner, key, right));
            return new(new(outer, leftKey, inner!.Left), inner.Key, new(inner.Right, key, right));
        }
        if (Height(right) > Height(left) + 1)
        {
            var (inner, rightKey, outer) = right!;
            if (Height(outer) >= Height(inner)) return new(new(left, key, inner), rightKey, outer);
            return new(new(left, key, inner!.Left), inner.Key, new(inner.Right, rightKey, outer));
        }
        return new(left, key, right);
    }
}

record Node(Node? Left, int Key, Node? Right)
{
    public int Height { get; } = 1 + Math.Max(Algorithms.Height(Left), Algorithms.Height(Right));
}
```

### Go

```go
package main

type node struct {
	left, right *node
	key, height int
}

// heightOf returns the height of a tree; an empty one has height 0.
func heightOf(n *node) int {
	if n == nil {
		return 0
	}
	return n.height
}

// update recomputes the height from the children.
func (n *node) update() { n.height = 1 + max(heightOf(n.left), heightOf(n.right)) }

// rotateRight lifts the left child above n and returns it.
func (n *node) rotateRight() *node {
	pivot := n.left
	n.left, pivot.right = pivot.right, n
	n.update()
	pivot.update()
	return pivot
}

// rotateLeft lifts the right child above n and returns it.
func (n *node) rotateLeft() *node {
	pivot := n.right
	n.right, pivot.left = pivot.left, n
	n.update()
	pivot.update()
	return pivot
}

// rebalance restores the balance of n, whose subtrees are balanced, and returns the new root.
func (n *node) rebalance() *node {
	n.update()
	switch balance := heightOf(n.left) - heightOf(n.right); {
	case balance > 1:
		if heightOf(n.left.left) < heightOf(n.left.right) {
			n.left = n.left.rotateLeft()
		}
		return n.rotateRight()
	case balance < -1:
		if heightOf(n.right.right) < heightOf(n.right.left) {
			n.right = n.right.rotateRight()
		}
		return n.rotateLeft()
	}
	return n
}

// insert adds key once and returns the new root.
func insert(n *node, key int) *node {
	switch {
	case n == nil:
		return &node{key: key, height: 1}
	case key < n.key:
		n.left = insert(n.left, key)
	case key > n.key:
		n.right = insert(n.right, key)
	}
	return n.rebalance()
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	var root *node
	for key := range 1000 { // a plain BST would have height 1000
		root = insert(root, key)
	}
	check(heightOf(root) == 10)
	small := insert(insert(insert(nil, 3), 1), 2) // the left-right case
	check(small.key == 2 && small.left.key == 1 && small.right.key == 3)
}
```

### Java

```java
public class Main {
    /** An immutable node; the height is computed once. */
    record Node(Node left, int key, Node right, int height) {
        Node(Node left, int key, Node right) {
            this(left, key, right, 1 + Math.max(heightOf(left), heightOf(right)));
        }
    }

    /** Returns the height of a tree; an empty one has height 0. */
    static int heightOf(Node node) {
        return node == null ? 0 : node.height();
    }

    /** Inserts key once and returns the new root. */
    static Node insert(Node node, int key) {
        if (node == null) return new Node(null, key, null);
        if (key == node.key()) return node;
        return key < node.key()
                ? balanced(insert(node.left(), key), node.key(), node.right())
                : balanced(node.left(), node.key(), insert(node.right(), key));
    }

    /** Builds a node from balanced parts whose heights differ by at most 2, rotating if needed. */
    private static Node balanced(Node left, int key, Node right) {
        if (heightOf(left) > heightOf(right) + 1) {
            Node inner = left.right();
            if (heightOf(left.left()) >= heightOf(inner)) {
                return new Node(left.left(), left.key(), new Node(inner, key, right));
            }
            return new Node(new Node(left.left(), left.key(), inner.left()), inner.key(), new Node(inner.right(), key, right));
        }
        if (heightOf(right) > heightOf(left) + 1) {
            Node inner = right.left();
            if (heightOf(right.right()) >= heightOf(inner)) {
                return new Node(new Node(left, key, inner), right.key(), right.right());
            }
            return new Node(new Node(left, key, inner.left()), inner.key(), new Node(inner.right(), right.key(), right.right()));
        }
        return new Node(left, key, right);
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Node root = null;
        for (int key = 1; key <= 1000; key++) root = insert(root, key); // a plain BST would have height 1000
        check(heightOf(root) == 10);
        Node small = insert(insert(insert(null, 3), 1), 2); // the left-right case
        check(small.key() == 2 && small.left().key() == 1 && small.right().key() == 3);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the height of a tree; an empty one has height 0. */
const heightOf = (node) => node?.height ?? 0;

/** Returns a node with the right height. */
const makeNode = (left, key, right) => ({ left, key, right, height: 1 + Math.max(heightOf(left), heightOf(right)) });

/** Builds a node from balanced parts whose heights differ by at most 2, rotating if needed. */
function balanced(left, key, right) {
  if (heightOf(left) > heightOf(right) + 1) {
    const inner = left.right;
    if (heightOf(left.left) >= heightOf(inner)) return makeNode(left.left, left.key, makeNode(inner, key, right));
    return makeNode(makeNode(left.left, left.key, inner.left), inner.key, makeNode(inner.right, key, right));
  }
  if (heightOf(right) > heightOf(left) + 1) {
    const inner = right.left;
    if (heightOf(right.right) >= heightOf(inner)) return makeNode(makeNode(left, key, inner), right.key, right.right);
    return makeNode(makeNode(left, key, inner.left), inner.key, makeNode(inner.right, right.key, right.right));
  }
  return makeNode(left, key, right);
}

/** Inserts key once and returns the new root. */
function insert(node, key) {
  if (!node) return makeNode(null, key, null);
  if (key === node.key) return node;
  return key < node.key
    ? balanced(insert(node.left, key), node.key, node.right)
    : balanced(node.left, node.key, insert(node.right, key));
}

let root = null;
for (let key = 1; key <= 1000; key += 1) root = insert(root, key); // a plain BST would have height 1000
assert.equal(root.height, 10);
const small = [3, 1, 2].reduce(insert, null); // the left-right case
assert.deepEqual([small.left.key, small.key, small.right.key], [1, 2, 3]);
```

### Rust

```rust
type Link = Option<Box<Node>>;

struct Node {
    left: Link,
    right: Link,
    key: i32,
    height: i32,
}

/// Returns the height of a tree; an empty one has height 0.
fn height(link: &Link) -> i32 {
    link.as_ref().map_or(0, |node| node.height)
}

impl Node {
    /// Recomputes the height from the children.
    fn update(&mut self) {
        self.height = 1 + height(&self.left).max(height(&self.right));
    }

    /// Returns the height of the left side minus that of the right side.
    fn balance(&self) -> i32 {
        height(&self.left) - height(&self.right)
    }
}

/// Lifts the left child above node and returns it.
fn rotate_right(mut node: Box<Node>) -> Box<Node> {
    let Some(mut pivot) = node.left.take() else { return node };
    node.left = pivot.right.take();
    node.update();
    pivot.right = Some(node);
    pivot.update();
    pivot
}

/// Lifts the right child above node and returns it.
fn rotate_left(mut node: Box<Node>) -> Box<Node> {
    let Some(mut pivot) = node.right.take() else { return node };
    node.right = pivot.left.take();
    node.update();
    pivot.left = Some(node);
    pivot.update();
    pivot
}

/// Restores the balance of node, whose subtrees are balanced; returns the new root.
fn rebalance(mut node: Box<Node>) -> Box<Node> {
    node.update();
    if node.balance() > 1 {
        if node.left.as_ref().is_some_and(|left| left.balance() < 0) {
            node.left = node.left.take().map(rotate_left);
        }
        return rotate_right(node);
    }
    if node.balance() < -1 {
        if node.right.as_ref().is_some_and(|right| right.balance() > 0) {
            node.right = node.right.take().map(rotate_right);
        }
        return rotate_left(node);
    }
    node
}

/// Inserts key once and returns the new root.
fn insert(link: Link, key: i32) -> Box<Node> {
    let Some(mut node) = link else {
        return Box::new(Node { left: None, right: None, key, height: 1 });
    };
    if key < node.key {
        node.left = Some(insert(node.left.take(), key));
    } else if key > node.key {
        node.right = Some(insert(node.right.take(), key));
    }
    rebalance(node)
}

fn main() {
    let mut root = None;
    for key in 1..=1000 {
        root = Some(insert(root, key)); // a plain BST would have height 1000
    }
    assert_eq!(height(&root), 10);
    let small = insert(Some(insert(Some(insert(None, 3)), 1)), 2); // the left-right case
    assert_eq!((small.key, small.height), (2, 2));
}
```

## Variants

- **Red-black tree**: a looser rule with fewer rotations.
- **Weight-balanced tree**: balances by subtree size instead of height.
- **Order-statistics AVL**: also stores subtree sizes, to find the k-th smallest.

## When to use / signals in a problem

- Many more searches than changes.
- A guaranteed O(log n) is needed together with sorted order.
- In practice, use the ordered map of your language, which is usually a red-black tree.

## Pitfalls

- Updating the lifted node's height before the lowered one. The lower one must come first.
- Choosing between a single and a double rotation by the inserted key. This fails for deletion. Use the child's balance.
- Not reattaching the root returned by a rotation.
- Stopping after one rotation on deletion. Higher nodes may also be unbalanced.

## Notes

For exams: the minimum number of nodes for heights 0 to 6 is 1, 2, 4, 7, 12, 20, 33. If height is counted in nodes instead of edges, everything shifts by one. Read the definition in the question.
