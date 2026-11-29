---
title: "Kth value in a sorted matrix"
description: "Count ranks by staircase or merge sorted rows with a heap."
chapter: search
order: 5
sequence: 305
level: "Intermediate"
keywords: ["kth smallest element in a sorted matrix","staircase search","k-way merge"]
---

## Staircase count and value search

For an integer matrix sorted along both axes, start at the bottom-left. If the current value is at most x, every cell above it in that column also qualifies. Count them and advance a column. Otherwise move up.

```python
def kth_in_matrix(matrix, k):
    """Nonempty rectangular matrix. k is a valid one-indexed rank."""
    rows, cols = len(matrix), len(matrix[0])

    def count_at_most(value):
        row, col = rows - 1, 0
        count = 0
        while row >= 0 and col < cols:
            if matrix[row][col] <= value:
                count += row + 1
                col += 1
            else:
                row -= 1
        return count

    lo, hi = matrix[0][0], matrix[-1][-1]
    while lo < hi:
        mid = (lo + hi) // 2
        if count_at_most(mid) >= k:
            hi = mid
        else:
            lo = mid + 1
    return lo
```

For `[[1, 2], [2, 3]]`, the third value is 2. Both copies contribute to its rank. One count costs O(R + C), so time is O((R + C) log(W + 1)) for W integer values in the inclusive search range. Extra space is O(1).

## Heap merge

For sorted rows alone, build a heap from the first entry of each nonempty row. After k pops, the last popped value has the requested rank.

```python
from heapq import heapify, heappop, heappush


def kth_in_sorted_rows(rows, k):
    """k is one-indexed and within the total number of entries."""
    heap = [(row[0], r, 0) for r, row in enumerate(rows) if row]
    heapify(heap)
    for _ in range(k):
        value, r, c = heappop(heap)
        if c + 1 < len(rows[r]):
            heappush(heap, (rows[r][c + 1], r, c + 1))
    return value
```

This costs O(R + k log(R + 1)) time and O(R) space. Small k can favor the heap, and the staircase method requires sorted columns as well as sorted rows.

For an output that visits or reorders cells, use [matrix traversal and rotation]({{ '/dsa/sequences/matrix-boundaries/' | relative_url }}).
