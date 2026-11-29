---
title: "Choose the right technique"
description: "Translate problem wording into algorithms and identify the assumption to prove."
chapter: practice
order: 2
sequence: 502
level: "Core"
keywords: ["DSA pattern map","algorithm decision reference"]
interview_queries: ["how do I recognize an algorithm pattern"]
---

Match the clue to a technique. Check the condition before you pick the template.

## Arrays, strings, and search

| Clue | Technique | What to check |
|---|---|---|
| 2 values add to a target | [Complement lookup]({{ '/dsa/foundations/problem-contracts/' | relative_url }}) | Original indices or values? One pair or all pairs? |
| Duplicates, counts by key, or consecutive repeats | [Hashing and runs]({{ '/dsa/sequences/hashing-and-runs/' | relative_url }}) | Membership, global count, or count within a run? |
| Sorted pairs, unique triplets, or sorted streams | [Two pointers]({{ '/dsa/sequences/two-pointers/' | relative_url }}) or [merge]({{ '/dsa/sorting-selection/merge-and-inversions/' | relative_url }}) | Does a pointer move rule out only impossible choices? |
| Longest or shortest valid contiguous block | [Sliding window]({{ '/dsa/sequences/sliding-windows/' | relative_url }}) | Can moving a boundary restore validity? For shortest cover, shrink while valid. |
| Count subarrays with an exact sum, including negatives | [Prefix frequencies]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) | Seed the empty prefix. Count matches before recording the current prefix. |
| First qualifying position in sorted data | [Boundary search]({{ '/dsa/search/boundaries/' | relative_url }}) | Does equality pass? Is the predicate monotone? |
| Smallest feasible rate, capacity, or budget | [Binary search on the answer]({{ '/dsa/search/answer-space/' | relative_url }}) | Which way stays feasible? How much work is each check? |
| Unknown upper bound or real tolerance | [Bracketing and bisection]({{ '/dsa/search/unknown-bounds-and-precision/' | relative_url }}) | Does a solution exist within a cap? Is the domain integer or real? |
| Lowest real height that balances area | [Bisection or an edge sweep]({{ '/dsa/search/equal-area-cut/' | relative_url }}) | Can equality span a range? Return its left edge. |
| Kth value in a sorted matrix | [Staircase rank count]({{ '/dsa/search/sorted-matrix-selection/' | relative_url }}) | Do duplicate values occupy separate ranks? |
| Paired copies cancel | [Bitwise XOR]({{ '/dsa/math-bits-strings/bit-manipulation/' | relative_url }}) | Do ordinary values appear an even number of times? |

## Graphs, trees, and backtracking

| Clue | Technique | What to check |
|---|---|---|
| Fewest moves or lowest weighted cost | [Breadth-first search (BFS), deque, or min-heap]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}) | Are edge costs equal, 0/1, or general nonnegative? |
| Every shortest route | [BFS parents, then depth-first search (DFS)]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}) | Keep every predecessor in the previous layer. |
| Cheapest trip with at most `k` stops | [Edge-count layers]({{ '/dsa/graphs/expanded-state/' | relative_url }}) | Keep arrivals with different edge budgets. `k` stops allows `k + 1` edges. |
| Complete prerequisites first | [Topological order]({{ '/dsa/graphs/topological-order/' | relative_url }}) | Which way do edges point? Which prerequisites remain if the queue empties? |
| Repeatedly join components | [Union-find]({{ '/dsa/graphs/union-find-and-mst/' | relative_url }}) | Are edges only being added? |
| Walk a hierarchy or combine child results | [Tree depth-first search]({{ '/dsa/trees/subtree-state-and-bst/' | relative_url }}) | Which value does the parent need from each child? |
| Many words share vocabulary prefixes | [Trie + suffix dynamic programming]({{ '/dsa/trees/element-symbol-segmentation/' | relative_url }}) | Save a terminal match even when it can extend into a longer token. |
| Return every valid construction | [Backtracking]({{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}) | What changes along the path? How much output must you emit? |

## Structures, intervals, and dynamic programming

| Clue | Technique | What to check |
|---|---|---|
| Next greater or smaller element | [Monotonic stack]({{ '/dsa/linear-structures/stacks-and-deques/' | relative_url }}) | Do ties settle a pending index? |
| Rewire neighboring links | [Linked-list pointers]({{ '/dsa/linear-structures/linked-lists/' | relative_url }}) | Which next node or predecessor must survive? |
| A hit changes which item is oldest | [Least recently used (LRU) cache]({{ '/dsa/linear-structures/lru-cache/' | relative_url }}) | Do reads, writes, or both refresh order? |
| Keep finding the best item as priorities change | [Heap with lazy deletion]({{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}) | How do you recognize stale entries? |
| Count active jobs or overlapping pairs | [Sweep line]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}) or [active heap]({{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }}) | Peak or total pairs? Do touching endpoints overlap? |
| Remove excluded time ranges | [Two-pointer interval subtraction]({{ '/dsa/greedy-intervals/interval-subtraction/' | relative_url }}) | Can one cut span several base ranges? |
| Select compatible intervals of equal value | [Earliest finish]({{ '/dsa/greedy-intervals/greedy-invariants/' | relative_url }}) | Can exchanging the first pick preserve the rest? If values differ, check weighted scheduling. |
| Take or skip with reusable or single-use items | [Knapsack loop order]({{ '/dsa/dynamic-programming/knapsack-and-coin-change/' | relative_url }}) | What can be reused? Which previous states may this update read? |
| Range queries and updates interleave | [Fenwick tree or segment tree]({{ '/dsa/range-queries/overview/' | relative_url }}) | Does a prefix answer the query, or do you need an ordered merge? |
| An update can change a run across adjacent segments | [Segment tree with a custom merge]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}) | What tells you whether the left suffix joins the right prefix? |

Try [Pattern Spotter]({{ '/dsa/practice/pattern-spotter/' | relative_url }}) or the [30-minute drills]({{ '/dsa/practice/revision-drills/' | relative_url }}). Check costs in the [Big-O tables]({{ '/dsa/foundations/complexity/' | relative_url }}) and find related topics in the [coverage map]({{ '/dsa/practice/coverage-map/' | relative_url }}).
