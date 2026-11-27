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
| Test or set position i | `x & (1 << i)` or `x | (1 << i)` |
| Remove the lowest set bit | `x & (x - 1)` |
| Get the lowest set bit | `x & -x` |
| Cancel duplicate pairs | XOR the values |
| Propagate carry | `(a & b) << 1` |

```python
def single_among_pairs(values):
    result = 0
    for value in values:
        result ^= value
    return result


def sum_int32(a, b):
    mask, sign = 0xFFFFFFFF, 0x80000000
    a, b = a & mask, b & mask
    while b:
        a, b = (a ^ b) & mask, ((a & b) << 1) & mask
    return a if a < sign else ~(a ^ mask)
```

`single_among_pairs([4, 1, 2, 1, 2])` is 4. XOR cancels equal pairs and the scan takes O(n) fixed-width operations with O(1) space. `sum_int32(-2, 1)` is −1. Masking caps carries to signed 32-bit arithmetic. The loop takes at most w rounds for width w, with O(1) words. For unrestricted Python integers, multiplication and shifts can have operand-size-dependent costs.

For masks representing subsets, iterate the bit positions to recover selected elements or use [explicit include/skip recursion]({{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}) when a bitwise version is unnecessary.
