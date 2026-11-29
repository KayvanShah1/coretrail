---
title: "BFS parents & DFS path recovery"
description: "Track same-layer parents and enumerate every shortest route."
chapter: graphs
order: 4
sequence: 404
level: "Intermediate"
keywords: ["BFS then DFS","shortest path parent DAG","Word Ladder II","all shortest paths","path reconstruction"]
mermaid: true
---

To return every shortest path in an unweighted graph, use breadth-first search (BFS) to save parents at distance `d - 1`, then walk those links backward with depth-first search (DFS).

{% capture diagram_code %}
flowchart LR
accTitle: Shortest path parents
S["0 (distance 0)"] --> A["1 (distance 1)"] & B["2 (distance 1)"]
A & B --> T["3 (distance 2)"]
{% endcapture %}
{% capture diagram_fallback %}
Vertices 1 and 2 are both at distance 1 and each has an edge to vertex 3. The 2 shortest paths are 0 → 1 → 3 and 0 → 2 → 3.
{% endcapture %}
{% include diagram.html title="Both parents reach the target in 2 moves" code=diagram_code fallback=diagram_fallback caption=true %}

Stopping when you discover `3` misses its second parent. Stop when `3` leaves the queue, after the previous layer finishes.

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

`all_shortest_paths([[1, 2], [3], [3], []], 0, 3)` returns `[[0, 1, 3], [0, 2, 3]]`. The example assumes no duplicate adjacency entries.

**Time** `O(V + E)` for BFS. Enumeration adds O(PD) for P shortest paths whose length is at most D vertices. Parent lists and the active recursion use O(V + E) extra space, excluding returned paths. For Word Ladder II, also account for the work of generating word neighbors.
