---
title: "BFS parents & DFS path recovery"
description: "Track same-layer parents and enumerate every shortest route."
chapter: graphs
order: 4
sequence: 404
level: "Intermediate"
keywords: ["BFS then DFS","shortest path parent DAG","Word Ladder II","all shortest paths","path reconstruction"]
---

A single predecessor recovers one path. To recover every shortest path in an unweighted graph, keep all predecessors at exactly one less than the vertex's shortest distance. Then walk those links backward with depth-first search (DFS).

```python
from collections import defaultdict, deque


def all_shortest_paths(graph, start, target):
    distance = {start: 0}
    parents = defaultdict(list)
    queue = deque([start])
    while queue:
        node = queue.popleft()
        if node == target:
            break
        step = distance[node] + 1
        for neighbor in graph[node]:
            if neighbor not in distance:
                distance[neighbor] = step
                queue.append(neighbor)
            if distance[neighbor] == step:
                parents[neighbor].append(node)
    if target not in distance:
        return []

    paths = []
    reverse_path = [target]

    def visit(node):
        if node == start:
            paths.append(reverse_path[::-1])
            return
        for parent in parents[node]:
            reverse_path.append(parent)
            visit(parent)
            reverse_path.pop()

    visit(target)
    return paths
```

With edges 0 → 1, 0 → 2, 1 → 3, and 2 → 3, the result includes `[0, 1, 3]` and `[0, 2, 3]`. Stopping at the first discovery of 3 would miss its second parent. When 3 leaves the queue, the entire preceding layer has already run. The example assumes no repeated adjacency entries for the same edge.

Breadth-first search (BFS) costs O(V + E) time. Enumeration adds O(PD) for P shortest paths whose length is at most D vertices. Parent lists and the active recursion use O(V + E) extra space, excluding returned paths. For Word Ladder II, also account for the work of generating word neighbors.
