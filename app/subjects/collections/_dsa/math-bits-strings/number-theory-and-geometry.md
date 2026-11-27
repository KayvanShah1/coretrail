---
title: "Arithmetic & geometry"
description: "Use Euclid, exponentiation, and matrix coordinate invariants."
chapter: "math-bits-strings"
order: 1
sequence: 471
level: "Core"
keywords: ["Euclidean algorithm","GCD","Pow(x, n)","Rotate Image","geometry","Detect Squares"]
---

```python
def gcd_euclid(a, b):
    a, b = abs(a), abs(b)
    while b:
        a, b = b, a % b
    return a


def fast_power(base, exponent):
    if exponent < 0:
        base, exponent = 1 / base, -exponent
    product = 1
    while exponent:
        if exponent & 1:
            product *= base
        base *= base
        exponent //= 2
    return product


def rotate_clockwise(square):
    """Rotate a square list of independent rows in place."""
    n = len(square)
    for r in range(n):
        for c in range(r + 1, n):
            square[r][c], square[c][r] = square[c][r], square[r][c]
    for row in square:
        row.reverse()
```

`gcd_euclid(54, 24)` returns 6. Remainders preserve common divisors and give logarithmically many divisions. Binary exponentiation takes O(log(abs(exponent) + 1)) multiplications and O(1) extra variables. `fast_power(2, -3)` gives 0.125. A negative exponent requires a nonzero base. For modular exponentiation, reduce the product and base after each multiplication.

Rotation maps (r, c) to (c, n − 1 − r). Transpose followed by row reversal implements that mapping in O(n²) time and O(1) space. For collinearity use cross multiplication instead of comparing floating-point slopes, and for axis-aligned squares find diagonal points at equal nonzero x and y offsets, then check the other corners.
