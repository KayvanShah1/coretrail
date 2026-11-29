---
title: "Mutable priorities & lazy deletion"
description: "Use a current-state map to invalidate older heap entries."
chapter: "linear-structures"
order: 5
sequence: 325
level: "Core"
keywords: ["stock update","mutable priority queue","stale heap entry","lazy deletion"]
---

After each inventory update, report the highest current quantity. A quantity of 0 removes the item. Heap entries carry versions so an item removed and restored at the same quantity has a new identity.

```python
from heapq import heappop, heappush


def stock_maxima(updates):
    current, heap, answer = {}, [], []
    for version, (item, quantity) in enumerate(updates):
        if quantity > 0:
            current[item] = (quantity, version)
            heappush(heap, (-quantity, version, item))
        else:
            current.pop(item, None)

        while heap:
            neg_quantity, entry_version, entry_item = heap[0]
            if current.get(entry_item) == (-neg_quantity, entry_version):
                break
            heappop(heap)
        answer.append(-heap[0][0] if heap else 0)
    return answer
```

`[("a", 7), ("b", 4), ("a", 3), ("b", 0)]` gives `[7, 7, 4, 3]`. Pushes and eventual pops are each bounded by the number of updates, so Q updates cost O(Q log(Q + 1)) total time. Stale entries below the root can remain for many updates, so storage is O(Q) in the worst case. Long-running services can rebuild when the heap grows far larger than the live map. The same stale-entry check appears in [Dijkstra]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}).
