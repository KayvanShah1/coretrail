---
title: "Arithmetic & geometry"
description: "Use remainders, repeated squaring, and exact coordinate comparisons."
chapter: "math-bits-strings"
order: 1
sequence: 471
level: "Core"
keywords: ["Euclidean algorithm","GCD","Pow(x, n)","geometry","Detect Squares"]
---

## Greatest common divisor

Replacing `(a, b)` with `(b, a % b)` keeps the common divisors.

```python
def gcd_euclid(a, b):
    a, b = abs(a), abs(b)
    while b:
        a, b = b, a % b
    return a
```

`gcd_euclid(54, 24)` returns `6`. The number of divisions grows logarithmically with the smaller positive operand.

## Fast exponentiation by squaring

Consume one bit of the exponent per iteration. For a negative exponent, invert the nonzero base first.

```python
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
```

`fast_power(2, -3)` returns `0.125`. **Work** `O(log(|exponent| + 1))` multiplications. **Auxiliary space** `O(1)` variables. For modular exponentiation, reduce the product and base after every multiplication.

## Collinearity and axis-aligned squares

For collinearity use cross multiplication instead of comparing floating-point slopes, and for axis-aligned squares find diagonal points at equal nonzero x and y offsets, then check the other corners.

For an in-place rotation, see [matrix traversal and rotation]({{ '/dsa/sequences/matrix-boundaries/' | relative_url }}).
