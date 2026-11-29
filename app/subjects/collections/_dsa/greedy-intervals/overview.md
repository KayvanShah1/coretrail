---
title: "Greedy algorithms, intervals & sweeps"
description: "Prove local choices and use endpoint rules consistently."
chapter: "greedy-intervals"
order: 0
sequence: 420
level: "Chapter overview"
nav_title: "Overview"
---

A greedy choice works when you can make it without losing an optimal result. For intervals, check the endpoint rule first. At time 3, `[1, 3]` overlaps `[3, 5]`, while `[1, 3)` frees the resource for `[3, 5)`.

| Problem signal | Template to try |
|---|---|
| Reach the end using bounded jumps | Track the furthest reachable position |
| Pick the most compatible equal-value bookings | Take the earliest finish |
| Return the union of covered ranges | Sort and merge |
| Count simultaneous jobs or rooms | Sweep events or reuse the earliest finish |
| Count all overlapping pairs | Count live ends before adding the next range |
| Remove blocked ranges | Keep the cut pointer across base ranges |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/greedy-intervals/greedy-invariants/' | relative_url }}">Greedy reach &amp; exchange arguments</a><span>Prove a choice preserves a best solution.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/merge-and-insert/' | relative_url }}">Merge &amp; insert intervals</a><span>Write the endpoint rule before changing the last interval.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}">Sweep lines &amp; meeting rooms</a><span>Track active jobs or assign reusable resources.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }}">Count overlapping intervals</a><span>Treat touching endpoints explicitly when counting pairs and peak concurrency.</span></li>
<li><a href="{{ '/dsa/greedy-intervals/interval-subtraction/' | relative_url }}">Subtract one interval list from another</a><span>Carry a cut forward across sorted base ranges.</span></li>
</ul>
