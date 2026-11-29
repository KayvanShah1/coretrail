---
title: "Math, geometry, bits & strings"
description: "Exploit numeric structure, fixed-width state, and repeated prefixes."
chapter: "math-bits-strings"
order: 0
sequence: 470
level: "Chapter overview"
nav_title: "Overview"
---

When a loop seems too expensive, check what you can reuse: a remainder, a squared power, a mask, or a matched prefix.

| Problem signal | Template to try |
|---|---|
| A power has repeated squaring opportunities | Binary exponentiation |
| Rotate a square matrix | [Transpose and reverse rows]({{ '/dsa/sequences/matrix-boundaries/' | relative_url }}) |
| Test collinearity | Cross multiplication |
| Find a value occurring once among pairs | XOR cancellation |
| Search for overlapping matches | Prefix fallback or rolling hash |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/math-bits-strings/number-theory-and-geometry/' | relative_url }}">Arithmetic &amp; geometry</a><span>Use Euclid, square powers, or compare coordinates exactly.</span></li>
<li><a href="{{ '/dsa/math-bits-strings/bit-manipulation/' | relative_url }}">Bits, masks &amp; fixed-width arithmetic</a><span>Use XOR, carry, and low-bit updates safely in Python.</span></li>
<li><a href="{{ '/dsa/math-bits-strings/string-matching/' | relative_url }}">String matching &amp; palindromes</a><span>Reuse prefix progress or expand around each center.</span></li>
</ul>
