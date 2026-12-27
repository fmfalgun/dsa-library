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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdbool.h>
#include <stdlib.h>
#include <string.h>

typedef struct Entry {
    const char *key; /* not copied: must outlive the table */
    int value;
    struct Entry *next;
} Entry;

enum { SLOT_COUNT = 64 }; /* fixed for brevity; a real table grows */

typedef struct {
    Entry *chains[SLOT_COUNT];
} HashTable;

/* Returns the slot of key, using the FNV-1a hash. */
size_t slot_of(const char *key) {
    unsigned long long hash = 14695981039346656037ULL;
    for (; *key != '\0'; key++) hash = (hash ^ (unsigned char)*key) * 1099511628211ULL;
    return hash % SLOT_COUNT;
}

/* Returns the link that points to key's entry, or to the NULL at the end of its chain. */
Entry **find_link(HashTable *table, const char *key) {
    Entry **link = &table->chains[slot_of(key)];
    while (*link != NULL && strcmp((*link)->key, key) != 0) link = &(*link)->next;
    return link;
}

/* Inserts the pair, or replaces the value if key is present. Aborts when out of memory. */
void put(HashTable *table, const char *key, int value) {
    Entry **link = find_link(table, key);
    if (*link == NULL) {
        *link = calloc(1, sizeof **link);
        if (*link == NULL) abort();
        (*link)->key = key;
    }
    (*link)->value = value;
}

/* Copies the value of key into *value; returns false when absent. */
bool get(HashTable *table, const char *key, int *value) {
    Entry *entry = *find_link(table, key);
    if (entry != NULL) *value = entry->value;
    return entry != NULL;
}

/* Deletes key; returns whether it was present. */
bool delete_key(HashTable *table, const char *key) {
    Entry **link = find_link(table, key), *removed = *link;
    if (removed == NULL) return false;
    *link = removed->next;
    free(removed);
    return true;
}

