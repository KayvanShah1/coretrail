---
title: "DSA coverage & practice sources"
description: "Find a CoreTrail lesson for each major interview topic and practical Python pattern."
chapter: "practice"
order: 4
sequence: 504
level: "Practice"
keywords: ["NeetCode 150","DataDriven Python","DSA topic coverage","coding interview roadmap"]
---

## General coding interview coverage

Use this as a cross-reference to the [NeetCode 150 topic list](https://neetcode.io/practice/practice/neetcode150). Each row points to a CoreTrail lesson or chapter with its own examples. Open the external list to choose further problems by topic.

| Topic | CoreTrail starting point | Variants to check |
|---|---|---|
| Arrays and hashing | [Sequences]({{ '/dsa/sequences/overview/' | relative_url }}) | Frequency keys, runs, prefix values and duplicate handling |
| Two pointers | [Sorted elimination]({{ '/dsa/sequences/two-pointers/' | relative_url }}) | Opposite ends, distinct triplets, merge ordered streams |
| Sliding window | [Fixed and variable windows]({{ '/dsa/sequences/sliding-windows/' | relative_url }}) | Fixed width, jump left, [exactly k distinct]({{ '/dsa/patterns/switching-techniques/' | relative_url }}) |
| Binary search | [Search]({{ '/dsa/search/overview/' | relative_url }}) | Boundaries, answer feasibility, unknown bounds and continuous precision |
| Linked lists | [Linked-list pointers]({{ '/dsa/linear-structures/linked-lists/' | relative_url }}) | Reverse, merge, cycle entry, reorder and [LRU cache]({{ '/dsa/linear-structures/lru-cache/' | relative_url }}) |
| Stacks | [Stacks and deques]({{ '/dsa/linear-structures/stacks-and-deques/' | relative_url }}) | Parsing, pending indices, window maxima |
| Trees | [Trees]({{ '/dsa/trees/overview/' | relative_url }}) | Traversal, diameter, ancestor constraints, rebuild a tree |
| Tries | [Prefix tries]({{ '/dsa/trees/construction-and-tries/' | relative_url }}) | Prefix lookups, wildcard paths, grid search |
| Backtracking | [Recursive search]({{ '/dsa/recursive-search/overview/' | relative_url }}) | Include/skip, swap and undo, per-level duplicate pruning |
| Heaps and priority queues | [Top k and running median]({{ '/dsa/linear-structures/heaps/' | relative_url }}) | Lazy invalidation, sorted merge, scheduling |
| Graphs | [Graph traversal]({{ '/dsa/graphs/overview/' | relative_url }}) | Components, multi-source BFS, coloring and topological order |
| Advanced graphs | [Union-find and MST]({{ '/dsa/graphs/union-find-and-mst/' | relative_url }}) | Dijkstra, bounded routes, negative weights and Eulerian routes |
| One-dimensional dynamic programming | [Rolling states]({{ '/dsa/dynamic-programming/state-and-rolling-storage/' | relative_url }}) | Take/skip, products, decode, stock and subsequence states |
| Two-dimensional dynamic programming | [Grid and sequence DP]({{ '/dsa/dynamic-programming/grid-and-sequence-dp/' | relative_url }}) | Prefix pairs, counting, knapsack, intervals and games |
| Greedy | [Reach and exchange proofs]({{ '/dsa/greedy-intervals/greedy-invariants/' | relative_url }}) | Farther reach, earliest finish, changed weights |
| Intervals | [Merge and insert]({{ '/dsa/greedy-intervals/merge-and-insert/' | relative_url }}) | Touching endpoints, active counts and room reuse |
| Bit manipulation | [Fixed-width bits]({{ '/dsa/math-bits-strings/bit-manipulation/' | relative_url }}) | XOR, masks, carries and least significant bits |
| Math and geometry | [Arithmetic and geometry]({{ '/dsa/math-bits-strings/number-theory-and-geometry/' | relative_url }}) | Divisors, fast powers, rotations and integer coordinates |

## Practical Python and advanced revision

The [DataDriven Python guide](https://datadriven.io/python-interview-questions) is a source for practical prompts. For this path, start with [keyed aggregation and snapshot differences]({{ '/dsa/python/keyed-records/' | relative_url }}), [nested input and parsing]({{ '/dsa/python/nested-and-streaming/' | relative_url }}), and [event ordering and sessions]({{ '/dsa/patterns/stream-and-event-patterns/' | relative_url }}). Review [heap invalidation]({{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}) and [overlapping workers]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}) when the output changes after each update.

For techniques beyond the core list, compare [selection and sorting]({{ '/dsa/sorting-selection/overview/' | relative_url }}), [dynamic range queries]({{ '/dsa/range-queries/overview/' | relative_url }}), and [string matching]({{ '/dsa/math-bits-strings/string-matching/' | relative_url }}). The [variant drill trail]({{ '/dsa/practice/variant-revision/' | relative_url }}) pairs familiar problems with follow-ups.

Use [Pattern Spotter]({{ '/dsa/practice/pattern-spotter/' | relative_url }}) to test recognition on original mixed prompts before opening a topic.
