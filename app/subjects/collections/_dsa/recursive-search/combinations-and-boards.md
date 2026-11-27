---
title: "Combination sums & grid backtracking"
description: "Prune an impossible remainder and restore cells between paths."
chapter: "recursive-search"
order: 2
sequence: 342
level: "Core"
keywords: ["Combination Sum II","Word Search","N-Queens","pruning","backtracking"]
---

For positive candidates sorted ascending, a value greater than the remainder also rules out later values at that depth. For single-use choices, recurse from i + 1. For reusable choices, recurse from i after choosing it.

```python
def combination_sum_once(values, target):
    values = sorted(values)
    result, path = [], []

    def visit(start, remaining):
        if remaining == 0:
            result.append(path.copy())
            return
        for i in range(start, len(values)):
            value = values[i]
            if i > start and value == values[i - 1]:
                continue
            if value > remaining:
                break
            path.append(value)
            visit(i + 1, remaining - value)
            path.pop()

    visit(0, target)
    return result
```

For `[1, 1, 2, 5]` and target 3, the answer is `[[1, 2]]`. Time is O(n log n + n2ⁿ) including copies in the worst case, space O(n) besides output.

```python
def board_has_word(board, word):
    if not word:
        return True
    if not board or not board[0]:
        return False
    rows, cols = len(board), len(board[0])
    path = set()

    def visit(r, c, i):
        if not (0 <= r < rows and 0 <= c < cols):
            return False
        if (r, c) in path or board[r][c] != word[i]:
            return False
        if i + 1 == len(word):
            return True
        path.add((r, c))
        found = any(
            visit(r + dr, c + dc, i + 1)
            for dr, dc in ((0, 1), (0, -1), (1, 0), (-1, 0))
        )
        path.remove((r, c))
        return found

    return any(visit(r, c, 0) for r in range(rows) for c in range(cols))
```

`[["A", "B"]]` contains `"AB"` but cannot form `"ABA"` without reusing a cell. For word length L ≥ 1, time is O(RC · 3ᴸ) as there are at most four first directions and at most three thereafter, and auxiliary space is O(min(L, RC)). For N-Queens, track column and diagonal occupancy for each placed queen.
