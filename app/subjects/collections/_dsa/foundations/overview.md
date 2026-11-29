---
title: "Foundations"
description: "Specify the result, reason about correctness, and estimate the work."
chapter: foundations
order: 0
sequence: 100
level: "Chapter overview"
nav_title: "Overview"
---

A solution starts with a contract. Decide which outputs count, whether the input may change, and what should happen when several answers qualify. Those choices determine whether a scan, a search, or a reconstruction is necessary.

| Before coding, ask | What it changes |
|---|---|
| Do I return a value, indices, or every valid result? | State, duplicate handling, and output size |
| May I sort or mutate the input? | Whether to copy and how to preserve original indices |
| What quantity can grow? | Which variables belong in the time and space bounds |
| What fact stays true after each step? | The invariant and the smallest useful counterexample |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/foundations/problem-contracts/' | relative_url }}">Problem contracts &amp; invariants</a><span>Resolve ties, index rules, and what one step preserves.</span></li>
<li><a href="{{ '/dsa/foundations/complexity/' | relative_url }}">Time &amp; space complexity</a><span>Look up Big‑O costs for data structures, sorts, and algorithm patterns.</span></li>
<li><a href="{{ '/dsa/foundations/diagnose-a-solution/' | relative_url }}">Diagnose a solution</a><span>Use a reference result and an operation count to explain a failure.</span></li>
</ul>
