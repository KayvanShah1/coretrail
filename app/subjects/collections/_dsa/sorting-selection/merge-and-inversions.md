---
title: "Merge & inversion counting"
description: "Merge sorted sequences and count cross-half out-of-order pairs."
chapter: "sorting-selection"
order: 1
sequence: 251
level: "Core"
keywords: ["divide and conquer","merge sort","count inversions","merge sorted arrays"]
---

## Merge two ordered inputs

Append the smaller head, then move just that stream forward. Both inputs can be empty. Taking from the left on equality preserves partition order among equal values.

```python
def merge_sorted(left, right):
    merged = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i])
            i += 1
        else:
            merged.append(right[j])
            j += 1
    for index in range(i, len(left)):
        merged.append(left[index])
    for index in range(j, len(right)):
        merged.append(right[index])
    return merged
```

Merging m and n entries takes O(m + n) time and O(1) working space beyond the result. A recursive split followed by this merge yields O(n log n) time over O(log n) layers.

## Count inversions during merge

If the right head is smaller, it forms an inversion with every remaining entry on the left. Count them together.

```python
def count_inversions(values):
    ordered = list(values)
    scratch = [None] * len(ordered)

    def solve(lo, hi):
        if hi - lo <= 1:
            return 0
        mid = (lo + hi) // 2
        total = solve(lo, mid) + solve(mid, hi)
        left, right = lo, mid
        for out in range(lo, hi):
            if right == hi or (left < mid and ordered[left] <= ordered[right]):
                scratch[out] = ordered[left]
                left += 1
            else:
                scratch[out] = ordered[right]
                right += 1
                total += mid - left
        for out in range(lo, hi):
            ordered[out] = scratch[out]
        return total

    return solve(0, len(ordered))
```

`count_inversions([3, 1, 2, 1])` returns 4. Time is O(n log(n + 1)), auxiliary space O(n). For an individual **count of smaller items after each index**, preserve original positions during merge or use [rank compression and a Fenwick tree]({{ '/dsa/range-queries/fenwick/' | relative_url }}).

The split and merge use [divide and conquer]({{ '/dsa/recursive-search/overview/' | relative_url }}). Each recursive call handles a smaller half before the merge counts pairs across the split.
