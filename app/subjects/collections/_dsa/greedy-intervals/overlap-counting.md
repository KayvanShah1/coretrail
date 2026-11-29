---
title: "Count overlapping intervals"
description: "Compute peak concurrency and count overlapping pairs with an explicit endpoint rule."
chapter: "greedy-intervals"
order: 4
sequence: 424
level: "Intermediate"
keywords: ["interval overlap","overlapping pair count","touching endpoints","peak concurrency","heap active intervals"]
interview_queries: ["does end equal start count as overlap","count overlapping pairs with a heap"]
---

You have a collection of time ranges. Find the greatest number active at any moment and the number of unordered pairs that overlap. First ask what happens when one range ends exactly when another starts. Under closed intervals `[start, end]` they overlap. Under half-open intervals `[start, end)` they can reuse the same resource.

| Requested output | What to keep |
|---|---|
| Peak concurrent intervals | Largest active count after adding any interval |
| Total overlapping pairs | Number active just before each new interval is added |
| Minimum number of identical rooms | Peak active count under the scheduling contract |

## Sort by start, expire by earliest end

```python
from heapq import heappop, heappush


def overlap_counts(intervals, *, closed=False):
    """Return (peak concurrent intervals, number of overlapping pairs)."""
    active = []
    peak = pairs = 0
    for start, end in sorted(intervals):
        if end < start:
            raise ValueError("interval end precedes its start")
        if not closed and start == end:
            continue

        while active:
            earliest_end = active[0]
            expired = earliest_end < start if closed else earliest_end <= start
            if not expired:
                break
            heappop(active)

        pairs += len(active)
        heappush(active, end)
        peak = max(peak, len(active))
    return peak, pairs
```

With ranges `[(1, 3), (3, 5), (3, 4)]`, the closed version returns `(3, 3)`. At time 3 the first range is still active, and each new range overlaps the earlier ones. The half-open version returns `(2, 1)` because the first range expires before the other two begin. Counting pairs before pushing prevents counting the new range against itself. Three duplicate nonempty ranges give three pairs and peak three.

Sorting costs O(n log(n + 1)) time and O(n) memory for the sorted copy. Each interval is pushed once and popped at most once. For already start-ordered input, scanning it directly takes O(n log(p + 2)) time and O(p) auxiliary space for peak p. The shown code sorts its input. Use [event deltas or room reuse]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}) when only the peak or number of allocated rooms is requested.

### Follow-up

In a sweep, closed intervals require processing starts before ends at the same timestamp. Half-open intervals release resources at that timestamp before new starts. Aggregating all deltas at one time works for half-open peak counts, while it could erase a peak for closed intervals.
