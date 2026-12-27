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

The same idea in other languages follows. Each program is complete and checks itself.

### C

```c
#include <assert.h>
#include <stdlib.h>

typedef struct {
    int start, end;
} Activity;

/* Orders activities by their end for qsort. */
static int by_end(const void *first, const void *second) {
    int left = ((const Activity *)first)->end, right = ((const Activity *)second)->end;
    return (left > right) - (left < right);
}

/* Moves a largest set of non-overlapping activities to the front; returns its size. */
size_t select_activities(Activity *activities, size_t count) {
    size_t chosen = 0;
    qsort(activities, count, sizeof *activities, by_end);
    for (size_t index = 0; index < count; index++)
        if (chosen == 0 || activities[index].start >= activities[chosen - 1].end)
            activities[chosen++] = activities[index];
    return chosen;
}

int main(void) {
    Activity activities[] = {{0, 6}, {1, 4}, {5, 9}, {3, 5}, {5, 7}, {8, 9}};
    assert(select_activities(activities, 6) == 3);
    assert(activities[0].start == 1 && activities[1].end == 7 && activities[2].start == 8);
    return 0;
}
```

### C++

```cpp
#include <algorithm>
#include <cassert>
#include <vector>

struct Activity {
    int start, end;
};

/// Returns a largest set of activities that do not overlap.
std::vector<Activity> select_activities(std::vector<Activity> activities) {
    std::ranges::sort(activities, {}, &Activity::end);
    std::vector<Activity> chosen;
    for (const Activity& activity : activities)
        if (chosen.empty() || activity.start >= chosen.back().end) chosen.push_back(activity);
    return chosen;
}

int main() {
    auto chosen = select_activities({{0, 6}, {1, 4}, {5, 9}, {3, 5}, {5, 7}, {8, 9}});
    assert(chosen.size() == 3 && chosen[0].end == 4 && chosen[1].end == 7 && chosen[2].end == 9);
    assert(select_activities({}).empty());
}
```

### C# (.NET)

```csharp
using static Algorithms;

Check(SelectActivities([(0, 6), (1, 4), (5, 9), (3, 5), (5, 7), (8, 9)]).SequenceEqual([(1, 4), (5, 7), (8, 9)]));
Check(FewestRooms([(0, 30), (5, 10), (10, 20)]) == 2);

// Throws when a condition does not hold.
static void Check(bool condition)
{
    if (!condition) throw new Exception("check failed");
}

static class Algorithms
{
    // Returns a largest set of activities that do not overlap.
    public static List<(int Start, int End)> SelectActivities(IEnumerable<(int Start, int End)> activities)
    {
        var chosen = new List<(int Start, int End)>();
        foreach (var activity in activities.OrderBy(activity => activity.End))
            if (chosen.Count == 0 || activity.Start >= chosen[^1].End) chosen.Add(activity);
        return chosen;
    }

    // Returns the fewest rooms in which all meetings fit: +1 at a start, -1 at an end.
    public static int FewestRooms((int Start, int End)[] meetings)
    {
        int used = 0, most = 0;
        var events = meetings.Select(meeting => (Time: meeting.Start, Change: 1))
            .Concat(meetings.Select(meeting => (Time: meeting.End, Change: -1)));
        foreach (var (_, change) in events.Order()) // at equal times, -1 comes first
            most = Math.Max(most, used += change);
        return most;
    }
}
```

### Go

```go
package main

import (
	"cmp"
	"slices"
)

type activity struct{ start, end int }

// selectActivities returns a largest set of activities that do not overlap.
func selectActivities(activities []activity) []activity {
	byEnd := func(first, second activity) int { return cmp.Compare(first.end, second.end) }
	var chosen []activity
	for _, candidate := range slices.SortedStableFunc(slices.Values(activities), byEnd) {
		if len(chosen) == 0 || candidate.start >= chosen[len(chosen)-1].end {
			chosen = append(chosen, candidate)
		}
	}
	return chosen
}

// check panics when a condition does not hold.
func check(condition bool) {
	if !condition {
		panic("check failed")
	}
}

func main() {
	chosen := selectActivities([]activity{{0, 6}, {1, 4}, {5, 9}, {3, 5}, {5, 7}, {8, 9}})
	check(slices.Equal(chosen, []activity{{1, 4}, {5, 7}, {8, 9}}))
}
```

### Java

```java
import java.util.*;

public class Main {
    record Activity(int start, int end) {}

    /** Returns a largest set of activities that do not overlap. */
    static List<Activity> selectActivities(List<Activity> activities) {
        List<Activity> sorted = new ArrayList<>(activities);
        sorted.sort(Comparator.comparingInt(Activity::end));
        List<Activity> chosen = new ArrayList<>();
        for (Activity activity : sorted) {
            if (chosen.isEmpty() || activity.start() >= chosen.getLast().end()) chosen.add(activity);
        }
        return chosen;
    }

    /** Throws when a condition does not hold. */
    static void check(boolean condition) {
        if (!condition) throw new AssertionError("check failed");
    }

    public static void main(String[] args) {
        List<Activity> chosen = selectActivities(List.of(new Activity(0, 6), new Activity(1, 4),
                new Activity(5, 9), new Activity(3, 5), new Activity(5, 7), new Activity(8, 9)));
        check(chosen.equals(List.of(new Activity(1, 4), new Activity(5, 7), new Activity(8, 9))));
    }
}
```

### JavaScript

```javascript
import assert from 'node:assert/strict';

/** Returns a largest set of [start, end] activities that do not overlap. */
function selectActivities(activities) {
  let free = -Infinity; // the time from which nothing is planned
  return activities
    .toSorted((first, second) => first[1] - second[1])
    .filter(([start, end]) => {
      if (start < free) return false;
      free = end;
      return true;
    });
}

const activities = [[0, 6], [1, 4], [5, 9], [3, 5], [5, 7], [8, 9]];
assert.deepEqual(selectActivities(activities), [[1, 4], [5, 7], [8, 9]]);
```

### Rust

```rust
/// Returns a largest set of (start, end) activities that do not overlap.
fn select_activities(mut activities: Vec<(i32, i32)>) -> Vec<(i32, i32)> {
    activities.sort_by_key(|&(_, end)| end);
    let mut chosen: Vec<(i32, i32)> = Vec::new();
    for activity in activities {
        if chosen.last().is_none_or(|&(_, end)| activity.0 >= end) {
            chosen.push(activity);
        }
    }
    chosen
}

fn main() {
    let chosen = select_activities(vec![(0, 6), (1, 4), (5, 9), (3, 5), (5, 7), (8, 9)]);
    assert_eq!(chosen, [(1, 4), (5, 7), (8, 9)]);
}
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
