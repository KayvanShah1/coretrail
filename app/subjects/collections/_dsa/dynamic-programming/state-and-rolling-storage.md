---
title: "One-dimensional states & rolling storage"
description: "Translate a recurrence from memoized decisions to a bounded rolling state."
chapter: "dynamic-programming"
order: 1
sequence: 441
level: "Core"
keywords: ["House Robber","Decode Ways","Maximum Product Subarray","rolling DP","state definition"]
---

For House Robber, `best(i)` is the most obtainable from the first i positions. The last value can be skipped, or selected with the answer from two positions earlier. Evaluate from small prefixes to larger ones.

```python
def max_nonadjacent(values):
    prior_two = prior_one = 0
    for value in values:
        current = max(prior_one, prior_two + value)
        prior_two, prior_one = prior_one, current
    return prior_one


def max_product_subarray(values):
    """Input is nonempty."""
    largest = smallest = best = values[0]
    for i in range(1, len(values)):
        value = values[i]
        from_large, from_small = value * largest, value * smallest
        largest = max(value, from_large, from_small)
        smallest = min(value, from_large, from_small)
        best = max(best, largest)
    return best
```

Both scans have O(n) time and O(1) extra space. `[2, 7, 9, 3, 1]` gives 12 for the first. `[-2, 3, -4]` gives 24 for the second. A negative multiplier can turn the smallest product into the largest, so both ending states must survive. A prefix/suffix scan over zero-separated blocks is another maximum-product template for integer inputs.

For Decode Ways, define `ways(i)` on a prefix. Add the `i - 1` state for a nonzero last digit and the `i - 2` state for a legal two-digit number. `"10"` has one decoding and `"06"` has zero. For a circular robber variant, solve once excluding the first position and once excluding the last.
