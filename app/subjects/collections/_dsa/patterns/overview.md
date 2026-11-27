---
title: "Interview patterns & combinations"
description: "Identify which constraint changes an algorithm and compose reusable templates."
chapter: "patterns"
order: 0
sequence: 480
level: "Chapter overview"
nav_title: "Overview"
---

Solve a representative variant, then change one constraint. The changed input or output should explain the new state, data structure, or proof.

| Problem signal | Template to try |
|---|---|
| Need indices instead of a score | Retain choices or split reconstruction |
| Need exactly k distinct items | Count two nested at-most cases |
| Records may repeat or arrive out of order | Choose identity, ordering, and state retention before aggregating |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/patterns/switching-techniques/' | relative_url }}">When to switch techniques</a><span>Compare windows, prefix frequencies, greedy choices, and update structures.</span></li>
<li><a href="{{ '/dsa/patterns/stream-and-event-patterns/' | relative_url }}">Stream &amp; event interview patterns</a><span>Combine sorting, keyed state, and an overlap scan.</span></li>
<li><a href="{{ '/dsa/patterns/arrays-and-order/' | relative_url }}">Array transformations &amp; successors</a><span>Separate left/right state and change only the suffix that needs to move.</span></li>
</ul>
