---
title: "Grid frontiers & bipartite coloring"
description: "Start from multiple sources and keep traversal state per vertex."
chapter: "graphs"
order: 6
sequence: 406
level: "Core"
keywords: ["bipartite graph","Rotting Oranges","multi-source BFS","bidirectional BFS","Clone Graph"]
---

Seed all origins at depth 0 when each cell needs the distance to its nearest origin. For a grid, flatten (row, column) to an index or generate neighbors directly. The time and space on an `R × C` grid with up to 4 neighbors per cell are O(RC). Rotting Oranges uses this pattern with the initially rotten cells as sources and tests whether every fresh cell was reached.

For a two-coloring problem, BFS propagates the opposite color across every edge. Restart from every unseen component so an odd cycle outside the first component still fails.

```python
from collections import deque


def is_bipartite(graph):
    color = [-1] * len(graph)
    for start in range(len(graph)):
        if color[start] != -1:
            continue
        color[start] = 0
        queue = deque([start])
        while queue:
            node = queue.popleft()
            for neighbor in graph[node]:
                if color[neighbor] == -1:
                    color[neighbor] = 1 - color[node]
                    queue.append(neighbor)
                elif color[neighbor] == color[node]:
                    return False
    return True
```

A triangle fails. A graph with only a single undirected edge and isolated vertices passes. Time is O(V + E) and auxiliary space O(V). For cloning a graph, replace the color array with a map from original node to clone. Insert the clone when discovered before traversing its neighbors, so cycles reuse an existing clone.

Bidirectional breadth-first search (BFS) grows complete layers from source and target, often expanding the smaller frontier. Reverse edges on the target side of a directed graph. Branching factor b and distance d can make two searches of about d/2 levels much cheaper than one of d levels. The explicit graph's worst-case time remains O(V + E).
