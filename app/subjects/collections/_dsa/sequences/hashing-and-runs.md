---
title: "Hashing, frequencies & runs"
description: "Choose between global counts, group membership, and adjacent-run state."
chapter: sequences
order: 1
sequence: 201
level: "Core"
keywords: ["frequency map","run-length encoding","alternating subsequence"]
---

A frequency table answers “how often anywhere?” A run scan answers “how often consecutively?” On `[1, 1, 2, 1]`, the global count for 1 is 3, while its first run has length 2.

```python
def frequencies(values):
    counts = {}
    for value in values:
        counts[value] = counts.get(value, 0) + 1
    return counts


def encode_runs(values):
    runs = []
    for value in values:
        if runs and runs[-1][0] == value:
            runs[-1][1] += 1
        else:
            runs.append([value, 1])
    return runs
```

`encode_runs([1, 1, 2, 1])` returns `[[1, 2], [2, 1], [1, 1]]`. An empty sequence produces no runs. The frequency map uses expected O(n) time and O(u) storage for u unique values. The run scan uses O(n) time and O(1) auxiliary space beyond its returned runs.

For a binary sequence, the longest alternating subsequence has one element per run. Two elements from the same run have equal bits with no intervening opposite bit. Taking one from each run achieves the bound. If only the length is needed, count changes and use constant space.
