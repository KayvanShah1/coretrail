---
title: "Difference arrays & static queries"
description: "Encode interval additions at endpoints and recover all positions by a scan."
chapter: "range-queries"
order: 1
sequence: 461
level: "Core"
keywords: ["difference array","range addition","prefix sums","sparse table"]
---

When all updates arrive before any queries, mark just where each change starts and stops. A running prefix reconstructs the individual values. Here updates use inclusive endpoints on a zero-filled array.

```python
def apply_ranges(length, updates):
    delta = [0] * length
    for left, right, amount in updates:
        delta[left] += amount
        if right + 1 < length:
            delta[right + 1] -= amount
    for i in range(1, length):
        delta[i] += delta[i - 1]
    return delta
```

`apply_ranges(5, [(0, 2, 2), (2, 4, 3)])` returns `[2, 2, 5, 3, 3]`. With q updates and n positions, time is O(n + q), auxiliary space O(1) beyond the returned array. For half-open [left, right), remove at `right` instead.

[Prefix sums]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) answer static sum queries in O(1) after linear preprocessing. A static minimum or maximum can use a sparse table of power-of-two blocks. An idempotent operation such as minimum may combine two overlapping blocks in O(1), at O(n log n) preprocessing space and time. If updates and queries interleave, use a [Fenwick tree]({{ '/dsa/range-queries/fenwick/' | relative_url }}) or a [segment tree]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}).
