---
title: "Graphs & grids"
description: "Traverse dependencies and choose a frontier from edge costs."
chapter: graphs
order: 0
sequence: 400
level: "Chapter overview"
nav_title: "Overview"
---

Model vertices as the states whose future behavior you need to describe. A vertex can be a city, a grid cell, or a pair such as (city, edges used). Define what one edge represents before selecting the traversal.

| Question | Technique |
|---|---|
| Which states are reachable? | Depth-first search (DFS) or breadth-first search (BFS) |
| What is the fewest number of moves? | Queue BFS |
| What is the minimum total cost? | Deque for 0/1 weights, heap for nonnegative weights |
| Which order satisfies all prerequisites? | Topological sort |
| What are all shortest routes? | BFS parents, then DFS reconstruction |
| Does an arrival's remaining budget affect later moves? | Expand the state or use edge-count layers |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/graphs/traversal-and-components/' | relative_url }}">DFS, BFS &amp; connected components</a><span>Choose what to mark, and when to mark it.</span></li>
<li><a href="{{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}">BFS, 0–1 BFS &amp; Dijkstra</a><span>Pick a frontier whose ordering matches the cost model.</span></li>
<li><a href="{{ '/dsa/graphs/topological-order/' | relative_url }}">Topological order &amp; directed cycles</a><span>Use prerequisite counts to build an order or detect a cycle.</span></li>
<li><a href="{{ '/dsa/graphs/all-shortest-paths/' | relative_url }}">BFS parents &amp; DFS path recovery</a><span>Keep every predecessor from the preceding shortest layer.</span></li>
<li><a href="{{ '/dsa/graphs/expanded-state/' | relative_url }}">Shortest paths with an edge limit</a><span>Track remaining options alongside arrival cost.</span></li>
<li><a href="{{ '/dsa/graphs/grid-frontiers-and-coloring/' | relative_url }}">Grid frontiers &amp; bipartite coloring</a><span>Seed multiple origins and keep color state per vertex.</span></li>
<li><a href="{{ '/dsa/graphs/union-find-and-mst/' | relative_url }}">Union-find &amp; minimum spanning trees</a><span>Join components and choose edges by the cut they cross.</span></li>
<li><a href="{{ '/dsa/graphs/negative-edges-and-dependencies/' | relative_url }}">Negative edges &amp; dependency graphs</a><span>Use Bellman–Ford and derive ordering edges from adjacent evidence.</span></li>
<li><a href="{{ '/dsa/graphs/eulerian-itinerary/' | relative_url }}">Eulerian itinerary &amp; lexical heaps</a><span>Consume all tickets and commit airports in reverse postorder.</span></li>
</ul>
