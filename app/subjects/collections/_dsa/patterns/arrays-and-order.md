---
title: "Array transformations & successors"
description: "Reuse prefix and suffix state and find the next lexicographic arrangement."
chapter: "patterns"
order: 3
sequence: 483
level: "Core"
keywords: ["Product of Array Except Self","Next Permutation","prefix suffix products","lexicographic successor"]
---

Product Except Self can store a prefix product in the returned array and multiply it by a rolling suffix. No division is needed, so zeros behave normally.

```python
def products_except_self(values):
    result = [1] * len(values)
    prefix = 1
    for i, value in enumerate(values):
        result[i] = prefix
        prefix *= value
    suffix = 1
    for i in range(len(values) - 1, -1, -1):
        result[i] *= suffix
        suffix *= values[i]
    return result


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

`products_except_self([1, 2, 0, 4])` returns `[0, 0, 8, 0]`. The loop writes each entry twice, using O(n) operations and O(1) auxiliary space beyond output. Fixed-width arithmetic is assumed when quoting constant time per multiplication.

For the next permutation, the rightmost ascending pair identifies the smallest prefix change. Choose the rightmost strictly larger value in the descending suffix and reverse the remaining suffix. `[1, 2, 2, 3]` changes to `[1, 2, 3, 2]`. A completely descending input wraps to ascending order. Time is O(n), extra space O(1).
