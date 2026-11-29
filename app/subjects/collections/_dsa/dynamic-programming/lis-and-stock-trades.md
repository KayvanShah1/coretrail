---
title: "Longest increasing subsequence"
description: "Keep the smallest last value for each subsequence length."
chapter: "dynamic-programming"
order: 4
sequence: 444
level: "Core"
keywords: ["Longest Increasing Subsequence","LIS tails"]
---

## Binary-search the smallest tail

For longest increasing subsequence (LIS), keep the smallest tail for each length. A smaller tail leaves at least as many ways to extend that length. Replace the first tail at least as large as the new value.

```python
def lis_length(values):
    tails = []
    for value in values:
        lo, hi = 0, len(tails)
        while lo < hi:
            mid = (lo + hi) // 2
            if tails[mid] < value:
                lo = mid + 1
            else:
                hi = mid
        if lo == len(tails):
            tails.append(value)
        else:
            tails[lo] = value
    return len(tails)
```

On `[10, 1, 2, 3, 4]`, the answer is 4. A single greedy subsequence can get stuck at 10. Time is O(n log(n + 1)) and space O(n). Use upper bound for the nondecreasing variant. For reconstruction, keep the index for each tail and the predecessor of each chosen index. The O(n²) baseline stores the longest length ending at each index.

For a score that must also return the chosen buy and sell indices, see [stock trade reconstruction]({{ '/dsa/dynamic-programming/stock-trade-reconstruction/' | relative_url }}).
