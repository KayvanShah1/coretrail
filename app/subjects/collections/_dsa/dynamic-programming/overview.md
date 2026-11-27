---
title: "Dynamic programming"
description: "Recover the state, recurrence, base cases, and evaluation order."
chapter: "dynamic-programming"
order: 0
sequence: 440
level: "Chapter overview"
nav_title: "Overview"
---

Write what one state means before optimizing its storage. Two histories may share a state when they leave the same valid choices and future costs.

| Problem signal | Template to try |
|---|---|
| Choose or skip along a line | One-dimensional recurrence |
| Reusable or single-use items | Knapsack loop order |
| Compare two prefixes or move through a grid | Two-dimensional state |
| Follow a budget or choose the last action in a range | Interval, game, or layered DP |
| Return picks as well as a score | Store decisions or reconstruct across a split |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/dynamic-programming/state-and-rolling-storage/' | relative_url }}">One-dimensional states &amp; rolling storage</a><span>Turn the recurrence into an evaluation order.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/knapsack-and-coin-change/' | relative_url }}">Knapsack, Coin Change &amp; loop order</a><span>Separate minimum cost, combinations, permutations, and single-use items.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/grid-and-sequence-dp/' | relative_url }}">Grid &amp; sequence DP</a><span>Build two-dimensional prefix states and roll one row.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/lis-and-stock-trades/' | relative_url }}">LIS &amp; stock trade reconstruction</a><span>Explain binary-search tails and return concrete trade indices.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}">Interval scheduling, Burst Balloons &amp; games</a><span>Precompute compatible states, choose a last action, or subtract an opponent's share.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/chain-counting/' | relative_url }}">Conflict chains &amp; subset counts</a><span>Replace an exponential chosen-set state with independent weighted chains.</span></li>
</ul>
