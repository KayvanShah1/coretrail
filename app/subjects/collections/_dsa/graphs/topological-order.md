---
title: "Topological order & directed cycles"
description: "Remove ready vertices and detect a cycle from the unprocessed remainder."
chapter: graphs
order: 3
sequence: 403
level: "Core"
keywords: ["Kahn algorithm","Course Schedule","directed acyclic graph","cycle detection","eventual safe states"]
---

## Process vertices whose prerequisites are satisfied

Represent each dependency as prerequisite → dependent. Count incoming edges and enqueue every vertex whose count is zero. Removing a ready vertex reduces the remaining prerequisite count of each dependent.

```python
from collections import deque


def topological_order(graph):
    indegree = [0] * len(graph)
    for neighbors in graph:
        for neighbor in neighbors:
            indegree[neighbor] += 1
    ready = deque(node for node, count in enumerate(indegree) if count == 0)
    order = []
    while ready:
        node = ready.popleft()
        order.append(node)
        for neighbor in graph[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                ready.append(neighbor)
    return order if len(order) == len(graph) else None
```

For `[[2], [2], []]`, the result is `[0, 1, 2]`. Swapping the two independent prerequisites also gives a valid order. A cycle leaves vertices with unresolved prerequisites, so `[[1], [0]]` returns `None`. If the smallest numbered ready vertex is required every time, replace the queue with a heap.

Kahn's algorithm visits each vertex and edge in O(V + E) time, with O(V) extra space. For a DFS cycle check, mark each vertex as unseen, active, or finished. An edge to an active ancestor exposes a directed cycle. For eventual safe states, reverse the graph and start Kahn's traversal at vertices with zero original outdegree.
