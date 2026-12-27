---
slug: leetcode-0743-network-delay-time
kind: problem
title: "Network Delay Time"
summary: "Time until a signal from one node of a directed network reaches all others."
source: leetcode
source_id: "743"
url: https://leetcode.com/problems/network-delay-time/
difficulty: Medium
uses: [dijkstra]
languages: [python]
tags: [graphs, shortest-paths]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Directed connections have travel times. A signal starts at one node and spreads along all connections. Return when the last node receives it, or -1 if some node never does.

## Constraints

Up to about 100 nodes and 6000 connections; times are never negative. Check the judge page for the exact limits.

## Key observation

Each node receives the signal at its shortest distance from the start. The answer is the largest of these distances.

## Approaches

### Brute force

Relax all connections n - 1 times (`bellman-ford`). O(V * E) time.

### Optimal: Dijkstra with a heap

Always settle the node with the smallest known time. O(E log V) time, O(V + E) space.

## Solution

```python
import heapq


def network_delay(connections: list[list[int]], node_count: int, start: int) -> int:
    """Return when the last node receives the signal, or -1."""
    neighbours: dict[int, list[tuple[int, int]]] = {node: [] for node in range(1, node_count + 1)}
    for source, target, time in connections:
        neighbours[source].append((target, time))
    arrival: dict[int, int] = {}
    waiting = [(0, start)]
    while waiting:
        now, node = heapq.heappop(waiting)
        if node in arrival:
            continue  # an outdated entry
        arrival[node] = now
        for target, time in neighbours[node]:
            heapq.heappush(waiting, (now + time, target))
    return max(arrival.values()) if len(arrival) == node_count else -1


assert network_delay([[2, 1, 1], [2, 3, 1], [3, 4, 1]], 4, 2) == 2
assert network_delay([[1, 2, 1]], 2, 2) == -1
assert network_delay([[1, 2, 5], [1, 3, 1], [3, 2, 1]], 3, 1) == 2
```

## Edge cases and pitfalls

- The nodes start at 1.
- Connections work in one direction only.
- Skip heap entries of nodes that are already settled.
- Return -1 if fewer than n nodes were settled.

## What this problem teaches

Translating a story into a shortest-path question, then choosing `dijkstra` because no weight is negative.
