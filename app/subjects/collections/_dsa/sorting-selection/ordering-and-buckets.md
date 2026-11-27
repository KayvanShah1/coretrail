---
title: "Counting, buckets & tie rules"
description: "Recognize when a numeric range or a secondary ordering changes the algorithm."
chapter: "sorting-selection"
order: 3
sequence: 253
level: "Core"
keywords: ["counting sort","radix sort","bucket sort","Russian Doll Envelopes"]
---

Counting sort is useful when every integer key lies in a compact range. A few far-apart values can still make that range too large.

```python
def counting_sort(values):
    if not values:
        return []
    low, high = min(values), max(values)
    counts = [0] * (high - low + 1)
    for value in values:
        counts[value - low] += 1
    output = []
    for offset, count in enumerate(counts):
        for _ in range(count):
            output.append(low + offset)
    return output
```

For `[3, -1, 3, 0]` this returns `[-1, 0, 3, 3]`. Time is O(n + W), space O(W) beyond output, where W = max − min + 1. For records, build cumulative positions and place tied records in input order to get a stable variant. Least-significant-digit radix sort needs stable passes so each new digit preserves order established by earlier digits. Its time is O(d(n + B)) for d digits and B buckets.

Sort keys can prevent illegal chains. For **Russian Doll Envelopes**, sort widths ascending and heights descending inside each equal width, then compute a **strict** [longest increasing subsequence]({{ '/dsa/dynamic-programming/lis-and-stock-trades/' | relative_url }}) of the heights. Descending ties prevent taking two envelopes of the same width.
