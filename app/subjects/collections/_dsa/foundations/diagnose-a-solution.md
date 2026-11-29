---
title: "Diagnose a solution"
description: "Find a counterexample, compare with a small reference, and measure repeated work."
chapter: foundations
order: 3
sequence: 103
level: "Core"
keywords: ["TLE","wrong answer","brute-force oracle","recursion depth"]
---

## Reproduce the failure

Record the actual and expected results on the smallest example you can find. If a sliding window miscounts exact-sum subarrays in `[2, -1, 1]`, a brute-force reference lets you check whether the problem is in the window update or in the decision to use a window.

```python
def count_target_reference(values, target):
    count = 0
    for left in range(len(values)):
        total = 0
        for right in range(left, len(values)):
            total += values[right]
            if total == target:
                count += 1
    return count
```

The reference returns 2 for target 2. Its running inner sum keeps it at O(n²) time and O(1) auxiliary space. Compare it with [prefix frequencies]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) on short arrays with zeros, negatives, and duplicate prefix totals.

## Count operations before changing the algorithm

| Symptom | Evidence to collect |
|---|---|
| Wrong answer | Small failing input, invariant at the first divergence, expected answer from the reference |
| Time limit | Number of scans, pushes, states, or copied elements as the input grows |
| Memory limit | Peak frontier, memo table, temporary copies, and output size |
| Recursion error | Depth on a long chain or skewed tree, then the explicit-stack behavior |

Once an implementation passes the same cases as the reference, use a worst-shape example to check the claimed bound. For a queue, count how many times each state enters it. For binary search, count calls to the predicate and the work per call.

Try the [diagnosis labs]({{ '/dsa/diagnosis/overview/' | relative_url }}) for repeated work, lost state, and hidden space.
