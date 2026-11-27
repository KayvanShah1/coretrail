---
title: "Binary search on the answer"
description: "Build a monotone feasibility predicate and derive its total cost."
chapter: search
order: 2
sequence: 302
level: "Core"
keywords: ["binary search on answer","monotone feasibility","Koko Eating Bananas","minimum rate"]
---

A rate x is feasible if it finishes all work within the allowed time. Under the rule that each pile needs `ceil(pile / x)` hours, that sum never increases when x rises. Feasible rates therefore form a suffix.

```python
def minimum_rate(piles, hours):
    """Each pile is positive. At least one hour per pile is available."""
    if not piles:
        return 0
    if hours < len(piles):
        raise ValueError("every pile needs at least one hour")

    lo, hi = 1, max(piles)
    while lo < hi:
        rate = (lo + hi) // 2
        required = sum((pile + rate - 1) // rate for pile in piles)
        if required <= hours:
            hi = rate
        else:
            lo = rate + 1
    return lo
```

On `[3, 6, 7, 11]` with 8 hours, rate 3 requires 10 hours and rate 4 requires 8, so the answer is 4. The largest pile supplies a feasible upper bound because it finishes each pile in one hour.

For n piles with maximum M, each check costs O(n) and the search makes O(log(M + 1)) checks. The total is O(n log(M + 1)) time and O(1) auxiliary space. For maximizing a feasible threshold, establish whether feasibility forms a prefix, then search for its final success using the [first-true loop]({{ '/dsa/search/boundaries/' | relative_url }}).
