---
title: "Prefix sums & exact-sum counting"
description: "Use cumulative totals for range queries and signed subarray counts."
chapter: sequences
order: 4
sequence: 204
level: "Core"
keywords: ["Subarray Sum Equals K","prefix frequency","range sum","signed arrays"]
---

Build a prefix table with a leading zero. For a half-open range [left, right), its sum is `prefix[right] - prefix[left]`. Build once in O(n) time and space, then answer each range sum in O(1) time.

```python
def prefix_sums(values):
    totals = [0]
    for value in values:
        totals.append(totals[-1] + value)
    return totals
```

## Count matching earlier prefixes

If the current total is p, a subarray ending here sums to target whenever an earlier total was p − target. Counts matter because different left boundaries can share one prefix total.

```python
def count_target_subarrays(values, target):
    frequency = {0: 1}
    total = answer = 0
    for value in values:
        total += value
        answer += frequency.get(total - target, 0)
        frequency[total] = frequency.get(total, 0) + 1
    return answer
```

For `[1, -1, 1, -1]` and target 0, the answer is 4. The seeded empty prefix permits a subarray starting at index 0. The lookup comes first so the current prefix cannot count itself as an empty subarray. Runtime is expected O(n) and space is O(n) in the worst case.

A signed sequence can undo a previous increase in running sum. The prefix-frequency invariant handles those values directly. Compare against the [quadratic reference]({{ '/dsa/foundations/diagnose-a-solution/' | relative_url }}) on a tiny input.
