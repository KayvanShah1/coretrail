---
title: "Prefix sums, frequencies & products"
description: "Recover range sums, count exact totals, or combine prefix and suffix products."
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

## Product of Array Except Self
{: #product-of-array-except-self}

Store each prefix product in the output. Multiply by a rolling suffix on the way back. With no division, zeros need no special case.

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
```

`products_except_self([1, 2, 0, 4])` returns `[0, 0, 8, 0]`. The loop writes each entry twice, using O(n) operations and O(1) auxiliary space beyond output. Fixed-width arithmetic is assumed when quoting constant time per multiplication.
