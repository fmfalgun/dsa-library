---
slug: binary-tree
kind: concept
title: Binary tree and traversals
summary: A hierarchy where each node has at most two children, with preorder, inorder, postorder and level-order traversals.
type: data-structure
aliases: [tree traversal, binary tree, inorder traversal, preorder traversal, postorder traversal, level-order traversal]
complexity:
  traverse: {time: "O(n)", space: "O(h)"}
  search: {time: "O(n)", space: "O(h)"}
  height: {time: "O(n)", space: "O(h)"}
prerequisites: [recursion, linked-list, queue]
tags: [trees, recursion]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A family tree where every person has at most two children, called left and right. Each child is the root of its own smaller tree. That is why almost every tree function is a short recursion: solve the left side, solve the right side, combine.

## How it works

A node holds a value, a `left` link and a `right` link. An empty tree is `None`.

| Term | Meaning |
| --- | --- |
| root | the only node without a parent |
| leaf | a node without children |
| depth of a node | edges from the root to it |
| height of a tree | edges on the longest path from root to leaf; an empty tree has height -1 |

Some books count nodes instead of edges, which makes every height one larger. Check the convention.

**The four traversals**, on this tree:

```text
        1
       / \
      2   3
     / \
    4   5
```

| Traversal | Order of work | Result |
| --- | --- | --- |
| preorder | node, left, right | 1 2 4 5 3 |
| inorder | left, node, right | 4 2 5 1 3 |
| postorder | left, right, node | 4 5 2 3 1 |
| level order | row by row, using a queue | 1 2 3 4 5 |

**Rebuilding a tree.** Inorder plus preorder (or postorder) fixes the tree when values are distinct. The first preorder value is the root; find it in the inorder list, and everything left of it is the left subtree. Preorder plus postorder is not enough in general: a node with one child looks the same whether it is a left or right child.

**Kinds of binary tree**

| Kind | Rule |
| --- | --- |
| full | every node has 0 or 2 children |
| complete | all levels full except perhaps the last, which fills from the left |
| perfect | all leaves on the same level and every other node has 2 children |
| balanced | height stays O(log n) |
| degenerate | every node has one child, so it is a linked list |

## Operations and complexity

h is the height: about log2(n) when balanced, n - 1 when degenerate.

| Operation | Time | Extra space |
| --- | --- | --- |
| any traversal | O(n) | O(h) for the stack; level order O(w), w = widest level |
| search in an unordered tree | O(n) | O(h) |
| count, height, sum | O(n) | O(h) |

**Useful facts**

- Level d has at most 2^d nodes.
- A tree of height h has at least h + 1 and at most 2^(h + 1) - 1 nodes.
- A tree with n nodes has n - 1 edges, and n + 1 empty links.
- With L leaves and T nodes that have two children, L = T + 1.
- The number of different shapes with n nodes is the Catalan number C(2n, n) / (n + 1): 1, 2, 5, 14, 42 for n = 1 to 5.

## Implementation

