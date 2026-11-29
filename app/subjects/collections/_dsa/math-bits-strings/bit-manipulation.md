---
title: "Bits, masks & fixed-width arithmetic"
description: "Use XOR and bit masks without relying on bounded Python integers."
chapter: "math-bits-strings"
order: 2
sequence: 472
level: "Core"
keywords: ["Single Number","Sum of Two Integers","XOR","bit mask","32 bit"]
---

| Goal | Operation |
|---|---|
| Test bit `i` | `x & (1 << i)` returns `0` or `1 << i` |
| Set bit `i` | `x \| (1 << i)` |
| Remove the lowest set bit | `x & (x - 1)` |
| Get the lowest set bit | `x & -x` |
| Cancel duplicate pairs | Exclusive OR (XOR) the values |
| Propagate carry | `(a & b) << 1` |

## Find the unpaired value with XOR

```python
def single_among_pairs(values):
    result = 0
    for value in values:
        result ^= value
    return result
```

`single_among_pairs([4, 1, 2, 1, 2])` returns `4`. Matching pairs cancel. **Time** `O(n)` fixed-width operations. **Auxiliary space** `O(1)`.

## Add with signed 32-bit wraparound

XOR gives the sum without carries. Shift carries left and mask them to 32 bits so Python’s integers stay inside the signed 32-bit model.

```python
def sum_int32(a, b):
    mask, sign = 0xFFFFFFFF, 0x80000000
    a, b = a & mask, b & mask
    while b:
        a, b = (a ^ b) & mask, ((a & b) << 1) & mask
    return a if a < sign else ~(a ^ mask)
```

`sum_int32(-2, 1)` returns `-1`. The loop takes at most `w` rounds for width `w` and uses `O(1)` words. Operations on unrestricted Python integers can cost more as operands grow.

For masks representing subsets, iterate the bit positions to recover selected elements or use [explicit include/skip recursion]({{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}) when a bitwise version is unnecessary.
