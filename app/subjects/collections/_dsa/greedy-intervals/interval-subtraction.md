---
title: "Subtract one interval list from another"
description: "Subtract sorted half-open ranges with a shared pointer and a cursor."
chapter: "greedy-intervals"
order: 5
sequence: 425
level: "Intermediate"
keywords: ["interval subtraction","sorted interval lists","half-open intervals","two pointers","float ranges"]
interview_queries: ["subtract intervals from a sorted list","subtract one float range from another"]
references: [{"title":"LeetCode Interval List Intersections, a related two-pointer problem","url":"https://leetcode.com/problems/interval-list-intersections/"}]
---

Keep the portions of list A that are outside every interval in list B. Both lists are sorted by start, with no overlaps within a list. Each range `[start, end)` is nonempty and can have fractional endpoints. Half-open intervals let the result use the same representation after any cut. Adjacent pieces retain their source range boundaries. For closed real intervals, confirm how open and closed endpoints should be represented in the result.

## Keep an unprocessed cursor in the current range

For each range in A, skip cuts ending at or before its start. A cut can leave a prefix to emit and advance the cursor beyond the removed span. If a cut reaches past the right end, retain it for the next range in A.

```python
def subtract_intervals(base, cuts):
    """The inputs are sorted sequences of disjoint half-open ranges."""
    pieces = []
    j = 0
    for start, end in base:
        while j < len(cuts) and cuts[j][1] <= start:
            j += 1
        cursor = start
        while j < len(cuts) and cuts[j][0] < end:
            cut_start, cut_end = cuts[j]
            if cursor < cut_start:
                pieces.append((cursor, cut_start))
            cursor = cut_end
            if cursor >= end:
                break
            j += 1
        if cursor < end:
            pieces.append((cursor, end))
    return pieces
```

Subtracting `[(4.3, 9.3)]` from `[(2.5, 7.5)]` leaves `[(2.5, 4.3)]`. With base ranges `[(0, 3), (5, 8), (9, 12)]` and one cut `[(2, 10)]`, the answer is `[(0, 2), (10, 12)]`. The second base range disappears and the same cut still applies to the third. A cut starting exactly at a base range's end removes nothing from it.

The cut pointer advances at most m times in total. Each base range can also cause one early exit when the current cut reaches the range's end. Time is O(n + m + z) including z emitted pieces. Auxiliary space is O(1) beyond those pieces. If the input cuts overlap or arrive out of order, sort and normalize them first. The related [merge and insert lesson]({{ '/dsa/greedy-intervals/merge-and-insert/' | relative_url }}) uses closed intervals, so adjust its endpoint rule if reusing it.

### Follow-up

Interval intersection emits the common span. Subtraction emits the gaps between cuts and must retain a cut that continues into later base ranges. If you only need remaining length, add the lengths of the emitted pieces as you find them.
