---
title: "Fenwick trees & rank compression"
description: "Maintain prefix counts under point updates and query strictly smaller ranks."
chapter: "range-queries"
order: 2
sequence: 462
level: "Core"
keywords: ["Fenwick","Binary Indexed Tree","coordinate compression","Count of Smaller Numbers After Self"]
---

Count of Smaller Numbers After Self asks about the suffix of each index. Scan from right to left so all inserted values are eligible. Map sorted distinct values to consecutive positive ranks. Query ranks below the current value, then insert it.

```python
class Fenwick:
    def __init__(self, size):
        self.tree = [0] * (size + 1)

    def add(self, rank, change):
        if not 1 <= rank < len(self.tree):
            raise IndexError("rank out of bounds")
        while rank < len(self.tree):
            self.tree[rank] += change
            rank += rank & -rank

    def prefix(self, rank):
        if not 0 <= rank < len(self.tree):
            raise IndexError("rank out of bounds")
        total = 0
        while rank:
            total += self.tree[rank]
            rank -= rank & -rank
        return total


def smaller_after(values):
    ranks = {value: i for i, value in enumerate(sorted(set(values)), 1)}
    counts = Fenwick(len(ranks))
    answer = [0] * len(values)
    for i in range(len(values) - 1, -1, -1):
        rank = ranks[values[i]]
        answer[i] = counts.prefix(rank - 1)
        counts.add(rank, 1)
    return answer
```

`smaller_after([5, 2, 6, 1])` gives `[2, 1, 1, 0]`; equal values are excluded by `rank - 1`. The lowest set bit defines each stored block and jumps to the next block on update. A rank query or update takes O(log(u + 1)) for u distinct keys. The full scan costs O(n log(u + 1)) time and O(u) extra space besides output, including rank compression.

Binary search on a sorted Python list can find an insertion point in O(log n), but inserting there still shifts O(n) entries. A balanced tree augmented with subtree counts handles keys that were unknown initially. A [merge-based count]({{ '/dsa/sorting-selection/merge-and-inversions/' | relative_url }}) is an offline alternative.
