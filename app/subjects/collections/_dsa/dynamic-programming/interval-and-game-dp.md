---
title: "Weighted interval scheduling & Burst Balloons"
description: "Avoid repeated compatibility scans and choose state boundaries that survive an action."
chapter: "dynamic-programming"
order: 6
sequence: 446
level: "Core"
keywords: ["Maximum Number of Events II","weighted interval DP","Burst Balloons"]
---

## Weighted interval scheduling

Sort inclusive-day events by start. For each event, binary-search the first later start strictly greater than its end and save that index once. Then a state (event index, picks remaining) chooses between skipping to i + 1 or taking the event and jumping to its compatible successor.

```python
def best_event_value(events, k):
    ordered = sorted(events)
    n = len(ordered)
    starts = [start for start, _, _ in ordered]
    following = []
    for _, end, _ in ordered:
        lo, hi = 0, n
        while lo < hi:
            mid = (lo + hi) // 2
            if starts[mid] <= end:
                lo = mid + 1
            else:
                hi = mid
        following.append(lo)

    fewer = [0] * (n + 1)
    for _ in range(min(k, n)):
        current = [0] * (n + 1)
        for i in range(n - 1, -1, -1):
            current[i] = max(current[i + 1], ordered[i][2] + fewer[following[i]])
        fewer = current
    return fewer[0]
```

For `[(1, 2, 4), (2, 3, 8), (3, 4, 5)]` with k = 2, the answer is 9. Re-scanning the suffix inside every memo state can cost O(n²k). Precomputation reduces the bound to O(n log(n + 1) + nk) time and O(n) extra space with rolling rows.

## Burst Balloons: choose the last balloon

In Burst Balloons, fix which balloon bursts **last** inside an open interval. Its 2 surviving neighbors are the interval boundaries, so the left and right subproblems are independent. Enumerating each split gives O(n³) time and O(n²) space.

```python
def burst_balloons(values):
    padded = [1, *values, 1]
    size = len(padded)
    best = [[0] * size for _ in padded]
    for width in range(2, size):
        for left in range(size - width):
            right = left + width
            best[left][right] = max(
                best[left][last]
                + padded[left] * padded[last] * padded[right]
                + best[last][right]
                for last in range(left + 1, right)
            )
    return best[0][-1]
```

`burst_balloons([3, 1, 5, 8])` returns 167. The base case is an open interval with no internal balloon. Increasing width ensures both subintervals are ready.

When the next choice belongs to an opponent, see [Stone Game II]({{ '/dsa/dynamic-programming/stone-game-ii/' | relative_url }}).
