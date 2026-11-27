---
title: "Matrix boundaries & spiral traversal"
description: "Consume the edges of a rectangle with explicit direction and bounds."
chapter: sequences
order: 5
sequence: 205
level: "Core"
keywords: ["spiral matrix","bottom-right spiral","grid traversal","rectangle boundaries"]
---

## Start at the bottom-right

In a bottom-right spiral that moves left first, visit the bottom row from right to left, then the left column upward. Tighten the corresponding boundary as soon as its side is consumed. Continue across the top and down the right when cells remain.

```python
def spiral_from_bottom_right(matrix):
    if not matrix or not matrix[0]:
        return []
    top, bottom = 0, len(matrix) - 1
    left, right = 0, len(matrix[0]) - 1
    answer = []
    while top <= bottom and left <= right:
        for col in range(right, left - 1, -1):
            answer.append(matrix[bottom][col])
        bottom -= 1
        if top > bottom:
            break

        for row in range(bottom, top - 1, -1):
            answer.append(matrix[row][left])
        left += 1
        if left > right:
            break

        for col in range(left, right + 1):
            answer.append(matrix[top][col])
        top += 1
        if top > bottom:
            break

        for row in range(top, bottom + 1):
            answer.append(matrix[row][right])
        right -= 1
    return answer
```

On the 3 × 3 grid filled by rows with 1 through 9, the result is `[9, 8, 7, 4, 1, 2, 3, 6, 5]`. A single row `[[1, 2, 3]]` returns `[3, 2, 1]`. These thin rectangles test whether the boundary is checked before visiting the opposite side.

The input is rectangular. Each cell is visited once in O(rows × columns) time, with O(1) auxiliary space beyond the result.
