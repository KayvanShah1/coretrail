---
title: "Recursion, backtracking & divide and conquer"
description: "Build a state, narrow the choices, and restore local mutations."
chapter: "recursive-search"
order: 0
sequence: 340
level: "Chapter overview"
nav_title: "Overview"
---

A recursive call can explore choices, split independent intervals, or return a summary. Decide what the call owns and whether another path can reach the same state.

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
