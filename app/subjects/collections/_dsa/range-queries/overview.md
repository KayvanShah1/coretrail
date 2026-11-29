---
title: "Range queries & online updates"
description: "Choose from static, offline, and dynamically updated range summaries."
chapter: "range-queries"
order: 0
sequence: 460
level: "Chapter overview"
nav_title: "Overview"
---

Fixed array and range sums? Prefix sums. Point updates between sum queries? Fenwick tree. Need an ordered summary, such as the longest run? Segment tree.

| Problem signal | Template to try |
|---|---|
| Static range sums | Prefix table |
| All range additions before final output | Difference array |
| Point additions and prefix sums | Fenwick tree |
| Custom summaries and point replacement | Segment tree |
| Unchanging array, range minimum or maximum | Sparse table |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/range-queries/offline-ranges/' | relative_url }}">Difference arrays &amp; static queries</a><span>Apply range changes in one pass and reason about endpoint conventions.</span></li>
<li><a href="{{ '/dsa/range-queries/fenwick/' | relative_url }}">Fenwick trees &amp; rank compression</a><span>Count frequencies at smaller ranks without shifting a list.</span></li>
<li><a href="{{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}">Segment trees &amp; custom merges</a><span>Merge a running string summary after point changes.</span></li>
</ul>