int main(void) {
    HashTable ages = {0};
    int age;
    put(&ages, "asha", 30);
    put(&ages, "ben", 25);
    put(&ages, "asha", 31);
    assert(get(&ages, "asha", &age) && age == 31);
    assert(delete_key(&ages, "ben") && !get(&ages, "ben", &age));
    assert(delete_key(&ages, "asha") && !delete_key(&ages, "asha"));
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <functional>
#include <list>
#include <string>
#include <utility>
#include <vector>

/// Hash table with separate chaining. In real code, use std::unordered_map.
template <typename Key, typename Value>
class HashTable {
public:
    /// Inserts the pair, or replaces the value if key is present.
    void put(const Key& key, Value value) {
        if (Value* stored = find(key)) {
            *stored = std::move(value);
            return;
        }
        chain_for(key).emplace_back(key, std::move(value));
        if (++size_ * 4 > chains_.size() * 3) grow();
    }

    /// Returns a pointer to the value of key, or nullptr when absent.
    Value* find(const Key& key) {
        for (auto& [stored_key, value] : chain_for(key))
            if (stored_key == key) return &value;
        return nullptr;
    }

    /// Deletes key; returns whether it was present.
    bool erase(const Key& key) {
        auto removed = chain_for(key).remove_if([&](const auto& pair) { return pair.first == key; });
        size_ -= removed;
        return removed > 0;
    }

private:
    using Chain = std::list<std::pair<Key, Value>>;

    /// Returns the chain that must hold key.
    Chain& chain_for(const Key& key) { return chains_[std::hash<Key>{}(key) % chains_.size()]; }

    /// Doubles the slots and places every pair again.
    void grow() {
        std::vector<Chain> old(2 * chains_.size());
        old.swap(chains_);
        for (auto& chain : old)
            for (auto& pair : chain) chain_for(pair.first).push_back(std::move(pair));
    }

    std::vector<Chain> chains_ = std::vector<Chain>(8);
    std::size_t size_ = 0;
};

int main() {
    HashTable<std::string, int> squares;
    for (int number = 0; number < 100; ++number) squares.put(std::to_string(number), number * number);
    squares.put("7", -1);
    assert(*squares.find("7") == -1 && *squares.find("99") == 9801);
    assert(squares.erase("8") && !squares.erase("8") && !squares.find("8"));
}
```

### C# (.NET)

```csharp
var squares = new HashTable<string, int>();
for (var number = 0; number < 100; number++) squares.Put($"{number}", number * number);
squares.Put("7", -1);
Check(squares.TryGet("7", out var value) && value == -1);
Check(squares.TryGet("99", out value) && value == 9801);
Check(squares.Delete("8") && !squares.Delete("8") && !squares.TryGet("8", out _));

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

// Hash table with separate chaining. In real code, use Dictionary<TKey, TValue>.
class HashTable<TKey, TValue> where TKey : notnull
{
    private List<(TKey Key, TValue Value)>[] chains = NewChains(8);
    private int size;

    // Returns count empty chains.
    private static List<(TKey, TValue)>[] NewChains(int count) =>
        Enumerable.Range(0, count).Select(_ => new List<(TKey, TValue)>()).ToArray();

    // Returns the chain that must hold key. The mask removes the sign of the hash code.
    private List<(TKey Key, TValue Value)> ChainFor(TKey key) =>
        chains[(key.GetHashCode() & int.MaxValue) % chains.Length];

    // Returns the position of key in its chain, or -1.
    private static int IndexIn(List<(TKey Key, TValue Value)> chain, TKey key) =>
        chain.FindIndex(pair => pair.Key.Equals(key));

    // Inserts the pair, or replaces the value if key is present.
    public void Put(TKey key, TValue value)
    {
        var chain = ChainFor(key);
        var index = IndexIn(chain, key);
        if (index >= 0)
        {
            chain[index] = (key, value);
            return;
        }
        chain.Add((key, value));
        if (++size * 4 > chains.Length * 3) Grow();
    }

    // Finds the value of key; returns false when absent.
    public bool TryGet(TKey key, out TValue? value)
    {
        var chain = ChainFor(key);
        var index = IndexIn(chain, key);
        value = index >= 0 ? chain[index].Value : default;
        return index >= 0;
    }

    // Deletes key; returns whether it was present.
    public bool Delete(TKey key)
    {
        var removed = ChainFor(key).RemoveAll(pair => pair.Key.Equals(key));
        size -= removed;
        return removed > 0;
    }

    // Doubles the slots and places every pair again.
    private void Grow()
    {
        var old = chains;
        chains = NewChains(2 * old.Length);
        foreach (var pair in old.SelectMany(chain => chain)) ChainFor(pair.Key).Add(pair);
    }
}
```

### Go

```go
package main

import (
	"fmt"
	"hash/maphash"
)

type entry struct {
	key   string
	value int
}

// hashTable uses separate chaining. In real code, use the built-in map.
type hashTable struct {
	chains [][]entry
	size   int
	seed   maphash.Seed
}

// newHashTable returns an empty table with 8 slots.
func newHashTable() *hashTable {
	return &hashTable{chains: make([][]entry, 8), seed: maphash.MakeSeed()}
}

// locate returns key's slot and its place in that chain, or -1 when absent.
func (t *hashTable) locate(key string) (slot, place int) {
	slot = int(maphash.String(t.seed, key) % uint64(len(t.chains)))
	for index, stored := range t.chains[slot] {
		if stored.key == key {
			return slot, index
		}
	}
	return slot, -1
}

// put inserts the pair, or replaces the value if key is present.
func (t *hashTable) put(key string, value int) {
	slot, place := t.locate(key)
	if place >= 0 {
		t.chains[slot][place].value = value
		return
	}
	t.chains[slot] = append(t.chains[slot], entry{key, value})
	t.size++
	if t.size*4 > len(t.chains)*3 {
		t.grow()
	}
}

// get returns the value of key; ok is false when it is absent.
func (t *hashTable) get(key string) (value int, ok bool) {
	slot, place := t.locate(key)
	if place < 0 {
		return 0, false
	}
	return t.chains[slot][place].value, true
}

// remove deletes key and reports whether it was present.
func (t *hashTable) remove(key string) bool {
	slot, place := t.locate(key)
	if place < 0 {
		return false
	}
	chain := t.chains[slot]
	chain[place] = chain[len(chain)-1] // order inside a chain does not matter
	t.chains[slot] = chain[:len(chain)-1]
	t.size--
	return true
}

// grow doubles the slots and places every pair again.
func (t *hashTable) grow() {
	old := t.chains
	t.chains = make([][]entry, 2*len(old))
	for _, chain := range old {
		for _, stored := range chain {
			slot, _ := t.locate(stored.key)
			t.chains[slot] = append(t.chains[slot], stored)
		}
	}
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	squares := newHashTable()
	for number := range 100 {
		squares.put(fmt.Sprint(number), number*number)
	}
	squares.put("7", -1)
	changed, _ := squares.get("7")
	last, _ := squares.get("99")
	check(changed == -1 && last == 9801)
	check(squares.remove("8") && !squares.remove("8"))
}
```

### Java

```java
import java.util.ArrayList;
import java.util.List;

/** Hash table with separate chaining. In real code, use HashMap. */
public class Main {
    private record Entry(String key, int value) {}

    private List<List<Entry>> chains = newChains(8);
    private int size;

    /** Returns count empty chains. */
    private static List<List<Entry>> newChains(int count) {
        List<List<Entry>> created = new ArrayList<>();
        for (int slot = 0; slot < count; slot++) created.add(new ArrayList<>());
        return created;
    }

    /** Returns the chain that must hold key. floorMod keeps the slot non-negative. */
    private List<Entry> chainFor(String key) {
        return chains.get(Math.floorMod(key.hashCode(), chains.size()));
    }

    /** Inserts the pair, or replaces the value if key is present. */
    void put(String key, int value) {
        delete(key);
        chainFor(key).add(new Entry(key, value));
        size++;
        if (size * 4 > chains.size() * 3) grow();
    }

    /** Returns the value of key, or null when absent. */
    Integer get(String key) {
        for (Entry entry : chainFor(key)) {
            if (entry.key().equals(key)) return entry.value();
        }
        return null;
    }

    /** Deletes key; returns whether it was present. */
    boolean delete(String key) {
        boolean removed = chainFor(key).removeIf(entry -> entry.key().equals(key));
        if (removed) size--;
        return removed;
    }

    /** Doubles the slots and places every pair again. */
    private void grow() {
        List<List<Entry>> old = chains;
        chains = newChains(2 * old.size());
        for (List<Entry> chain : old) {
            for (Entry entry : chain) chainFor(entry.key()).add(entry);
        }
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        Main squares = new Main();
        for (int number = 0; number < 100; number++) squares.put("" + number, number * number);
        squares.put("7", -1);
        check(squares.get("7") == -1 && squares.get("99") == 9801);
        check(squares.delete("8") && !squares.delete("8") && squares.get("8") == null);
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns the FNV-1a hash of a string as an unsigned 32-bit number. */
function hashOf(text) {
  let hash = 2166136261;
  for (const character of text) hash = Math.imul(hash ^ character.codePointAt(0), 16777619);
  return hash >>> 0;
}

/** Hash table with separate chaining and string keys. In real code, use Map. */
class HashTable {
  #chains = Array.from({ length: 8 }, () => []);
  #size = 0;

  /** Returns the chain that must hold key. */
  #chainFor(key) {
    return this.#chains[hashOf(key) % this.#chains.length];
  }

  /** Inserts the pair, or replaces the value if key is present. */
  put(key, value) {
    const chain = this.#chainFor(key);
    const entry = chain.find((stored) => stored.key === key);
    if (entry) {
      entry.value = value;
      return;
    }
    chain.push({ key, value });
    this.#size += 1;
    if (this.#size > 0.75 * this.#chains.length) this.#grow();
  }

  /** Returns the value of key, or undefined when absent. */
  get(key) {
    return this.#chainFor(key).find((stored) => stored.key === key)?.value;
  }

  /** Deletes key; returns whether it was present. */
  delete(key) {
    const chain = this.#chainFor(key);
    const place = chain.findIndex((stored) => stored.key === key);
    if (place < 0) return false;
    chain.splice(place, 1);
    this.#size -= 1;
    return true;
  }

  /** Doubles the slots and places every pair again. */
  #grow() {
    const entries = this.#chains.flat();
    this.#chains = Array.from({ length: 2 * this.#chains.length }, () => []);
    for (const entry of entries) this.#chainFor(entry.key).push(entry);
  }
}

const squares = new HashTable();
for (let number = 0; number < 100; number += 1) squares.put(`${number}`, number * number);
squares.put('7', -1);
assert.equal(squares.get('7'), -1);
assert.equal(squares.get('99'), 9801);
assert.ok(squares.delete('8') && !squares.delete('8'));
assert.equal(squares.get('8'), undefined);
```

### Rust

```rust
use std::hash::{BuildHasher, Hash, RandomState};

/// Hash table with separate chaining. In real code, use `HashMap`.
struct HashTable<K, V> {
    chains: Vec<Vec<(K, V)>>,
    size: usize,
    state: RandomState,
}

impl<K: Hash + Eq, V> HashTable<K, V> {
    /// Creates an empty table with 8 slots.
    fn new() -> Self {
        let chains = (0..8).map(|_| Vec::new()).collect();
        HashTable { chains, size: 0, state: RandomState::new() }
    }

    /// Returns the slot that must hold key.
    fn slot_of(&self, key: &K) -> usize {
        self.state.hash_one(key) as usize % self.chains.len()
    }

    /// Inserts the pair and returns the replaced value, if there was one.
    fn put(&mut self, key: K, value: V) -> Option<V> {
        let slot = self.slot_of(&key);
        if let Some(pair) = self.chains[slot].iter_mut().find(|pair| pair.0 == key) {
            return Some(std::mem::replace(&mut pair.1, value));
        }
        self.chains[slot].push((key, value));
        self.size += 1;
        if self.size * 4 > self.chains.len() * 3 {
            self.grow();
        }
        None
    }

    /// Returns the value of key, or None when absent.
    fn get(&self, key: &K) -> Option<&V> {
        let chain = &self.chains[self.slot_of(key)];
        chain.iter().find(|pair| pair.0 == *key).map(|pair| &pair.1)
    }

    /// Deletes key and returns its value, or None when absent.
    fn delete(&mut self, key: &K) -> Option<V> {
        let slot = self.slot_of(key);
        let place = self.chains[slot].iter().position(|pair| pair.0 == *key)?;
        self.size -= 1;
        Some(self.chains[slot].swap_remove(place).1)
    }

    /// Doubles the slots and places every pair again.
    fn grow(&mut self) {
        let doubled = (0..2 * self.chains.len()).map(|_| Vec::new()).collect();
        for (key, value) in std::mem::replace(&mut self.chains, doubled).into_iter().flatten() {
            let slot = self.slot_of(&key);
            self.chains[slot].push((key, value));
        }
    }
}

fn main() {
    let mut squares = HashTable::new();
    for number in 0..100 {
        squares.put(number, number * number);
    }
    assert_eq!(squares.put(7, -1), Some(49));
    assert_eq!((squares.get(&7), squares.get(&99)), (Some(&-1), Some(&9801)));
    assert_eq!((squares.delete(&8), squares.delete(&8)), (Some(64), None));
}
```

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
