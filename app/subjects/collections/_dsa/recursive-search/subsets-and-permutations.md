---
title: "Subsets, permutations & duplicate choices"
description: "Use explicit binary recursion and prevent duplicates at one depth."
chapter: "recursive-search"
order: 1
sequence: 341
level: "Core"
keywords: ["Subsets","Permutations II","in-place swaps","include exclude","nondecreasing subsequences"]
---

The two-branch subset version makes an include-or-skip decision for each position. A permutation instead fixes the next position and swaps every distinct remaining value into it.

```python
def subsets_by_decision(values):
    result, path = [], []

    def visit(i):
        if i == len(values):
            result.append(path.copy())
            return
        visit(i + 1)
        path.append(values[i])
        visit(i + 1)
        path.pop()

    visit(0)
    return result


def unique_permutations(values):
    values = list(values)
    result = []

    def visit(start):
        if start == len(values):
            result.append(values.copy())
            return
        seen_here = set()
        for i in range(start, len(values)):
            if values[i] in seen_here:
                continue
            seen_here.add(values[i])
            values[start], values[i] = values[i], values[start]
            visit(start + 1)
            values[start], values[i] = values[i], values[start]

    visit(0)
    return result
```

The subset code treats equal values at different positions as different choices. For distinct inputs it takes O(n2ⁿ) time including output and O(n) stack/path space. Permutations of `[1, 1, 2]` produce three arrangements. Time is O(n · n!) in the all-distinct worst case. The working list and stack take O(n), and active per-depth sets can take O(n²) space in this implementation.

For nondecreasing subsequences, compare the candidate with the last chosen path value and use a fresh set per depth. A skipped value in the input does not constrain the path. For the kth permutation of distinct items, factorial-sized blocks can skip entire subtrees.
