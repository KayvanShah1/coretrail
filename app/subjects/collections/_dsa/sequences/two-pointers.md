---
title: "Two pointers & sorted elimination"
description: "Use sorted order to discard candidates and handle duplicate answers."
chapter: sequences
order: 2
sequence: 202
level: "Core"
keywords: ["two pointers","Three Sum","duplicate skipping","sorted two sum"]
---

## Prove which pointer can move

In a sorted array, when the left-plus-right sum is too small, no remaining value paired with the current left can reach the target. Advance left. When the sum is too large, the symmetric argument discards right.

Three Sum sorts a copy, fixes one value, and runs that two-pointer test on the remaining suffix. The fixed index and the two pointers always refer to distinct positions.

```python
def three_sum(values):
    ordered = sorted(values)
    answer = []
    for i in range(len(ordered) - 2):
        if i > 0 and ordered[i] == ordered[i - 1]:
            continue
        if ordered[i] > 0:
            break
        left, right = i + 1, len(ordered) - 1
        while left < right:
            total = ordered[i] + ordered[left] + ordered[right]
            if total < 0:
                left += 1
            elif total > 0:
                right -= 1
            else:
                answer.append((ordered[i], ordered[left], ordered[right]))
                left += 1
                right -= 1
                while left < right and ordered[left] == ordered[left - 1]:
                    left += 1
                while left < right and ordered[right] == ordered[right + 1]:
                    right -= 1
    return answer
```

`[-1, 0, 1, 2, -1, -4]` yields `[(-1, -1, 2), (-1, 0, 1)]`. Four zeros yield one triplet. The scan per fixed index is O(n), so the overall time is O(n²). Copying and sorting use O(n) extra space aside from results.

If original indices are required, keep them attached to the values during any sort or use [complement lookup]({{ '/dsa/foundations/problem-contracts/' | relative_url }}) when finding one pair.
