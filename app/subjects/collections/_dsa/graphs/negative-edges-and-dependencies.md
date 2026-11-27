---
title: "Negative edges & dependency graphs"
description: "Use Bellman–Ford and derive topological constraints from ordered evidence."
chapter: "graphs"
order: 8
sequence: 408
level: "Core"
keywords: ["Bellman Ford","negative cycle","Alien Dictionary","Eventual Safe States","DAG shortest path"]
---

## Relax by edge count

Bellman–Ford can handle negative weights. Any shortest route without a reachable improving cycle can use at most V − 1 edges. A further relaxation that improves a reachable distance exposes a negative cycle. The copy per round below uses the same edge-budget invariant as [bounded flights]({{ '/dsa/graphs/expanded-state/' | relative_url }}).

```python
from math import inf


def bellman_ford(n, edges, start):
    """Directed edges are (u, v, weight). Raise for a reachable negative cycle."""
    distance = [inf] * n
    distance[start] = 0
    for _ in range(n - 1):
        updated = distance.copy()
        for u, v, weight in edges:
            updated[v] = min(updated[v], distance[u] + weight)
        if updated == distance:
            break
        distance = updated
    for u, v, weight in edges:
        if distance[u] + weight < distance[v]:
            raise ValueError("reachable negative cycle")
    return distance
```

Edges `[(0, 1, 3), (1, 2, -2), (0, 2, 4)]` produce `[0, 3, 1]`. This layered version takes O(V(V + E)) time and O(V) auxiliary space. In-place Bellman–Ford avoids copying V entries per loop and has O(VE + V) time. On a directed acyclic graph, relax once in topological order for O(V + E) time even with negative edges.

## Build the right dependency graph

In **Alien Dictionary**, only the first unequal position of each adjacent pair supplies an ordering edge. A longer word before its exact prefix invalidates the input. Deduplicate edges before incrementing indegree, then use [Kahn or three-state DFS]({{ '/dsa/graphs/topological-order/' | relative_url }}). An **eventual safe states** check can traverse the reverse graph from original terminal vertices, decreasing remaining outdegrees. DFS with active and finished states answers the same question by detecting a path to a cycle.
