---
title: "Greedy reach & exchange arguments"
description: "Choose a locally safe option and verify the proof's assumptions."
chapter: "greedy-intervals"
order: 1
sequence: 421
level: "Core"
keywords: ["Jump Game","activity selection","greedy exchange argument","interval scheduling"]
---

For Jump Game, every index at or below the current furthest reachable index is reachable. If a scan reaches a gap, no later index can repair it.

```python
def can_jump(jumps):
    farthest = 0
    for i, length in enumerate(jumps):
        if i > farthest:
            return False
        farthest = max(farthest, i + length)
    return True


def most_compatible(bookings):
    """Nonempty half-open intervals; each selected interval has value one."""
    selected = []
    for start, end in sorted(bookings, key=lambda item: item[1]):
        if not selected or start >= selected[-1][1]:
            selected.append((start, end))
    return selected
```

`[3, 2, 1, 0, 4]` cannot reach the end. Time is O(n) and space O(1). For the minimum number of jumps, count breadth-first layers implicitly. When the scan reaches the current layer's end, use the greatest extension as the next boundary.

Selecting the earliest finishing compatible booking leaves at least as much time as any alternative first selection. Replacing a best schedule's first booking with it leaves the rest feasible. This exchange proves the greedy step for equal-value intervals. Time is O(n log n) and extra space O(n) for the sorted copy. A long booking worth 100 can beat two short bookings worth 1 each. Weighted choices lead to [interval dynamic programming]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}).
