---
title: "Grid & sequence DP"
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


def distinct_subsequence_count(source, target):
    ways = [1] + [0] * len(target)
    for char in source:
        for j in range(len(target), 0, -1):
            if char == target[j - 1]:
                ways[j] += ways[j - 1]
    return ways[-1]
```

`lcs_length("abcde", "ace")` is 3. `distinct_subsequence_count("rabbbit", "rabbit")` is 3. In the counting problem, skipping preserves the old count and taking uses the previous source prefix. Descending j prevents one source character from taking two target positions. Time is O(mn + m + n). Extra space is O(min(m, n) + 1) for LCS and O(target length + 1) for counting. To return an actual LCS, retain reconstruction information, commonly the full table.
