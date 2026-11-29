---
title: "Stacks, monotonic stacks & deques"
description: "Resolve nested syntax, nearest neighbors, and sliding extrema."
chapter: "linear-structures"
order: 3
sequence: 323
level: "Core"
keywords: ["Daily Temperatures","monotonic stack","sliding window maximum","Min Stack","postfix"]
---

| Need | What the structure stores |
|---|---|
| Match parentheses | The most recent unmatched opening symbol |
| Evaluate postfix | Operands until an operator consumes them, right operand popped first |
| Constant-time stack minimum | The minimum so far at each depth |
| Next greater value | Indices still waiting for a larger element |
| Largest value in a moving window | Candidate indices in decreasing value order |

## Next warmer day with a monotonic stack

Return the number of days to wait at each index. Use `0` when no warmer day follows. Equal temperatures stay on the stack.

```python
def next_warmer_days(temperatures):
    waits = [0] * len(temperatures)
    pending = []
    for i, temperature in enumerate(temperatures):
        while pending and temperatures[pending[-1]] < temperature:
            previous = pending.pop()
            waits[previous] = i - previous
        pending.append(i)
    return waits
```

For `[70, 70, 73, 71]`, the result is `[2, 1, 0, 0]`. Every index enters and leaves once, giving O(n) time and O(n) extra space.

## Sliding-window maximum with a monotonic deque

Return the largest value in each window. Keep the newer index when 2 values tie. It expires later.

```python
from collections import deque


def sliding_maximum(values, width):
    if not 1 <= width <= len(values):
        raise ValueError("invalid width")
    candidates = deque()
    result = []
    for i, value in enumerate(values):
        while candidates and candidates[0] <= i - width:
            candidates.popleft()
        while candidates and values[candidates[-1]] <= value:
            candidates.pop()
        candidates.append(i)
        if i >= width - 1:
            result.append(values[candidates[0]])
    return result
```

For `[4, 2, 4, 1]` and width 2, the maxima are `[4, 4, 4]`. Time is O(n), space O(width) beyond output. For a histogram area, a monotonic stack instead resolves the span of each bar at the first smaller height.
