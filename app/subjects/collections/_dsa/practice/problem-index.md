---
title: "Practice problem index"
description: "Filter worked examples by topic and level and follow the relevant lesson."
chapter: practice
order: 3
sequence: 503
level: "Practice"
keywords: ["DSA worked problems","practice problem index"]
---

Pick a prompt, state the expected output on a small case, and explain why one step preserves the invariant. The linked lessons contain the worked Python.

<div class="filter-controls">
<label>Topic <select class="practice-filter" data-field="topic"><option value="">All topics</option><option value="sequences">Sequences</option><option value="search">Search</option><option value="graphs">Graphs</option></select></label>
<label>Level <select class="practice-filter" data-field="level"><option value="">All levels</option><option value="core">Core</option><option value="intermediate">Intermediate</option></select></label>
</div>
<p class="practice-count" aria-live="polite"></p>

<div class="practice-item" data-topic="sequences" data-level="core"><h3><a href="{{ '/dsa/sequences/two-pointers/' | relative_url }}">Unique triplets</a></h3><p>Find every distinct triplet with sum zero.</p></div>
<div class="practice-item" data-topic="sequences" data-level="core"><h3><a href="{{ '/dsa/sequences/prefix-sums/' | relative_url }}">Exact subarray sums</a></h3><p>Count contiguous intervals even when the values are signed.</p></div>
<div class="practice-item" data-topic="sequences" data-level="core"><h3><a href="{{ '/dsa/sequences/matrix-boundaries/' | relative_url }}">Bottom-right spiral</a></h3><p>Visit each cell once, starting from the bottom-right and moving left.</p></div>
<div class="practice-item" data-topic="search" data-level="core"><h3><a href="{{ '/dsa/search/answer-space/' | relative_url }}">Minimum feasible rate</a></h3><p>Finish all piles within the hour budget and derive the predicate cost.</p></div>
<div class="practice-item" data-topic="search" data-level="intermediate"><h3><a href="{{ '/dsa/search/sorted-matrix-selection/' | relative_url }}">Kth sorted-matrix value</a></h3><p>Return a rank that counts duplicate values separately.</p></div>
<div class="practice-item" data-topic="graphs" data-level="core"><h3><a href="{{ '/dsa/graphs/topological-order/' | relative_url }}">Order the prerequisites</a></h3><p>Return a valid ordering or detect a directed cycle.</p></div>
<div class="practice-item" data-topic="graphs" data-level="intermediate"><h3><a href="{{ '/dsa/graphs/all-shortest-paths/' | relative_url }}">Every shortest route</a></h3><p>Recover paths that reach the same target at the same distance.</p></div>
<div class="practice-item" data-topic="graphs" data-level="intermediate"><h3><a href="{{ '/dsa/graphs/expanded-state/' | relative_url }}">Cheapest route with limited stops</a></h3><p>Use an edge budget alongside arrival cost.</p></div>

For prompts that hide the technique, try the [mixed revision drills]({{ '/dsa/practice/revision-drills/' | relative_url }}).
