---
title: "First true, lower bound & upper bound"
description: "Find the boundary of a monotone predicate and handle a missing match."
chapter: search
order: 1
sequence: 301
level: "Core"
keywords: ["lower bound","upper bound","first true","last true","binary search duplicates"]
---

## Keep the endpoint convention consistent

Search the half-open interval [lo, hi). If `ok(mid)` succeeds, mid could be the first true position, so keep it as the new upper bound. If it fails, every position through mid fails. The original hi acts as a sentinel if no position succeeds.

```python
def first_true(lo, hi, ok):
    while lo < hi:
        mid = (lo + hi) // 2
        if ok(mid):
            hi = mid
        else:
            lo = mid + 1
    return lo


def lower_bound(values, target):
    return first_true(0, len(values), lambda i: values[i] >= target)


def upper_bound(values, target):
    return first_true(0, len(values), lambda i: values[i] > target)
```

For `[1, 2, 2, 5]` and target 2, lower bound returns 1 and upper bound returns 3. The difference counts occurrences. An empty input returns 0 for either call. For exact search, verify the lower-bound index is in range and its value equals the target.

For W candidates, the loop makes O(log(W + 1)) predicate calls with O(1) auxiliary space. With constant cost per check, this gives O(log(n + 1)) time on an n-element list. A true-then-false predicate can find its last true position by searching for the first failure and subtracting one.

Use the same loop when a check evaluates a [candidate answer]({{ '/dsa/search/answer-space/' | relative_url }}).
