---
title: "Problem contracts & invariants"
description: "Turn the prompt into precise input, output, and state rules."
chapter: foundations
order: 1
sequence: 101
level: "Core"
keywords: ["input contract","invariant","Two Sum","complement lookup"]
interview_queries: ["how do I explain why my algorithm works"]
---

## Decide what one answer contains

“Return two numbers whose sum is the target” could require values or original indices. It could return one pair or all pairs. For this example, return any two distinct indices in ascending order, preserve the input, and return `None` if no pair exists.

The invariant is that `seen` contains only indices strictly before `i`. Look up the complement before recording the current value. With `[3, 3]` and target `6`, the second index may use the first. With `[3]`, there is no pair.

```python
def two_sum(values, target):
    seen = {}
    for i, value in enumerate(values):
        partner = seen.get(target - value)
        if partner is not None:
            return partner, i
        seen[value] = i
    return None
```

Each value receives a dictionary lookup and possibly an insertion, giving expected O(n) time and O(n) auxiliary space. Keeping one index per value is enough for one answer. Returning every pair requires retaining the relevant indices and accounting for the number of pairs produced.

## Say it aloud

Before processing index i, I have recorded only earlier indices. If the complement is there, the pair uses two distinct positions. If it is absent, adding this value makes it available to later positions.

For a version that permits sorting and returns values, see [Two pointers]({{ '/dsa/sequences/two-pointers/' | relative_url }}).
