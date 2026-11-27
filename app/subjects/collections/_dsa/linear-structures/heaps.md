---
title: "Heaps, top k & streaming median"
description: "Keep only the current best candidates or split a stream into two halves."
chapter: "linear-structures"
order: 4
sequence: 324
level: "Core"
keywords: ["heapq","Top K Frequent","priority queue","running median","two heaps"]
---

To retain the largest k values, keep a min-heap of at most k entries. Its root is the smallest retained value and the first one to replace. For the kth largest in mutable batch input, [quickselect]({{ '/dsa/sorting-selection/quickselect/' | relative_url }}) can avoid retaining a heap.

```python
from heapq import heappush, heappop, heapreplace


def largest_k(values, k):
    """Return up to k values, in heap order."""
    if k <= 0:
        return []
    heap = []
    for value in values:
        if len(heap) < k:
            heappush(heap, value)
        elif value > heap[0]:
            heapreplace(heap, value)
    return heap


class RunningMedian:
    def __init__(self):
        self.lower = []
        self.upper = []

    def add(self, value):
        heappush(self.lower, -value)
        heappush(self.upper, -heappop(self.lower))
        if len(self.upper) > len(self.lower):
            heappush(self.lower, -heappop(self.upper))

    def median(self):
        if not self.lower:
            return None
        if len(self.lower) > len(self.upper):
            return -self.lower[0]
        return (-self.lower[0] + self.upper[0]) / 2
```

The top-k scan takes O(n log(k + 1)) time and O(k) space. A frequency top-k problem first counts keys and ranks them by those counts. Sorting the final k adds O(k log(k + 1)). For a running median, every lower-half value is at most every upper-half value and lower holds at most one extra element. Inserting `2, 9, 4` yields medians `2, 5.5, 4`. Insertion is O(log n), the median lookup O(1), and exact storage O(n). For k sorted input streams, keep one pending head per stream, as in [sorted-matrix selection]({{ '/dsa/search/sorted-matrix-selection/' | relative_url }}).
