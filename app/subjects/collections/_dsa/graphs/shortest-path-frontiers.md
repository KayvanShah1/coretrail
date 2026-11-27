---
title: "BFS, 0–1 BFS & Dijkstra"
description: "Pick a queue, deque, or heap from the edge weights, then trace the frontier."
chapter: graphs
order: 2
sequence: 402
level: "Core"
keywords: ["Dijkstra","0–1 BFS","zero one BFS","multi-source BFS","heap","weighted shortest path"]
interview_queries: ["when should I use BFS vs Dijkstra","how does 0-1 BFS work"]
---

## Order states by the quantity you minimize

| Edge costs | Frontier | Next state |
|---|---|---|
| Each step costs 1 | FIFO queue | Earliest discovered state |
| Each step costs 0 or 1 | Deque | Improvement by 0 goes to the front, by 1 to the back |
| Arbitrary nonnegative costs | Min-heap | Smallest tentative total cost |

Consider S → A with cost 1, S → B with cost 0, and B → A with cost 0. A one-hop route reaches A, but its minimum cost is 0 via B. A plain breadth-first search (BFS) can finalize hop count at discovery. The weighted versions relax distances whenever a cheaper arrival appears.

```python
from collections import deque
from heapq import heappop, heappush
from math import inf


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

The examples use numbered vertices. For arbitrary node objects with no defined ordering, insert a unique counter between the cost and object in heap entries. The 0–1 deque keeps pending live costs in the current layer or the next one. Dijkstra finalizes a vertex when it pops the smallest live cost because appending nonnegative edges cannot produce a smaller route later.

BFS takes O(V + E) time and O(V) auxiliary space. The deque version also takes O(V + E) time and may store repeated entries, giving O(V + E) worst-case space for this implementation. Heap Dijkstra takes O(V + E log(E + 1)) time and O(V + E) space with lazy entries. Count graph construction separately if the edges are generated first.

A heap that selects the next vertex by tentative cost is Dijkstra's frontier. A FIFO queue with a separate heap of candidate answers still expands in FIFO order. When a [stop budget]({{ '/dsa/graphs/expanded-state/' | relative_url }}) affects future moves, retain the budget in the state.
