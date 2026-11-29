---
title: "Matrix traversal & rotation"
description: "Spiral through a rectangle or rotate a square matrix in place."
chapter: sequences
order: 5
sequence: 205
level: "Core"
keywords: ["spiral matrix","bottom-right spiral","grid traversal","rectangle boundaries","Rotate Image"]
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

## Rotate a square matrix clockwise

Transpose, then reverse each row. This moves `(r, c)` to `(c, n - 1 - r)`. The square matrix must have independent rows.

```python
def rotate_clockwise(square):
    """Rotate a square list of independent rows in place."""
    n = len(square)
    for r in range(n):
        for c in range(r + 1, n):
            square[r][c], square[c][r] = square[c][r], square[r][c]
    for row in square:
        row.reverse()
```

`[[1, 2], [3, 4]]` becomes `[[3, 1], [4, 2]]`. **Time** `O(n²)`. **Auxiliary space** `O(1)`.

If rows and columns are sorted and you need a rank, see [kth value in a sorted matrix]({{ '/dsa/search/sorted-matrix-selection/' | relative_url }}).
