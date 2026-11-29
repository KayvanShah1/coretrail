---
title: "Conflict chains & subset counts"
description: "Compress subset state when weighted choices form independent chains."
chapter: "dynamic-programming"
order: 8
sequence: 448
level: "Advanced"
keywords: ["Beautiful Subsets","chain DP","remainder groups","no bitmask"]
---

Count nonempty index subsets with no pair whose values differ by exactly k, where k > 0. A recursive baseline can make one take/skip decision per index. Memoizing the entire chosen subset still permits exponentially many distinct states. Group values by remainder modulo k so interactions stay within groups. In each sorted group, only neighbors spaced exactly k apart conflict.

```python
from collections import Counter, defaultdict


def count_conflict_free_subsets(values, k):
    if k <= 0:
        raise ValueError("k must be positive")
    counts = Counter(values)
    groups = defaultdict(list)
    for value in counts:
        groups[value % k].append(value)

    total = 1
    for group in groups.values():
        skip, take = 1, 0
        previous = None
        for value in sorted(group):
            ways = (2 ** counts[value]) - 1
            compatible = skip if previous is not None and value - previous == k else skip + take
            skip, take = skip + take, compatible * ways
            previous = value
        total *= skip + take
    return total - 1
```

For `[2, 4, 6]` and k = 2, the nonempty answers are `{2}`, `{4}`, `{6}`, and `{2, 6}`. If a value appears c times, there are `2 ** c - 1` ways to choose a nonempty set of its indices. Multiplying independent groups counts the empty subset once, which the final subtraction removes. With u distinct values, there are O(n + u log(u + 1)) dictionary, sorting, and arithmetic operations and O(u) extra storage, apart from the size of the large counts themselves.
