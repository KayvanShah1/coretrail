---
title: "Rotated arrays & peaks"
description: "Use a sorted half or adjacent slope to locate an answer."
chapter: search
order: 4
sequence: 304
level: "Intermediate"
keywords: ["search rotated sorted array","find peak element","binary search slope"]
---

## Rotated sorted array

With distinct values, one half of the current interval is sorted. Check whether the target belongs to that half and move the other boundary accordingly.

```python
def rotated_index(values, target):
    """values is an ascending array with distinct entries, possibly rotated."""
    lo, hi = 0, len(values) - 1
    while lo <= hi:
        mid = (lo + hi) // 2
        if values[mid] == target:
            return mid
        if values[lo] <= values[mid]:
            if values[lo] <= target < values[mid]:
                hi = mid - 1
            else:
                lo = mid + 1
        elif values[mid] < target <= values[hi]:
            lo = mid + 1
        else:
            hi = mid - 1
    return -1
```

For `[4, 5, 6, 7, 0, 1, 2]`, target 0 is at index 4. Time is O(log n) and extra space is O(1). With duplicates, equal left, middle, and right values can hide the rotation. After testing the midpoint, shrink both tied boundaries. Repeated ties can make the worst case O(n).

## A peak from a local slope

```python
def peak_index(values):
    """Nonempty input with unequal adjacent values."""
    lo, hi = 0, len(values) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if values[mid] < values[mid + 1]:
            lo = mid + 1
        else:
            hi = mid
    return lo
```

An uphill step guarantees some peak on its right before or at the right boundary under the virtual negative-infinity boundary convention. A downhill step gives the corresponding guarantee to its left, including mid. The loop takes O(log n) time and O(1) space. For `[1, 2, 3, 1]`, it returns 2.
