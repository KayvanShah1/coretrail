---
title: "Interview patterns & combinations"
description: "Identify which constraint changes an algorithm and compose reusable templates."
chapter: "patterns"
order: 0
sequence: 480
level: "Chapter overview"
nav_title: "Overview"
---

The pattern changes when the question changes. A stock profit fits in a number. Returning the trades means keeping both buy and sell indices.

| Problem signal | Template to try |
|---|---|
| Need indices with the score | Keep the buy and sell indices of each candidate trade |
| Need exactly `k` distinct values | At most `k` minus at most `k - 1` |
| Records repeat or arrive out of order | Group by key and put events in timestamp order before measuring gaps |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/patterns/switching-techniques/' | relative_url }}">When to switch techniques</a><span>Compare windows, prefix frequencies, greedy choices, and update structures.</span></li>
<li><a href="{{ '/dsa/patterns/stream-and-event-patterns/' | relative_url }}">Stream &amp; event interview patterns</a><span>Keep the last timestamp, a live count, or the current best item.</span></li>
<li><a href="{{ '/dsa/patterns/arrays-and-order/' | relative_url }}">Array transformations &amp; successors</a><span>Separate left/right state and change only the suffix that needs to move.</span></li>
</ul>
