---
title: "Math, geometry, bits & strings"
description: "Exploit numeric structure, fixed-width state, and repeated prefixes."
chapter: "math-bits-strings"
order: 0
sequence: 470
level: "Chapter overview"
nav_title: "Overview"
---

Arithmetic and strings each expose structure that can remove a scan. State integer width, coordinate orientation, and collision assumptions before choosing a template.

| Problem signal | Template to try |
|---|---|
| A power has repeated squaring opportunities | Binary exponentiation |
| Compare what a rotation does to a coordinate | Transpose and reverse or point transforms |
| Find a value occurring once among pairs | XOR cancellation |
| Search for overlapping matches | Prefix fallback or rolling hash |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/math-bits-strings/number-theory-and-geometry/' | relative_url }}">Arithmetic &amp; geometry</a><span>Use Euclid, exponentiation, and coordinate invariants.</span></li>
<li><a href="{{ '/dsa/math-bits-strings/bit-manipulation/' | relative_url }}">Bits, masks &amp; fixed-width arithmetic</a><span>Use XOR, carry, and low-bit updates safely in Python.</span></li>
<li><a href="{{ '/dsa/math-bits-strings/string-matching/' | relative_url }}">String matching &amp; palindromes</a><span>Reuse prefix progress or expand around each center.</span></li>
</ul>
