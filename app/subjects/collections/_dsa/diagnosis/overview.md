---
title: "Complexity & diagnosis labs"
description: "Use reference outputs and operation counts to explain why a solution changes."
chapter: "diagnosis"
order: 0
sequence: 490
level: "Chapter overview"
nav_title: "Overview"
---

Reproduce the wrong answer or timeout on a small controlled fixture. Then measure the operation that grows and compare with the predicted bound.

| Problem signal | Template to try |
|---|---|
| Wrong output with signed inputs | Compare against a quadratic oracle |
| Memoized recursion still times out | Count repeated work within one state |
| Binary search still times out | Count shifted elements or predicate cost |
| Short path returned with a bad cost | Trace the scheduling order and state space |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/diagnosis/repeated-work/' | relative_url }}">Lab: locate repeated work</a><span>Measure interval compatibility scans and isolate preprocessing.</span></li>
<li><a href="{{ '/dsa/diagnosis/state-and-space/' | relative_url }}">Lab: diagnose lost state &amp; hidden space</a><span>Use counterexamples to check visit keys and retained data.</span></li>
</ul>
