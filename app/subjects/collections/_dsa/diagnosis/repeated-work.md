---
title: "Lab: locate repeated work"
description: "Use a skewed fixture and count interval compatibility comparisons."
chapter: "diagnosis"
order: 1
sequence: 491
level: "Core"
keywords: ["complexity lab","time limit exceeded","operation counts","interval compatibility"]
---

## Compare on the same events

Create n events beginning on consecutive days, all ending on day n. Every scan for a compatible successor reaches the end. Compare a linear scan starting after each event with one binary search per event.

```python
def compatibility_probe_counts(n):
    starts = list(range(n))
    ends = [n] * n
    linear = binary = 0
    for i, end in enumerate(ends):
        for j in range(i + 1, n):
            linear += 1
            if starts[j] > end:
                break
        lo, hi = i + 1, n
        while lo < hi:
            binary += 1
            mid = (lo + hi) // 2
            if starts[mid] <= end:
                lo = mid + 1
            else:
                hi = mid
        assert lo == n
    return linear, binary
```

`compatibility_probe_counts(4)` returns `(6, 4)`. The linear counts grow as n(n − 1)/2. At `n = 128` the counts are `(8128, 649)`. At `n = 256` they are `(32640, 1546)`. Then ask what happens if a fresh scan appears inside every (index, picks remaining) state. The [interval DP lesson]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}) factors compatibility out of that state loop.

For sorted-list insertion, count both comparisons and moved entries. Binary search reduces comparisons, but a front insertion still moves the tail. Compare with [Fenwick updates]({{ '/dsa/range-queries/fenwick/' | relative_url }}) when rank counts are the required operation.
