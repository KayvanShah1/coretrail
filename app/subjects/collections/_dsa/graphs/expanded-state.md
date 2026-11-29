---
title: "Shortest paths with an edge limit"
description: "Preserve arrivals that have different remaining move budgets."
chapter: graphs
order: 5
sequence: 405
level: "Intermediate"
keywords: ["Cheapest Flights Within K Stops","expanded state","layered Bellman–Ford","stop-limited shortest path"]
interview_queries: ["why does Dijkstra fail with a stop limit"]
---

**`k` stops means `k + 1` edges.** With a 2-edge limit, `S → A → X` costs 2 but uses the entire budget. `S → X` costs 5 and can still take the `X → T` edge for 1. The cheapest valid route costs 6.

## Layered Bellman–Ford

Start each pass with a copy and read every starting cost from the previous layer. An update can use only 1 new edge.

```python
from math import inf


def cheapest_with_edge_limit(n, edges, source, target, limit):
    """Return the cheapest route using at most limit edges, or None."""
    cost = [inf] * n
    cost[source] = 0
    for _ in range(limit):
        updated = cost.copy()
        for start, end, fare in edges:
            updated[end] = min(updated[end], cost[start] + fare)
        cost = updated
    return None if cost[target] == inf else cost[target]
```

Copying the distances forward also keeps routes that used fewer edges. **Time** `O(V + L(V + E))` for `L` allowed edges. **Auxiliary space** `O(V)`.

## Heap search with an expanded state

Use nonnegative fares and key the distance by `(node, edges_used)`. The first live target popped is the cheapest feasible arrival.

```python
from heapq import heappop, heappush
from math import inf


def cheapest_with_edge_limit_heap(graph, source, target, limit):
    """graph uses numbered vertices and nonnegative edge costs."""
    distance = {(source, 0): 0}
    heap = [(0, source, 0)]
    while heap:
        cost, node, used = heappop(heap)
        if cost != distance[node, used]:
            continue
        if node == target:
            return cost
        if used == limit:
            continue
        for neighbor, fare in graph[node]:
            state = (neighbor, used + 1)
            candidate = cost + fare
            if candidate < distance.get(state, inf):
                distance[state] = candidate
                heappush(heap, (candidate, *state))
    return None
```

The expanded graph has up to `(L + 1)V` states and `LE` transitions. Apply the [Dijkstra bounds]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}) to those counts. The same modeling question applies to keys, parity, or cooldown. If two arrivals give different possible futures, their states need to retain that difference.
