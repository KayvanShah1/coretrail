---
title: "Unknown bounds & continuous bisection"
description: "Bracket an unknown answer and stop at the right integer or real precision."
chapter: search
order: 3
sequence: 303
level: "Intermediate"
keywords: ["exponential search","precision","epsilon","continuous binary search","bisection"]
interview_queries: ["binary search on an infinite interval","binary search with an unknown upper bound"]
---

## Find a bracket first

An unknown upper bound and a real-valued answer pose two different decisions. Doubling discovers a feasible bound. The answer's domain determines when to stop searching inside the bracket.

```python
def first_true_unknown_int(ok):
    """Search nonnegative integers. A feasible integer is guaranteed."""
    if ok(0):
        return 0
    lo, hi = 0, 1
    while not ok(hi):
        lo, hi = hi, hi * 2
    while lo + 1 < hi:
        mid = (lo + hi) // 2
        if ok(mid):
            hi = mid
        else:
            lo = mid
    return hi
```

For a first feasible value of 73, the doubling phase reaches 128. The bracket (64, 128] contains the answer. For the first feasible integer A, both phases together make O(log(A + 2)) checks with O(1) auxiliary space. Without an existence guarantee, give the search a cap and define a missing result.

## Stop at a real tolerance

```python
def first_true_real(lo, hi, ok, tolerance):
    """lo fails, hi succeeds, and the finite bracket spans the boundary."""
    if tolerance <= 0:
        raise ValueError("tolerance must be positive")
    while hi - lo > tolerance:
        mid = lo + (hi - lo) / 2
        if mid == lo or mid == hi:
            break
        if ok(mid):
            hi = mid
        else:
            lo = mid
    return hi
```

Given a bracket of width W, bisection uses O(1 + max(0, log₂(W / tolerance))) checks and O(1) auxiliary space. Returning the feasible endpoint preserves feasibility. For `first_true_real(0.0, 2.0, lambda x: x * x >= 2, 1e-6)`, the result is within the requested coordinate tolerance of √2. If the midpoint rounds to an endpoint, the floating-point representation has exhausted further progress. A real search with an unknown upper bound can double up to a finite cap before calling the bisection loop.

```python
from math import isfinite


def first_true_real_with_cap(ok, cap, tolerance):
    """Search [0, cap], returning None when the entire range fails."""
    if not isfinite(cap) or cap <= 0:
        raise ValueError("cap must be finite and positive")
    if not isfinite(tolerance) or tolerance <= 0:
        raise ValueError("tolerance must be finite and positive")
    if ok(0.0):
        return 0.0
    lo, hi = 0.0, min(1.0, cap)
    while not ok(hi):
        if hi == cap:
            return None
        lo, hi = hi, min(hi * 2, cap)
    return first_true_real(lo, hi, ok, tolerance)
```

Use O(1 + log₂(max(1, cap))) bracketing checks in the worst case, plus the bisection checks when a feasible bracket is found. An early success uses only the probes up to that bracket.

Use [horizontal equal-area cut]({{ '/dsa/search/equal-area-cut/' | relative_url }}) to compare epsilon bisection with an exact edge sweep.
