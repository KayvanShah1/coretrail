---
title: "Sorting, selection & ranking"
description: "Choose by order requirements, value range, and how many ranks you need."
chapter: "sorting-selection"
order: 0
sequence: 250
level: "Chapter overview"
nav_title: "Overview"
---

Before sorting, decide whether the output needs every item in order, one rank, or streamed candidates. A stable ordering can also be part of a later algorithm's proof.

| Problem signal | Template to try |
|---|---|
| Merge already sorted partitions | Two advancing pointers |
| Count pairs out of order | Merge sort with a cross-half count |
| Find one rank in mutable data | Randomized quickselect |
| Dense small integer range | Counting sort or buckets |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/sorting-selection/merge-and-inversions/' | relative_url }}">Merge &amp; inversion counting</a><span>Count cross-half pairs while preserving sorted order.</span></li>
<li><a href="{{ '/dsa/sorting-selection/quickselect/' | relative_url }}">Quickselect &amp; partitioning</a><span>Process one remaining partition and collapse duplicates.</span></li>
<li><a href="{{ '/dsa/sorting-selection/ordering-and-buckets/' | relative_url }}">Counting, buckets &amp; tie rules</a><span>Price the value range and choose stable tie keys.</span></li>
</ul>
