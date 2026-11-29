---
title: "Choose the right technique"
description: "Translate problem wording into algorithms and identify the assumption to prove."
chapter: practice
order: 1
sequence: 501
level: "Core"
keywords: ["DSA pattern map","algorithm decision reference"]
interview_queries: ["how do I recognize an algorithm pattern"]
---

A problem's vocabulary suggests candidates. Its constraints determine whether those candidates work. Identify the condition in the middle column before writing the template.

| Prompt signal | What to check | Worked lesson |
|---|---|---|
| “Two values add to…” | Return original indices? More than one answer? | [Complement lookup]({{ '/dsa/foundations/problem-contracts/' | relative_url }}) |
| “Consecutive equal values” | Are counts local to a run? | [Hashing and runs]({{ '/dsa/sequences/hashing-and-runs/' | relative_url }}) |
| “Unique triplets in sorted order” | Which move discards only impossible pairs? | [Sorted two pointers]({{ '/dsa/sequences/two-pointers/' | relative_url }}) |
| “Longest contiguous block with…” | Can shrinking restore validity? | [Sliding windows]({{ '/dsa/sequences/sliding-windows/' | relative_url }}) |
| “Count subarrays with exact total” | Can values be negative? Does the empty prefix count as a boundary? | [Prefix frequencies]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) |
| “First value that meets a threshold” | Does success stay true as the value increases? | [Boundary search]({{ '/dsa/search/boundaries/' | relative_url }}) |
| “Smallest rate that meets a deadline” | Which direction preserves feasibility, and how much does a check cost? | [Search on the answer]({{ '/dsa/search/answer-space/' | relative_url }}) |
| “No known upper bound” or “within a tolerance” | Can you find a bracket? Is the answer integer or real? | [Unknown bounds and precision]({{ '/dsa/search/unknown-bounds-and-precision/' | relative_url }}) |
| “Kth value in sorted rows and columns” | Do duplicate values occupy ranks? | [Staircase rank count]({{ '/dsa/search/sorted-matrix-selection/' | relative_url }}) |
| “Fewest moves” or “lowest cost” | Are costs unit, 0/1, or general nonnegative? | [Queue, deque, and heap frontiers]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}) |
| “Every shortest route” | Which equal-distance predecessors should survive? | [BFS parents and DFS recovery]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}) |
| “Cheapest with at most K stops” | Does using an additional edge affect the choices still allowed? | [Edge-count layers]({{ '/dsa/graphs/expanded-state/' | relative_url }}) |
| “Complete prerequisites first” | What makes a state ready, and what does a remainder mean? | [Topological order]({{ '/dsa/graphs/topological-order/' | relative_url }}) |
| “Key access changes which item is oldest” | Does a hit refresh its position? | [LRU cache]({{ '/dsa/linear-structures/lru-cache/' | relative_url }}) |
| “Track the best result as priorities change” | How do stale entries differ from the current record? | [Lazy heaps]({{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}) |
| “Choose reusable items, or each item at most once” | Which loop direction makes the update safe? | [Knapsack loop order]({{ '/dsa/dynamic-programming/knapsack-and-coin-change/' | relative_url }}) |
| “How many costs are live at the same time?” | Do intervals ending and starting together overlap? | [Sweep line]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}) |
| “Each update can change an answer across two spans” | What summary can describe a run that crosses the split? | [Segment tree]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}) |

Open the [full topic map]({{ '/dsa/practice/coverage-map/' | relative_url }}) for a starting point across the handbook. Try the [revision drills]({{ '/dsa/practice/revision-drills/' | relative_url }}) with this table closed.

Use [Pattern Spotter]({{ '/dsa/practice/pattern-spotter/' | relative_url }}) to choose the technique before revealing the answer.
