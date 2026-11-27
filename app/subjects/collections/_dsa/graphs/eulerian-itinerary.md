---
title: "Eulerian itinerary & lexical heaps"
description: "Use each edge once and place an airport after using its outgoing edges."
chapter: "graphs"
order: 9
sequence: 409
level: "Core"
keywords: ["Reconstruct Itinerary","Hierholzer","Eulerian path","lexicographic DFS heap"]
---

An Eulerian route consumes each ticket once. A vertex can appear many times. Use a min-heap per departure airport and append an airport when its outgoing tickets run out. Reverse the resulting postorder to obtain the itinerary.

```python
from collections import defaultdict
from heapq import heapify, heappop


def lexical_itinerary(tickets, start):
    """A complete itinerary from start is guaranteed."""
    outgoing = defaultdict(list)
    for source, target in tickets:
        outgoing[source].append(target)
    for neighbors in outgoing.values():
        heapify(neighbors)

    stack, reversed_route = [start], []
    while stack:
        node = stack[-1]
        if outgoing[node]:
            stack.append(heappop(outgoing[node]))
        else:
            reversed_route.append(stack.pop())
    return reversed_route[::-1]
```

With JFK → KUL, JFK → NRT, and NRT → JFK, the route is JFK → NRT → JFK → KUL. KUL sorts first, but must appear at the end. Consuming an edge and committing a vertex to the final route are two distinct events. Parallel tickets must remain separate heap entries.

Hierholzer's algorithm uses O(V + E) space. Heapifying takes O(E); pops cost O(Σ d log(d + 1)) over outgoing degrees d, bounded by O(E log(E + 1)). For a requirement to find **all shortest routes**, use [BFS parent layers and DFS reconstruction]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}).