```python
"""Binary tree traversals, height, and rebuilding from two traversals."""

from collections import deque


class TreeNode:
    """A value with optional left and right children."""

    def __init__(self, value, left=None, right=None):
        """Store the value and both links."""
        self.value = value
        self.left = left
        self.right = right


def preorder(node):
    """Return values in node, left, right order."""
    return [] if node is None else [node.value] + preorder(node.left) + preorder(node.right)


def inorder(root):
    """Return values in left, node, right order, using an explicit stack."""
    values, waiting, node = [], [], root
    while waiting or node is not None:
        while node is not None:
            waiting.append(node)
            node = node.left
        node = waiting.pop()
        values.append(node.value)
        node = node.right
    return values


def postorder(node):
    """Return values in left, right, node order."""
    return [] if node is None else postorder(node.left) + postorder(node.right) + [node.value]


def level_order(root):
    """Return a list of levels, each a list of values from left to right."""
    levels = []
    waiting = deque([root] if root is not None else [])
    while waiting:
        levels.append([node.value for node in waiting])
        for _ in range(len(waiting)):
            node = waiting.popleft()
            waiting.extend(child for child in (node.left, node.right) if child is not None)
    return levels


def height(node):
    """Return the number of edges on the longest downward path; -1 for an empty tree."""
    return -1 if node is None else 1 + max(height(node.left), height(node.right))


def rebuild(preorder_values, inorder_values):
    """Return the tree with these traversals; values must be distinct."""
    if not preorder_values:
        return None
    root_value = preorder_values[0]
    split = inorder_values.index(root_value)
    left = rebuild(preorder_values[1 : split + 1], inorder_values[:split])
    right = rebuild(preorder_values[split + 1 :], inorder_values[split + 1 :])
    return TreeNode(root_value, left, right)


root = TreeNode(1, TreeNode(2, TreeNode(4), TreeNode(5)), TreeNode(3))
assert preorder(root) == [1, 2, 4, 5, 3]
assert inorder(root) == [4, 2, 5, 1, 3]
assert postorder(root) == [4, 5, 2, 3, 1]
assert level_order(root) == [[1], [2, 3], [4, 5]]
assert height(root) == 2 and height(None) == -1
assert postorder(rebuild([1, 2, 4, 5, 3], [4, 2, 5, 1, 3])) == [4, 5, 2, 3, 1]
```

The recursive versions join lists for clarity. That copying makes them O(n * h), so append to one shared list when speed matters, as `inorder` does. `rebuild` is O(n^2) in the worst case; a dictionary from value to inorder index, with index ranges instead of slices, makes it O(n).

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stddef.h>
#include <string.h>

typedef struct Node {
    char value;
    struct Node *left, *right;
} Node;

/* Each traversal writes the values at out and returns the position after the last one. */
char *preorder(const Node *node, char *out) {
    if (node == NULL) return out;
    *out++ = node->value;
    return preorder(node->right, preorder(node->left, out));
}

/* Left, node, right. */
char *inorder(const Node *node, char *out) {
    if (node == NULL) return out;
    out = inorder(node->left, out);
    *out++ = node->value;
    return inorder(node->right, out);
}

/* Left, right, node. */
char *postorder(const Node *node, char *out) {
    if (node == NULL) return out;
    out = postorder(node->right, postorder(node->left, out));
    *out++ = node->value;
    return out;
}

/* Row by row, for trees of at most 64 nodes. */
char *level_order(const Node *root, char *out) {
    const Node *queue[64];
    size_t front = 0, rear = 0;
    if (root != NULL) queue[rear++] = root;
    while (front < rear) {
        const Node *node = queue[front++];
        *out++ = node->value;
        if (node->left != NULL) queue[rear++] = node->left;
        if (node->right != NULL) queue[rear++] = node->right;
    }
    return out;
}

/* Edges on the longest downward path; -1 for an empty tree. */
int height(const Node *node) {
    if (node == NULL) return -1;
    int left = height(node->left), right = height(node->right);
    return 1 + (left > right ? left : right);
}

