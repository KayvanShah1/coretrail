---
title: "Quickselect & three-way partitioning"
description: "Find the kth ranked value without sorting the entire sequence."
chapter: "sorting-selection"
order: 2
sequence: 252
level: "Core"
keywords: ["quickselect","Dutch national flag","kth largest","partition"]
---

Partition the active range into values below, equal to, and above a sampled pivot. A rank in the equal band is answered immediately. Otherwise the other two bands establish which side still contains that rank.

```python
from random import randrange


def kth_smallest_in_place(values, k):
    """k is one-indexed. This mutates the input."""
    if not 1 <= k <= len(values):
        raise ValueError("rank out of bounds")
    lo, hi = 0, len(values) - 1
    rank = k - 1
    while True:
        pivot = values[randrange(lo, hi + 1)]
        left = scan = lo
        right = hi
        while scan <= right:
            if values[scan] < pivot:
                values[scan], values[left] = values[left], values[scan]
                left += 1
                scan += 1
            elif values[scan] > pivot:
                values[scan], values[right] = values[right], values[scan]
                right -= 1
            else:
                scan += 1
        if rank < left:
            hi = left - 1
        elif rank > right:
            lo = right + 1
        else:
            return pivot
```

The fourth value in `[9, 1, 3, 3, 5]` is 5. Expected time with uniform pivots is O(n), worst-case time is O(n²), and auxiliary space is O(1). A size-k heap uses O(n log(k + 1)) time and O(k) space and can process an iterator. Sort once when subsequent queries need many ranks or the complete ordering.
