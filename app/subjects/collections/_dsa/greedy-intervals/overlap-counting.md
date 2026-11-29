---
title: "Count overlapping intervals"
description: "Compute peak concurrency and count overlapping pairs with an explicit endpoint rule."
chapter: "greedy-intervals"
order: 4
sequence: 424
level: "Intermediate"
keywords: ["interval overlap","overlapping pair count","touching endpoints","peak concurrency","heap active intervals"]
interview_queries: ["does end equal start count as overlap","count overlapping pairs with a heap"]
mermaid: true
---

Count the maximum active ranges and the total unordered pairs. At a shared endpoint, closed ranges overlap. Half-open ranges release the resource before the next start.

| Requested output | What to keep |
|---|---|
| Peak concurrent intervals | Largest active count after adding any interval |
| Total overlapping pairs | Number active just before each new interval is added |
| Minimum number of identical rooms | Peak active count under the scheduling contract |

## Sort by start, expire by earliest end

Every live interval makes 1 pair with the new interval. Count those pairs before pushing the new end.

{% capture diagram_code %}
flowchart LR
accTitle: Touching endpoints
X["Time 3: 1 ends, 2 start"] --> C["Closed: all 3 share time 3"]
X --> H["Half-open: only new 2 share time 3"]
{% endcapture %}
{% capture diagram_fallback %}
For intervals (1, 3), (3, 5), (3, 4), closed endpoints include all 3 at time 3, for peak 3 and 3 pairs. Half-open endpoints release the first range, for peak 2 and 1 pair.
{% endcapture %}
{% include diagram.html title="What is still active at time 3?" code=diagram_code fallback=diagram_fallback caption=true %}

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

For `[(1, 3), (3, 5), (3, 4)]` the closed version returns `(3, 3)` and the half-open version returns `(2, 1)`. With 3 duplicate nonempty ranges, the peak and pair count are both 3.

Sorting costs O(n log(n + 1)) time and O(n) memory for the sorted copy. Each interval is pushed once and popped at most once. For already start-ordered input, scanning it directly takes O(n log(p + 2)) time and O(p) auxiliary space for peak p. The shown code sorts its input. Use [event deltas or room reuse]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}) when only the peak or number of allocated rooms is requested.

### Follow-up

In a sweep, closed intervals require processing starts before ends at the same timestamp. Half-open intervals release resources at that timestamp before new starts. Aggregating all deltas at one time works for half-open peak counts, while it could erase a peak for closed intervals.
