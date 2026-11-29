---
title: "Next permutation"
description: "Find the next lexicographic order with an in-place suffix reversal."
chapter: "sequences"
order: 6
sequence: 206
level: "Core"
keywords: ["Next Permutation","lexicographic successor","rightmost pivot"]
---

Find the rightmost increasing pair. Swap its left value with the rightmost larger value, then reverse the suffix. A descending input wraps to ascending order.

```python
def next_permutation(values):
    pivot = len(values) - 2
    while pivot >= 0 and values[pivot] >= values[pivot + 1]:
        pivot -= 1
    if pivot >= 0:
        swap = len(values) - 1
        while values[swap] <= values[pivot]:
            swap -= 1
        values[pivot], values[swap] = values[swap], values[pivot]
    left, right = pivot + 1, len(values) - 1
    while left < right:
        values[left], values[right] = values[right], values[left]
        left += 1
        right -= 1
```

`[1, 2, 2, 3]` becomes `[1, 2, 3, 2]`. The rightmost pivot leaves the longest possible prefix unchanged. **Time** `O(n)`. **Auxiliary space** `O(1)`.

For every distinct permutation, use [backtracking]({{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}).
