---
title: "Grid & sequence dynamic programming"
description: "Compare prefix states and retain the previous diagonal when rolling storage."
chapter: "dynamic-programming"
order: 3
sequence: 443
level: "Core"
keywords: ["2D DP","LCS","Distinct Subsequences","Edit Distance","Unique Paths"]
---

| Problem | A state can mean | Incoming choices |
|---|---|---|
| Grid path | Best result reaching cell (r, c) | From above and left |
| Longest common subsequence | Best length using the first i and j characters | Drop from either prefix, or match diagonally |
| Edit distance | Fewest edits between two prefixes | Insert, delete, replace, or match |
| Distinct subsequences | Number of ways the source prefix forms a target prefix | Skip current source, or use it if it matches |

## Longest common subsequence

For longest common subsequence (LCS), `dp[j]` holds the best length for the processed prefix and `j` characters of the shorter string. Save the old entry before overwriting it. It becomes the previous diagonal for the next column.

```python
def lcs_length(first, second):
    if len(second) > len(first):
        first, second = second, first
    dp = [0] * (len(second) + 1)
    for char in first:
        diagonal = 0
        for j, other in enumerate(second, 1):
            above = dp[j]
            if char == other:
                dp[j] = diagonal + 1
            else:
                dp[j] = max(above, dp[j - 1])
            diagonal = above
    return dp[-1]
```

`lcs_length("abcde", "ace")` returns `3`. **Time** `O(mn + m + n)` for lengths `m` and `n`. **Auxiliary space** `O(min(m, n) + 1)`. To return the subsequence itself, retain reconstruction information, commonly the full table.

## Distinct subsequences

Count the ways to form each target prefix. Read `ways[j - 1]` from the previous source prefix by scanning backward. Scanning forward can use the same source character twice.

```python
def distinct_subsequence_count(source, target):
    ways = [1] + [0] * len(target)
    for char in source:
        for j in range(len(target), 0, -1):
            if char == target[j - 1]:
                ways[j] += ways[j - 1]
    return ways[-1]
```

`distinct_subsequence_count("rabbbit", "rabbit")` returns `3`. **Time** `O(mn + m + n)` for source length `m` and target length `n`. **Auxiliary space** `O(n + 1)`.
