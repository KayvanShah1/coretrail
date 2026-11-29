---
title: "Sequences, hashing & matrices"
description: "Scan, count, maintain a window, and traverse a grid."
chapter: sequences
order: 0
sequence: 200
level: "Chapter overview"
nav_title: "Overview"
---

Sequence problems often differ by what must survive from earlier positions. Use a frequency map for counts, a window for a candidate block, or prefix sums for a range you can recover by subtraction.

## Decision reference

| Requirement | Technique to try |
|---|---|
| Match a complement among earlier values | Hash map |
| Count adjacent groups or runs | Compare consecutive elements |
| Adjust candidates from either end of sorted data | Two pointers |
| Track a fixed block or shrink an invalid window | Sliding window |
| Sum arbitrary ranges or handle signed exact sums | Prefix sums or prefix frequencies |
| Visit a matrix in a prescribed order | Explicit boundaries and direction |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/sequences/hashing-and-runs/' | relative_url }}">Hashing, frequencies &amp; runs</a><span>Choose the summary from the scope of the count.</span></li>
<li><a href="{{ '/dsa/sequences/two-pointers/' | relative_url }}">Two pointers &amp; sorted elimination</a><span>Discard one side safely and skip duplicates.</span></li>
<li><a href="{{ '/dsa/sequences/sliding-windows/' | relative_url }}">Fixed &amp; variable sliding windows</a><span>Maintain a contiguous candidate and derive the linear bound.</span></li>
<li><a href="{{ '/dsa/sequences/prefix-sums/' | relative_url }}">Prefix sums, frequencies &amp; products</a><span>Count exact sums or multiply a prefix and suffix.</span></li>
<li><a href="{{ '/dsa/sequences/matrix-boundaries/' | relative_url }}">Matrix traversal &amp; rotation</a><span>Shrink spiral boundaries or rotate with a transpose and row reversal.</span></li>
<li><a href="{{ '/dsa/sequences/next-permutation/' | relative_url }}">Next permutation</a><span>Find the pivot, swap, and reverse the suffix.</span></li>
</ul>
