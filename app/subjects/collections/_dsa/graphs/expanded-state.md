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

## Keep arrivals with different future options

A route to X may cost 2 after using two edges. A direct route may cost 5 after one edge. With a limit of two edges and one last edge from X to the target costing 1, only the direct arrival can finish. The answer is 6.

With nonnegative fares, heap search can use `(node, edges_used)` as the state. A distance table keyed by node alone loses needed information. Another option is to compute the best cost with each allowed edge count in turn.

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

Each pass reads the previous layer, so an update cannot consume two edges in one pass. Copying it forward also preserves routes that use fewer edges. For K intermediate stops, allow K + 1 edges.

For L layers, the loop costs O(L(V + E)) after O(V) setup and uses O(V) extra space. ## Heap search with an expanded state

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

The first live target pop is the cheapest feasible arrival because the heap expands by total cost. The expanded graph has up to (L + 1)V states and LE transitions. Apply the [Dijkstra bounds]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}) to those counts. The same modeling question applies to keys, parity, or cooldown. If two arrivals give different possible futures, their states need to retain that difference.
