---
title: "BFS, 0–1 BFS & Dijkstra"
description: "Pick a queue, deque, or heap from the edge weights, then trace the frontier."
chapter: graphs
order: 2
sequence: 402
level: "Core"
keywords: ["Dijkstra","0–1 BFS","zero one BFS","multi-source BFS","heap","weighted shortest path"]
interview_queries: ["when should I use BFS vs Dijkstra","how does 0-1 BFS work"]
mermaid: true
---

Use breadth-first search (BFS) when every edge costs the same. For weighted paths, choose a frontier by the edge costs.

| Edge costs | Frontier | What goes next |
|---|---|---|
| 1 per move | First-in, first-out (FIFO) queue | First discovered node |
| 0 or 1 | Deque | Cost 0 to the front, cost 1 to the back |
| Nonnegative | Min-heap (Dijkstra) | Smallest live total cost |

{% capture diagram_code %}
flowchart LR
accTitle: Weighted detour
S["S (0)"] -->|1| A["A (1)"]
S -->|0| B["B (2)"]
B -->|0| A
{% endcapture %}
{% capture diagram_fallback %}
The direct edge from S to A costs 1. S to B and B to A cost 0 each. The cheapest path to A takes 2 edges and costs 0.
{% endcapture %}
{% include diagram.html title="The cheapest route can take more edges" code=diagram_code fallback=diagram_fallback caption=true %}

## Breadth-first search for fewest moves

Mark a node when it enters the queue. Its first distance is final. Seed every source at distance `0` for multi-source search.

```python
from collections import deque


def bfs_distances(graph, sources):
    distance = {node: 0 for node in sources}
    queue = deque(distance)
    while queue:
        node = queue.popleft()
        for neighbor in graph[node]:
            if neighbor not in distance:
                distance[neighbor] = distance[node] + 1
                queue.append(neighbor)
    return distance
```

`bfs_distances([[1, 2], [], [1]], [0])` returns `{0: 0, 1: 1, 2: 1}` when each edge costs 1. **Time** `O(V + E)`. **Auxiliary space** `O(V)`.

## 0–1 BFS with a deque

A cheaper arrival can replace an earlier distance. The deque keeps live costs in the current or next layer.

```python
from collections import deque
from math import inf


def zero_one_distances(graph, start):
    distance = [inf] * len(graph)
    distance[start] = 0
    queue = deque([(0, start)])
    while queue:
        cost, node = queue.popleft()
        if cost != distance[node]:
            continue
        for neighbor, weight in graph[node]:
            candidate = cost + weight
            if candidate < distance[neighbor]:
                distance[neighbor] = candidate
                if weight == 0:
                    queue.appendleft((candidate, neighbor))
                else:
                    queue.append((candidate, neighbor))
    return distance
```

`zero_one_distances([[(1, 1), (2, 0)], [], [(1, 0)]], 0)` returns `[0, 0, 0]`. Each adjacency entry is `(neighbor, weight)`. **Time** `O(V + E)`. **Auxiliary space** `O(V + E)` for this version with stale entries.

## Dijkstra with a min-heap

Use nonnegative weights. The smallest live heap pop finalizes the distance. Skip old entries after improving a node's cost.

```python
from heapq import heappop, heappush
from math import inf


def dijkstra(graph, start):
    distance = [inf] * len(graph)
    distance[start] = 0
    heap = [(0, start)]
    while heap:
        cost, node = heappop(heap)
        if cost != distance[node]:
            continue
        for neighbor, weight in graph[node]:
            candidate = cost + weight
            if candidate < distance[neighbor]:
                distance[neighbor] = candidate
                heappush(heap, (candidate, neighbor))
    return distance
```

`dijkstra([[(1, 5), (2, 1)], [], [(1, 1)]], 0)` returns `[0, 2, 1]` on the same graph with weights `5, 1, 1`. **Time** `O(V + E log(E + 1))`. **Auxiliary space** `O(V + E)` for lazy heap entries.

For arbitrary node objects, use a keyed distance map and put a unique counter before the node in the heap entry to break ties. Count adjacency construction separately if you build it first.

A heap used only to rank answers leaves a FIFO traversal in FIFO order. If a [stop budget]({{ '/dsa/graphs/expanded-state/' | relative_url }}) changes which edges an arrival can still use, add it to the state.
