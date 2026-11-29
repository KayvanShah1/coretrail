---
title: "Binary search & monotone decisions"
description: "Find boundaries, test feasibility, and search unknown bounds."
chapter: search
order: 0
sequence: 300
level: "Chapter overview"
nav_title: "Overview"
---

Binary search removes part of a space when one observation rules that part out. On sorted data the comparison comes from values. In an optimization problem it can come from a feasibility check over possible answers.

| Search situation | What makes the split safe |
|---|---|
| First or last qualifying position | Predicate changes at most once |
| Smallest feasible capacity | A larger capacity preserves feasibility |
| Unknown upper bound | Doubling finds a bracket under an existence or range contract |
| Real-valued coordinate | Retain a bracket and stop at the requested tolerance |
| Rotated ascending list | One half is sorted once ambiguous endpoints have been removed |
| Kth value in a sorted grid | The count at or below a candidate is monotone |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/search/boundaries/' | relative_url }}">First true, lower bound &amp; upper bound</a><span>Use a consistent interval and a sentinel for missing answers.</span></li>
<li><a href="{{ '/dsa/search/answer-space/' | relative_url }}">Binary search on the answer</a><span>Prove feasibility is monotone and price each check.</span></li>
<li><a href="{{ '/dsa/search/unknown-bounds-and-precision/' | relative_url }}">Unknown bounds &amp; continuous bisection</a><span>Bracket the boundary, then choose integer termination or real precision.</span></li>
<li><a href="{{ '/dsa/search/rotated-arrays-and-peaks/' | relative_url }}">Rotated arrays &amp; peaks</a><span>Use one sorted half or a local slope to eliminate candidates.</span></li>
<li><a href="{{ '/dsa/search/sorted-matrix-selection/' | relative_url }}">Kth value in a sorted matrix</a><span>Compare staircase rank counting with a heap merge.</span></li>
<li><a href="{{ '/dsa/search/equal-area-cut/' | relative_url }}">Horizontal equal-area cut</a><span>Compare precision-based bisection with an exact edge sweep.</span></li>
</ul>
