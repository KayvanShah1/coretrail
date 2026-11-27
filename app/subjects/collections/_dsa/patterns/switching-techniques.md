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
| Longest valid window | Count exactly k distinct values | Difference of two at-most counts |
| Exact sum over positives | Negative values allowed | [Prefix totals and frequencies]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) |
| Shortest unweighted route | Need every tied shortest route | [BFS parents, then DFS]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}) |
| Earliest finishing intervals | Values differ and only k can be taken | [Compatibility search and DP]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}) |
| Repeated range sums | Updates must change a custom summary | [Segment tree]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}) |

## Exactly k by subtracting two monotone counts

For a fixed right edge, once the window has at most k distinct values, every suffix of that window also qualifies. Add its number of left endpoints. Exactly k is the count at most k minus the count at most k − 1.

```python
def exactly_k_distinct(values, k):
    def at_most(limit):
        if limit < 0:
            return 0
        counts = {}
        left = total = 0
        for right, value in enumerate(values):
            counts[value] = counts.get(value, 0) + 1
            while len(counts) > limit:
                removed = values[left]
                counts[removed] -= 1
                if counts[removed] == 0:
                    del counts[removed]
                left += 1
            total += right - left + 1
        return total

    return at_most(k) - at_most(k - 1)
```

`exactly_k_distinct([1, 2, 1, 2, 3], 2)` is 7. Both pointers advance at most n times per scan, giving expected O(n) time. Each map holds at most k + 1 distinct values at once for nonnegative k, bounded by O(n) space. For the longest subarray with each value appearing at most k times, shrink only when the incoming value exceeds its limit.
