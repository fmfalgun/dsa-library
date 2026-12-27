---
slug: activity-selection
kind: concept
title: Activity selection and intervals
summary: Picks the most non-overlapping intervals by always taking the one that ends first; includes related interval problems.
type: algorithm
aliases: [interval scheduling, interval partitioning, meeting rooms]
complexity:
  most-intervals: {time: "O(n log n)", space: "O(n)"}
  fewest-rooms: {time: "O(n log n)", space: "O(n)"}
  merge-overlaps: {time: "O(n log n)", space: "O(n)"}
prerequisites: [greedy, heap]
tags: [greedy, intervals, sorting]
status: draft
show_on: [portfolio]
created: 2026-12-27
updated: 2026-12-27
---

## Intuition

You want to watch as many films as possible in one day. After each film, pick the one that **ends earliest** among those you can still catch. It leaves the most time for the rest.

## How it works

1. Sort the intervals by end time.
2. Take an interval if it starts at or after the end of the last one taken.

For (1, 4), (3, 5), (0, 6), (5, 7), (3, 9), (5, 9), (6, 10), (8, 11), already sorted by end:

| Interval | Last end | Decision |
| --- | --- | --- |
| 1 to 4 | none | take |
| 3 to 5 | 4 | skip |
| 0 to 6 | 4 | skip |
| 5 to 7 | 4 | take |
| 3 to 9, 5 to 9, 6 to 10 | 7 | skip |
| 8 to 11 | 7 | take |

**Why it is correct (exchange argument).** Let g be the interval that ends first, and take any best solution. Replace its first interval by g. Because g ends no later, it does not overlap the rest, and the count stays the same. So some best solution contains g. Repeat this for the remaining intervals.

**Rules that fail**

| Rule | Counter-example |
| --- | --- |
| earliest start | one interval that covers all others |
| shortest first | a short one that overlaps two neighbours: (0, 5), (4, 6), (5, 10) |
| fewest conflicts | also fails, but needs a larger example |

**Fewest rooms.** To hold all meetings, go through them by start time and keep the end times of the rooms in a heap. Reuse the room that is free first if it is free in time, otherwise open a new one. The answer equals the largest number of meetings at any one moment.

## Operations and complexity

| Problem | Sort by | Time |
| --- | --- | --- |
| most non-overlapping intervals | end | O(n log n) |
| fewest rooms | start, plus a heap | O(n log n) |
| merge overlapping intervals | start | O(n log n) |
| fewest points that hit every interval | end | O(n log n) |
| largest total weight without overlap | end, plus DP and binary search | O(n log n) |

If the intervals are already sorted, all but the heap and binary search versions take O(n).

## Implementation

```python
"""Interval problems: most activities, fewest rooms, and merging."""

import heapq


def select_activities(intervals):
    """Return the largest set of intervals (start, end) that do not overlap."""
    chosen = []
    for start, end in sorted(intervals, key=lambda interval: interval[1]):
        if not chosen or start >= chosen[-1][1]:
            chosen.append((start, end))
    return chosen


def fewest_rooms(meetings):
    """Return how many rooms are needed so that every meeting can take place."""
    room_ends = []  # end time of the last meeting in each room
    for start, end in sorted(meetings):
        if room_ends and room_ends[0] <= start:
            heapq.heapreplace(room_ends, end)
        else:
            heapq.heappush(room_ends, end)
    return len(room_ends)


def merge_intervals(intervals):
    """Return the intervals with all overlapping or touching ones joined."""
    merged = []
    for start, end in sorted(intervals):
        if merged and start <= merged[-1][1]:
            merged[-1] = (merged[-1][0], max(merged[-1][1], end))
        else:
            merged.append((start, end))
    return merged


activities = [(1, 4), (3, 5), (0, 6), (5, 7), (3, 9), (5, 9), (6, 10), (8, 11)]
assert select_activities(activities) == [(1, 4), (5, 7), (8, 11)]
assert select_activities([(0, 5), (4, 6), (5, 10)]) == [(0, 5), (5, 10)]
assert fewest_rooms([(0, 30), (5, 10), (15, 20)]) == 2
assert merge_intervals([(1, 3), (8, 10), (2, 6), (9, 9)]) == [(1, 6), (8, 10)]
```

## Variants

- **Fewest removals**: n minus the size of the largest non-overlapping set.
- **Weighted**: each interval has a value. Greedy fails; use `best[i] = max(best[i - 1], value + best[last compatible])`.
- **Deadlines**: to minimise the largest delay, do jobs in order of deadline.
- **Jobs with profit and deadlines**: sort by profit and give each job the latest free slot. Union-find makes this fast.
- **Sweep line**: +1 at each start and -1 at each end. The running total shows how many are active.

## When to use / signals in a problem

- Meetings, bookings, film times, CPU jobs.
- "Fewest arrows to burst all balloons", which is the fewest points problem.
- Any list of (start, end) pairs: first ask whether to sort by start or by end.

## Pitfalls

- Sorting by start for the selection problem.
- Not deciding whether touching intervals overlap: does a meeting that ends at 5 conflict with one that starts at 5? Use `>=` or `>` accordingly.
- When merging, forgetting `max` for an interval that lies inside the previous one.
- Using greedy when intervals have different values.

## Notes

The most non-overlapping intervals and the fewest points that hit every interval are always equal in number (with matching rules for touching ends). Both use the same greedy scan.
