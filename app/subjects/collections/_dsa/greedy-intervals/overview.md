---
title: "Greedy algorithms, intervals & sweeps"
description: "Prove local choices and use endpoint rules consistently."
chapter: "greedy-intervals"
order: 0
sequence: 420
level: "Chapter overview"
nav_title: "Overview"
---

A greedy choice needs a reason it can safely replace or extend a candidate solution. Intervals add a second question about whether touching endpoints overlap.

| Problem signal | Template to try |
|---|---|
| Reach the end using bounded jumps | Track the furthest reachable position |
| Pick the most compatible equal-value bookings | Take the earliest finish |
| Return the union of covered ranges | Sort and merge |
| Count simultaneous jobs | Sweep events or track finishes in a heap |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/greedy-intervals/greedy-invariants/' | relative_url }}">Greedy reach &amp; exchange arguments</a><span>Prove a choice preserves a best solution.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/merge-and-insert/' | relative_url }}">Merge &amp; insert intervals</a><span>Write the endpoint rule before changing the last interval.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}">Sweep lines &amp; meeting rooms</a><span>Track active jobs or assign reusable resources.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }}">Count overlapping intervals</a><span>Treat touching endpoints explicitly when counting pairs and peak concurrency.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/interval-subtraction/' | relative_url }}">Subtract one interval list from another</a><span>Carry a cut forward across sorted base ranges.</span></li>
</ul>
