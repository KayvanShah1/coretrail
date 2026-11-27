---
title: "DFS, BFS & connected components"
description: "Explore reachability and choose when to mark discovered states."
chapter: graphs
order: 1
sequence: 401
level: "Core"
keywords: ["depth-first search","breadth-first search","connected components","number of islands","graph adjacency list"]
---

Depth-first search (DFS) expands the most recent pending state. Breadth-first search (BFS) expands the oldest, so it visits by hop count when edges represent one move. Both can answer reachability. Use an undirected adjacency list for connected components.

```python
def connected_components(graph):
    visited = set()
    components = []
    for start in range(len(graph)):
        if start in visited:
            continue
        group = []
        stack = [start]
        visited.add(start)
        while stack:
            node = stack.pop()
            group.append(node)
            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    stack.append(neighbor)
        components.append(group)
    return components
```

On `[[1], [0], [3], [2], []]`, this returns `[[0, 1], [2, 3], [4]]`. Mark at insertion so a shared neighbor enters the stack once. Using a `deque` with `popleft()` changes the expansion order to BFS. With adjacency lists, time is O(V + E) and auxiliary space is O(V), excluding the supplied graph and output. A recursive DFS can also take O(V) stack depth.

A rectangular grid can generate neighbors on demand using direction deltas. An R × C grid with up to four moves per cell has O(RC) vertices and edges. A directed graph needs a directed reachability or strongly connected component contract before grouping vertices.

Once the output is a distance or cost, choose a [shortest-path frontier]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}).
