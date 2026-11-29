---
title: "When to switch techniques"
description: "Choose the next template when signs, weights, or outputs change."
chapter: "patterns"
order: 1
sequence: 481
level: "Core"
keywords: ["exactly K distinct","at most K frequency","decision matrix","pattern variants"]
---

| Starting problem | Changed condition | Use |
|---|---|---|
| Longest valid window | Count exactly `k` distinct values | [Subtract 2 at-most counts]({{ '/dsa/sequences/sliding-windows/' | relative_url }}#exactly-k-distinct) |
| Exact sum over positives | Negative values allowed | [Prefix totals and frequencies]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) |
| Shortest unweighted route | Need every tied shortest route | [BFS parents, then DFS]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}) |
| Earliest finishing intervals | Values differ and only `k` can be taken | [Compatibility search and DP]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}) |
| Repeated range sums | Updates must change a custom summary | [Segment tree]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}) |
