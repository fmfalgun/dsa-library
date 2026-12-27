---
slug: hash-table
kind: concept
title: Hash table
summary: Stores key-value pairs in an array indexed by a hash of the key, giving expected O(1) insert, lookup and delete.
type: data-structure
aliases: [hash map, dictionary, hash set]
complexity:
  insert: {time: "O(1) expected, O(n) worst", space: "O(1)"}
  lookup: {time: "O(1) expected, O(n) worst", space: "O(1)"}
  delete: {time: "O(1) expected, O(n) worst", space: "O(1)"}
prerequisites: [arrays, linked-list, amortized-analysis]
tags: [hashing]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

A cloakroom gives you a number for your coat, and the coat hangs on the hook with that number. Nobody searches the whole room. A hash table does the same: a function turns the key into a slot number, and you go straight there.

## How it works

1. The **hash function** turns the key into an integer.
2. **Compress** it to a slot: `slot = hash(key) % m`, where m is the number of slots.
3. **Collisions**: two keys can land in the same slot. This is unavoidable once there are more possible keys than slots.

The **load factor** is `alpha = n / m`: items stored divided by slots.

**Separate chaining.** Each slot holds a small list of its items. With m = 7 and keys 10, 3, 17, 5: 10 % 7 = 3, 3 % 7 = 3, 17 % 7 = 3 and 5 % 7 = 5. So slot 3 holds 10, 3, 17 and slot 5 holds 5. Here alpha = 4/7, and it may go above 1.

**Open addressing.** Every item lives in the array itself. On a collision, probe other slots:

| Probing | i-th probe | Weakness |
| --- | --- | --- |
| linear | (h + i) % m | primary clustering: long runs grow longer |
| quadratic | (h + i^2) % m | secondary clustering; may miss free slots |
| double hashing | (h1 + i * h2) % m | needs a second hash that is never 0 |

The same keys with linear probing: 10 goes to 3; 3 finds slot 3 taken and goes to 4; 17 tries 3 and 4 and goes to 5; 5 finds 5 taken and goes to 6. One cluster pushed key 5 out of its own slot.

**Deleting with open addressing.** You cannot simply empty a slot, because a search stops at the first empty slot and would miss items stored after it. Mark the slot as deleted (a tombstone): searches pass over it, and inserts may reuse it.

**Resizing.** When alpha passes a limit, commonly 0.75 for chaining, allocate about twice the slots and insert every item again. The slot depends on m, so items must be rehashed and not just copied. This makes insert amortized O(1).

## Operations and complexity

With keys spread evenly (simple uniform hashing):

| Case | Chaining | Open addressing |
| --- | --- | --- |
| unsuccessful search | Theta(1 + alpha) | at most 1 / (1 - alpha) probes |
| successful search | Theta(1 + alpha) | at most (1/alpha) ln(1 / (1 - alpha)) probes |
| worst case | O(n) | O(n) |

The open addressing bounds assume uniform hashing, which double hashing comes close to. Linear probing needs more: about (1 + 1/(1 - alpha)^2) / 2 probes for an unsuccessful search. At alpha = 0.5 that is 2.5 probes, and at 0.9 it is 50.5.

Space is O(n + m).

## Implementation

```python
"""Hash table with separate chaining and automatic resizing."""


class HashTable:
    """Maps hashable keys to values."""

    MAX_LOAD_FACTOR = 0.75

    def __init__(self, slot_count=8):
        """Create slot_count empty chains."""
        self._chains = [[] for _ in range(slot_count)]
        self._size = 0

    def __len__(self):
        """Return the number of stored pairs."""
        return self._size

    def _chain_for(self, key):
        """Return the chain that must hold key."""
        return self._chains[hash(key) % len(self._chains)]

    def put(self, key, value):
        """Insert the pair, or replace the value if key is present."""
        chain = self._chain_for(key)
        for index, (stored_key, _) in enumerate(chain):
            if stored_key == key:
                chain[index] = (key, value)
                return
        chain.append((key, value))
        self._size += 1
        if self._size > self.MAX_LOAD_FACTOR * len(self._chains):
            self._resize()

    def get(self, key):
        """Return the value for key; raise KeyError if absent."""
        for stored_key, value in self._chain_for(key):
            if stored_key == key:
                return value
        raise KeyError(key)

    def delete(self, key):
        """Remove key and its value; raise KeyError if absent."""
        chain = self._chain_for(key)
        for index, (stored_key, _) in enumerate(chain):
            if stored_key == key:
                chain.pop(index)
                self._size -= 1
                return
        raise KeyError(key)

    def _resize(self):
        """Double the slots and place every pair again."""
        old_chains = self._chains
        self._chains = [[] for _ in range(2 * len(old_chains))]
        for chain in old_chains:
            for key, value in chain:
                self._chain_for(key).append((key, value))


squares = HashTable()
for number in range(100):
    squares.put(number, number * number)
squares.put(7, "changed")
squares.delete(8)
assert len(squares) == 99
assert squares.get(7) == "changed" and squares.get(99) == 9801
try:
    squares.get(8)
    raise AssertionError("key 8 should be gone")
except KeyError:
    pass
```

In real Python code, use `dict` and `set`.

## Variants

| Name | Idea |
| --- | --- |
| Hash set | stores keys only |
| Robin Hood hashing | linear probing that keeps probe lengths even |
| Cuckoo hashing | two possible slots per key, so lookup is O(1) in the worst case |
| Perfect hashing | no collisions, for a fixed set of keys |
| Consistent hashing | spreads keys over servers and moves few keys when one is added |
| Bloom filter | a compact set that can give false positives but never false negatives |

| Language | Built-in |
| --- | --- |
| Python | `dict`, `set` (open addressing) |
| C++ | `std::unordered_map`, `std::unordered_set` |
| Java | `HashMap` (chaining; long chains become red-black trees) |
| Go | `map` |

## When to use / signals in a problem

- "Have I seen this before?", duplicates, first repeated item.
- Counting frequencies, or grouping by a key such as anagrams.
- Two-sum: look up `target - x` while scanning.
- Replacing an inner search loop to go from O(n^2) to O(n).
- Prefer a balanced tree when you need sorted order, ranges, or the nearest key.

## Pitfalls

- Keys must not change after insertion, or they can no longer be found. This is why Python refuses a list as a key.
- Equal keys must have equal hashes. In Java, override `equals` and `hashCode` together.
- A bad hash function, or an attacker choosing colliding keys, degrades everything to O(n). Python randomises string hashes for each process for this reason.
- Do not rely on iteration order. Python's `dict` keeps insertion order, but most other hash tables do not.
- In C and Java, `%` on a negative hash gives a negative result.
- With the division method, avoid m that is a power of 2 unless the hash mixes its bits well, because only the low bits are used. A prime m is safer.

## Notes

For exams: with n keys, m slots and uniform hashing, the expected number of colliding pairs is n(n - 1) / (2m). The birthday effect follows: with 365 slots, 23 keys collide with probability just over one half.