int main(void) {
    Node four = {'4', NULL, NULL}, five = {'5', NULL, NULL}, three = {'3', NULL, NULL};
    Node two = {'2', &four, &five}, one = {'1', &two, &three};
    char text[8];
    *preorder(&one, text) = '\0';
    assert(strcmp(text, "12453") == 0);
    *inorder(&one, text) = '\0';
    assert(strcmp(text, "42513") == 0);
    *postorder(&one, text) = '\0';
    assert(strcmp(text, "45231") == 0);
    *level_order(&one, text) = '\0';
    assert(strcmp(text, "12345") == 0);
    assert(height(&one) == 2 && height(NULL) == -1);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <memory>
#include <queue>
#include <vector>

struct Node {
    int value;
    std::unique_ptr<Node> left, right;
};

/// Creates a node that owns both children.
std::unique_ptr<Node> make(int value, std::unique_ptr<Node> left = nullptr, std::unique_ptr<Node> right = nullptr) {
    return std::make_unique<Node>(Node{value, std::move(left), std::move(right)});
}

/// Visits node, left, right. Moving the visit line gives the other two orders.
template <typename Visit>
void preorder(const Node* node, Visit visit) {
    if (!node) return;
    visit(node->value);
    preorder(node->left.get(), visit);
    preorder(node->right.get(), visit);
}

/// Visits left, node, right.
template <typename Visit>
void inorder(const Node* node, Visit visit) {
    if (!node) return;
    inorder(node->left.get(), visit);
    visit(node->value);
    inorder(node->right.get(), visit);
}

/// Visits left, right, node.
template <typename Visit>
void postorder(const Node* node, Visit visit) {
    if (!node) return;
    postorder(node->left.get(), visit);
    postorder(node->right.get(), visit);
    visit(node->value);
}

/// Visits row by row with a queue.
template <typename Visit>
void level_order(const Node* root, Visit visit) {
    std::queue<const Node*> waiting;
    if (root) waiting.push(root);
    while (!waiting.empty()) {
        const Node* node = waiting.front();
        waiting.pop();
        visit(node->value);
        if (node->left) waiting.push(node->left.get());
        if (node->right) waiting.push(node->right.get());
    }
}

/// Returns the edges on the longest downward path; -1 for an empty tree.
int height(const Node* node) {
    return node ? 1 + std::max(height(node->left.get()), height(node->right.get())) : -1;
}

int main() {
    auto root = make(1, make(2, make(4), make(5)), make(3));
    std::vector<int> seen;
    auto record = [&seen](int value) { seen.push_back(value); };
    preorder(root.get(), record);
    inorder(root.get(), record);
    postorder(root.get(), record);
    level_order(root.get(), record);
    assert((seen == std::vector{1, 2, 4, 5, 3, 4, 2, 5, 1, 3, 4, 5, 2, 3, 1, 1, 2, 3, 4, 5}));
    assert(height(root.get()) == 2 && height(nullptr) == -1);
}
```

### C# (.NET)

```csharp
var root = new Node(1, new Node(2, new Node(4), new Node(5)), new Node(3));
Check(Tree.Preorder(root).SequenceEqual([1, 2, 4, 5, 3]));
Check(Tree.Inorder(root).SequenceEqual([4, 2, 5, 1, 3]));
Check(Tree.Postorder(root).SequenceEqual([4, 5, 2, 3, 1]));
Check(Tree.LevelOrder(root).SequenceEqual([1, 2, 3, 4, 5]));
Check(Tree.Height(root) == 2 && Tree.Height(null) == -1);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

record Node(int Value, Node? Left = null, Node? Right = null);

static class Tree
{
    // Node, left, right.
    public static IEnumerable<int> Preorder(Node? node) =>
        node == null ? [] : [node.Value, .. Preorder(node.Left), .. Preorder(node.Right)];

    // Left, node, right.
    public static IEnumerable<int> Inorder(Node? node) =>
        node == null ? [] : [.. Inorder(node.Left), node.Value, .. Inorder(node.Right)];

    // Left, right, node.
    public static IEnumerable<int> Postorder(Node? node) =>
        node == null ? [] : [.. Postorder(node.Left), .. Postorder(node.Right), node.Value];

    // Row by row, with a queue.
    public static IEnumerable<int> LevelOrder(Node root)
    {
        var waiting = new Queue<Node>([root]);
        while (waiting.TryDequeue(out var node))
        {
            yield return node.Value;
            if (node.Left != null) waiting.Enqueue(node.Left);
            if (node.Right != null) waiting.Enqueue(node.Right);
        }
    }

    // Edges on the longest downward path; -1 for an empty tree.
    public static int Height(Node? node) =>
        node == null ? -1 : 1 + Math.Max(Height(node.Left), Height(node.Right));
}
```

### Go

```go
package main

import "slices"

type node struct {
	value       int
	left, right *node
}

// preorder visits node, left, right.
func (n *node) preorder(visit func(int)) {
	if n != nil {
		visit(n.value)
		n.left.preorder(visit)
		n.right.preorder(visit)
	}
}

// inorder visits left, node, right.
func (n *node) inorder(visit func(int)) {
	if n != nil {
		n.left.inorder(visit)
		visit(n.value)
		n.right.inorder(visit)
	}
}

// postorder visits left, right, node.
func (n *node) postorder(visit func(int)) {
	if n != nil {
		n.left.postorder(visit)
		n.right.postorder(visit)
		visit(n.value)
	}
}

// levelOrder visits row by row with a queue.
func (n *node) levelOrder(visit func(int)) {
	waiting := []*node{n}
	for len(waiting) > 0 {
		current := waiting[0]
		waiting = waiting[1:]
		if current != nil {
			visit(current.value)
			waiting = append(waiting, current.left, current.right)
		}
	}
}

// height returns the edges on the longest downward path; -1 for an empty tree.
func (n *node) height() int {
	if n == nil {
		return -1
	}
	return 1 + max(n.left.height(), n.right.height())
}

func main() {
	root := &node{1, &node{2, &node{value: 4}, &node{value: 5}}, &node{value: 3}}
	var seen []int
	record := func(value int) { seen = append(seen, value) }
	root.preorder(record)
	root.inorder(record)
	root.postorder(record)
	root.levelOrder(record)
	want := []int{1, 2, 4, 5, 3, 4, 2, 5, 1, 3, 4, 5, 2, 3, 1, 1, 2, 3, 4, 5}
	if !slices.Equal(seen, want) || root.height() != 2 {
		panic("check failed")
	}
}
```

### Java

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.List;
import java.util.Queue;

public class Main {
    record Node(int value, Node left, Node right) {}

    /** Adds the values in node, left, right order to out. */
    static void preorder(Node node, List<Integer> out) {
        if (node == null) return;
        out.add(node.value());
        preorder(node.left(), out);
        preorder(node.right(), out);
    }

    /** Adds the values in left, node, right order to out. */
    static void inorder(Node node, List<Integer> out) {
        if (node == null) return;
        inorder(node.left(), out);
        out.add(node.value());
        inorder(node.right(), out);
    }

    /** Adds the values in left, right, node order to out. */
    static void postorder(Node node, List<Integer> out) {
        if (node == null) return;
        postorder(node.left(), out);
        postorder(node.right(), out);
        out.add(node.value());
    }

    /** Adds the values row by row to out, using a queue. */
    static void levelOrder(Node root, List<Integer> out) {
        Queue<Node> waiting = new ArrayDeque<>();
        waiting.add(root);
        while (!waiting.isEmpty()) {
            Node node = waiting.remove();
            out.add(node.value());
            if (node.left() != null) waiting.add(node.left());
            if (node.right() != null) waiting.add(node.right());
        }
    }

    /** Returns the edges on the longest downward path; -1 for an empty tree. */
    static int height(Node node) {
        return node == null ? -1 : 1 + Math.max(height(node.left()), height(node.right()));
    }

    /** Creates a node without children. */
    static Node leaf(int value) {
        return new Node(value, null, null);
    }

    public static void main(String[] args) {
        Node root = new Node(1, new Node(2, leaf(4), leaf(5)), leaf(3));
        List<Integer> seen = new ArrayList<>();
        preorder(root, seen);
        inorder(root, seen);
        postorder(root, seen);
        levelOrder(root, seen);
        List<Integer> want = List.of(1, 2, 4, 5, 3, 4, 2, 5, 1, 3, 4, 5, 2, 3, 1, 1, 2, 3, 4, 5);
        if (!seen.equals(want) || height(root) != 2) throw new AssertionError("check failed");
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Creates a node. */
const node = (value, left = null, right = null) => ({ value, left, right });

/** Returns the values in node, left, right order. */
const preorder = (root) => (root ? [root.value, ...preorder(root.left), ...preorder(root.right)] : []);

/** Returns the values in left, node, right order. */
const inorder = (root) => (root ? [...inorder(root.left), root.value, ...inorder(root.right)] : []);

/** Returns the values in left, right, node order. */
const postorder = (root) => (root ? [...postorder(root.left), ...postorder(root.right), root.value] : []);

/** Returns the edges on the longest downward path; -1 for an empty tree. */
const height = (root) => (root ? 1 + Math.max(height(root.left), height(root.right)) : -1);

/** Returns one array of values per level. */
function levelOrder(root) {
  const levels = [];
  let level = root ? [root] : [];
  while (level.length > 0) {
    levels.push(level.map((item) => item.value));
    level = level.flatMap((item) => [item.left, item.right]).filter(Boolean);
  }
  return levels;
}

const root = node(1, node(2, node(4), node(5)), node(3));
assert.deepEqual(preorder(root), [1, 2, 4, 5, 3]);
assert.deepEqual(inorder(root), [4, 2, 5, 1, 3]);
assert.deepEqual(postorder(root), [4, 5, 2, 3, 1]);
assert.deepEqual(levelOrder(root), [[1], [2, 3], [4, 5]]);
assert.equal(height(root), 2);
```

### Rust

```rust
use std::collections::VecDeque;

type Link = Option<Box<Node>>;

struct Node {
    value: i32,
    left: Link,
    right: Link,
}

/// Creates a non-empty link.
fn node(value: i32, left: Link, right: Link) -> Link {
    Some(Box::new(Node { value, left, right }))
}

/// Appends the values in node, left, right order.
fn preorder(link: &Link, out: &mut Vec<i32>) {
    if let Some(node) = link {
        out.push(node.value);
        preorder(&node.left, out);
        preorder(&node.right, out);
    }
}

/// Appends the values in left, node, right order.
fn inorder(link: &Link, out: &mut Vec<i32>) {
    if let Some(node) = link {
        inorder(&node.left, out);
        out.push(node.value);
        inorder(&node.right, out);
    }
}

/// Appends the values in left, right, node order.
fn postorder(link: &Link, out: &mut Vec<i32>) {
    if let Some(node) = link {
        postorder(&node.left, out);
        postorder(&node.right, out);
        out.push(node.value);
    }
}

/// Appends the values row by row, using a queue.
fn level_order(root: &Link, out: &mut Vec<i32>) {
    let mut waiting = VecDeque::from([root]);
    while let Some(link) = waiting.pop_front() {
        if let Some(node) = link {
            out.push(node.value);
            waiting.extend([&node.left, &node.right]);
        }
    }
}

/// Returns the edges on the longest downward path; -1 for an empty tree.
fn height(link: &Link) -> i32 {
    link.as_ref().map_or(-1, |node| 1 + height(&node.left).max(height(&node.right)))
}

fn main() {
    let two = node(2, node(4, None, None), node(5, None, None));
    let root = node(1, two, node(3, None, None));
    let mut seen = Vec::new();
    preorder(&root, &mut seen);
    inorder(&root, &mut seen);
    postorder(&root, &mut seen);
    level_order(&root, &mut seen);
    assert_eq!(seen, [1, 2, 4, 5, 3, 4, 2, 5, 1, 3, 4, 5, 2, 3, 1, 1, 2, 3, 4, 5]);
    assert_eq!((height(&root), height(&None)), (2, -1));
}
```

## Variants

- **Binary search tree**: ordered, so search follows one path.
- **AVL and red-black trees**: search trees that keep themselves balanced.
- **Heap**: a complete tree stored in an array.
- **Expression tree**: operators inside, operands at the leaves. Its postorder is postfix notation.
- **Threaded tree**: uses the empty links to point to the inorder successor.
- **N-ary tree and trie**: more than two children per node.

## When to use / signals in a problem

| Need | Traversal |
| --- | --- |
| copy or save a tree | preorder |
| sorted values from a search tree | inorder |
| delete a tree, or compute sizes and heights | postorder |
| shortest depth, or anything per level | level order |

## Pitfalls

- Forgetting the empty-tree case.
- Recursion depth on a degenerate tree: about 1,000 nodes is enough to break default Python.
- Minimum depth is not `1 + min(left, right)` when one child is missing. A missing child is not a leaf.
- Mixing up edge-based and node-based height.

## Notes

Morris traversal does an inorder walk in O(1) extra space by temporarily linking each node's inorder predecessor back to it, then restoring the tree.
