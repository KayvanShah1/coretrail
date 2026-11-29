---
title: "Recursion, backtracking & divide and conquer"
description: "Build a state, narrow the choices, and restore local mutations."
chapter: "recursive-search"
order: 0
sequence: 340
level: "Chapter overview"
nav_title: "Overview"
---

Decide what a call returns and what it can change. If different paths reach the same state with the same future choices, save its result.

| Problem signal | Template to try |
|---|---|
| Every object formed by choices | Backtracking with a path or swaps |
| States repeat with the same future | Memoize a pure result |
| Two independent halves | Divide, solve, and combine |
| A board cell may be used once per path | Mark and restore visited state |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}">Subsets, permutations &amp; duplicate choices</a><span>Compare include/skip, loop-based paths, and swap-based recursion.</span></li>
<li><a href="{{ '/dsa/recursive-search/combinations-and-boards/' | relative_url }}">Combination sums &amp; grid backtracking</a><span>Prune impossible choices and restore path-local marks.</span></li>
<li><a href="{{ '/dsa/recursive-search/return-values-and-partitions/' | relative_url }}">Return-value DFS &amp; palindrome partitions</a><span>Reuse suffix results and test substrings without repeated scans.</span></li>
</ul>

For divide and conquer, [merge sort and inversion counting]({{ '/dsa/sorting-selection/merge-and-inversions/' | relative_url }}) show the split, the base case, and what the merge adds.
