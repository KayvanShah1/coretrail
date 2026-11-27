---
title: "Fixed & variable sliding windows"
description: "Keep a contiguous block current as items enter and leave."
chapter: sequences
order: 3
sequence: 203
level: "Core"
keywords: ["fixed window","variable window","longest substring without repeating characters"]
interview_queries: ["when can I shrink a sliding window"]
---

## Fixed width

Maintain the sum of the current block. When a value enters on the right, remove the value whose index is one full width behind it.

```python
def max_window_sum(values, width):
    if width < 1 or width > len(values):
        raise ValueError("width must be between 1 and the input length")
    total = sum(values[i] for i in range(width))
    best = total
    for right in range(width, len(values)):
        total += values[right] - values[right - width]
        best = max(best, total)
    return best
```

For `[-3, -2, -5]` with width 2 the result is −5. Initializing from the first block protects an all-negative result. Time is O(n) and extra space is O(1).

## Variable width

To find the longest substring with distinct characters, record the latest position of each character. If it was seen inside the current candidate, start after that position. The left edge only moves forward, so the earlier `a` in `"abba"` cannot drag it left again.

```python
def longest_unique(text):
    last = {}
    left = best = 0
    for right, char in enumerate(text):
        left = max(left, last.get(char, -1) + 1)
        last[char] = right
        best = max(best, right - left + 1)
    return best
```

This takes expected O(n) time and O(u) space for u distinct characters. In the frequency-map version, each index enters once and leaves at most once. When shrinking has no predictable effect on the target, as with exact sums over signed values, [prefix frequencies]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) provide a different invariant.
