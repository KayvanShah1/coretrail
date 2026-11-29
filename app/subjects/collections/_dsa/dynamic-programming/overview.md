---
title: "Dynamic programming"
description: "Recover the state, recurrence, base cases, and evaluation order."
chapter: "dynamic-programming"
order: 0
sequence: 440
level: "Chapter overview"
nav_title: "Overview"
---

What does the state return? Histories can share a state when they leave the same choices and future costs.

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
<li><a href="{{ '/dsa/dynamic-programming/grid-and-sequence-dp/' | relative_url }}">Grid &amp; sequence dynamic programming</a><span>Keep the previous diagonal or scan target prefixes backward.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/lis-and-stock-trades/' | relative_url }}">Longest increasing subsequence</a><span>Replace the first tail at least as large as the next value.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/stock-trade-reconstruction/' | relative_url }}">Reconstruct 2 stock trades</a><span>Keep buy and sell indices on each side of a split.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}">Weighted interval scheduling &amp; Burst Balloons</a><span>Precompute the next start, or split on the last balloon.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/stone-game-ii/' | relative_url }}">Stone Game II</a><span>Subtract the opponent’s best share from the remaining total.</span></li>
<li><a href="{{ '/dsa/dynamic-programming/chain-counting/' | relative_url }}">Conflict chains &amp; subset counts</a><span>Replace an exponential chosen-set state with independent weighted chains.</span></li>
</ul>
