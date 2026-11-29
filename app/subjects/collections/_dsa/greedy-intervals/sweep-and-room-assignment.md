---
title: "Sweep lines & meeting rooms"
description: "Count running work at event boundaries or reuse the earliest available room."
chapter: "greedy-intervals"
order: 3
sequence: 423
level: "Core"
keywords: ["sweep line","Meeting Rooms II","minimum workers","interval overlap"]
---

With half-open intervals [start, end), a worker finishing at time t is available for another job beginning at t. Group event deltas by time to make this rule explicit. If one logical job spans several records, first derive one interval per job under the problem's contract.

```python
from collections import defaultdict
from heapq import heappop, heappush


def peak_parallel_jobs(intervals):
    delta = defaultdict(int)
    for start, end in intervals:
        delta[start] += 1
        delta[end] -= 1
    active = best = 0
    for time in sorted(delta):
        active += delta[time]
        best = max(best, active)
    return best


def minimum_rooms(intervals):
    """Each half-open interval has positive length."""
    assigned_finishes = []
    for start, end in sorted(intervals):
        if assigned_finishes and assigned_finishes[0] <= start:
            heappop(assigned_finishes)
        heappush(assigned_finishes, end)
    return len(assigned_finishes)
```

For `[(1, 3), (2, 4), (3, 5)]`, both functions return 2. The second heap represents all rooms allocated so far, including idle rooms still carrying their previous finish time. Reuse the earliest one or allocate another. If the requirement is to track only **currently active** meetings, pop every finished meeting and take the maximum heap size over time.

Sorting gives O(n log n) time and O(n) extra space. Given a stream already ordered by start, heap room allocation costs O(n log(P + 1)) time and O(P) space for peak rooms P.

Use [overlap counts]({{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }}) to see how touching endpoints and pair counts change the heap.
