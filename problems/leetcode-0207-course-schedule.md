---
slug: leetcode-0207-course-schedule
kind: problem
title: "Course Schedule"
summary: "Decide whether courses with prerequisites can all be completed."
source: leetcode
source_id: "207"
url: https://leetcode.com/problems/course-schedule/
difficulty: Medium
uses: [topological-sort, depth-first-search]
languages: [python]
tags: [graphs]
status: unsolved
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Problem in my own words

Each pair says that one course needs another one first. Decide whether some order allows you to take all courses.

## Constraints

Up to about 2000 courses and 5000 pairs. Check the judge page for the exact limits.

## Key observation

Draw an edge from each prerequisite to its course. An order exists exactly when this directed graph has no cycle, because in a cycle every course waits for another one.

## Approaches

### Brute force

From each course, follow the prerequisites and look for the course itself. O(V * (V + E)) time.

### Optimal: topological sort (Kahn)

Repeatedly take a course without open prerequisites and lower the counts of the courses that wait for it. If all courses are taken, there is no cycle. O(V + E) time and space.

## Solution

```python
from collections import deque


def can_finish(course_count: int, prerequisites: list[list[int]]) -> bool:
    """Return whether all courses can be taken in some order."""
    unlocks: list[list[int]] = [[] for _ in range(course_count)]
    open_needs = [0] * course_count
    for course, needed in prerequisites:
        unlocks[needed].append(course)
        open_needs[course] += 1
    ready = deque(course for course in range(course_count) if open_needs[course] == 0)
    taken = 0
    while ready:
        taken += 1
        for course in unlocks[ready.popleft()]:
            open_needs[course] -= 1
            if open_needs[course] == 0:
                ready.append(course)
    return taken == course_count


assert can_finish(4, [[1, 0], [2, 0], [3, 1], [3, 2]])
assert not can_finish(2, [[1, 0], [0, 1]])
assert can_finish(3, [])
```

## Edge cases and pitfalls

- The pair `[a, b]` means that b comes first, so the edge runs from b to a.
- Courses without any pair are always possible.
- The graph may consist of several separate parts.

## What this problem teaches

"Is there a valid order?" means "is there a cycle?". `topological-sort` answers both and also gives the order.
