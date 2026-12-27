---
slug: leetcode-0146-lru-cache
kind: problem
title: "LRU Cache"
summary: "A cache with O(1) operations that drops the least recently used entry when full."
source: leetcode
source_id: "146"
url: https://leetcode.com/problems/lru-cache/
difficulty: Medium
uses: [hash-table, linked-list]
languages: [python]
tags: [hashing, linked-lists, interview]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Build a store with a fixed capacity. Reading or writing a key makes it the most recently used one. When a new key does not fit, remove the key that was not used for the longest time. Both operations must take O(1).

## Constraints

Capacity up to about 3000 and up to about 2 * 10^5 calls. Check the judge page for the exact limits.

## Key observation

A hash table finds a key in O(1) but does not know the order of use. A doubly linked list keeps the order and removes a known node in O(1). Together they do both.

## Approaches

### Brute force

Keep a list of keys in order of use and search it in each call. O(capacity) time per call.

### Optimal: hash table and doubly linked list

The table maps a key to its node, and the list runs from the oldest to the newest entry. Two guard nodes remove all special cases at the ends. O(1) per call, O(capacity) space.

## Solution

```python
class Entry:
    """A list node with a key and a value."""

    def __init__(self, key: int = 0, value: int = 0):
        self.key, self.value = key, value
        self.older = self.newer = self


class LRUCache:
    """A cache that drops the least recently used key when it is full."""

    def __init__(self, capacity: int):
        self.capacity = capacity
        self.entries: dict[int, Entry] = {}
        self.guard = Entry()  # closes the ring: guard.newer is the oldest, guard.older the newest

    def get(self, key: int) -> int:
        """Return the value of key and mark it as used, or return -1."""
        if key not in self.entries:
            return -1
        entry = self.entries[key]
        self._unlink(entry)
        self._link_newest(entry)
        return entry.value

    def put(self, key: int, value: int) -> None:
        """Store a value and drop the oldest key if there is no room."""
        if key in self.entries:
            self._unlink(self.entries[key])
        elif len(self.entries) == self.capacity:
            oldest = self.guard.newer
            self._unlink(oldest)
            del self.entries[oldest.key]
        self.entries[key] = Entry(key, value)
        self._link_newest(self.entries[key])

    def _unlink(self, entry: Entry) -> None:
        """Take entry out of the ring."""
        entry.older.newer, entry.newer.older = entry.newer, entry.older

    def _link_newest(self, entry: Entry) -> None:
        """Put entry at the newest end of the ring."""
        entry.older, entry.newer = self.guard.older, self.guard
        entry.older.newer = self.guard.older = entry


cache = LRUCache(2)
cache.put(1, 1)
cache.put(2, 2)
assert cache.get(1) == 1
cache.put(3, 3)  # drops key 2, because key 1 was just read
assert (cache.get(2), cache.get(3)) == (-1, 3)
cache.put(1, 10)  # an existing key: nothing is dropped
assert (cache.get(1), cache.get(3)) == (10, 3)
```

## Edge cases and pitfalls

- Reading also counts as use.
- Writing an existing key changes its value and must not remove another key.
- The node must store its key, because removing the oldest node must also delete its table entry.
- Python's `OrderedDict` offers `move_to_end` and does the same work.

## What this problem teaches

Combining two structures so that each covers the other's weakness: a `hash-table` for finding, a doubly `linked-list` for order.
