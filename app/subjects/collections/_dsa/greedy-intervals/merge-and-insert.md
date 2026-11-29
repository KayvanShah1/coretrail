---
title: "Merge & insert intervals"
description: "Choose closed or half-open semantics before composing ranges."
chapter: "greedy-intervals"
order: 2
sequence: 422
level: "Core"
keywords: ["Merge Intervals","Insert Interval","closed intervals","half-open endpoints"]
---

Use `start <= last_end` to merge touching intervals if the specified representation requires it. This template merges touching **closed** intervals. For true half-open overlap, use a strict comparison.

```python
def merge_closed(intervals):
    result = []
    for start, end in sorted(intervals):
        if result and start <= result[-1][1]:
            result[-1][1] = max(result[-1][1], end)
        else:
            result.append([start, end])
    return result


def insert_closed(intervals, new_interval):
    """Existing closed intervals are sorted and pairwise disjoint."""
    start, end = new_interval
    i = 0
    result = []
    while i < len(intervals) and intervals[i][1] < start:
        result.append(list(intervals[i]))
        i += 1
    while i < len(intervals) and intervals[i][0] <= end:
        start = min(start, intervals[i][0])
        end = max(end, intervals[i][1])
        i += 1
    result.append([start, end])
    while i < len(intervals):
        result.append(list(intervals[i]))
        i += 1
    return result
```

Inserting `[2, 5]` into `[[1, 2], [4, 6], [8, 9]]` returns `[[1, 6], [8, 9]]`. The middle loop compares against the **current** merged end, which can grow. Arbitrary merge takes O(n log n) time and O(n) extra space for a sorted copy. Insertion into an already sorted disjoint list takes O(n) time and O(1) working space beyond the returned list.

Use [interval subtraction]({{ '/dsa/greedy-intervals/interval-subtraction/' | relative_url }}) to keep the portions that remain after removing cuts.
