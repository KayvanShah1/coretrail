---
title: "Practice problem index"
description: "Filter worked examples by topic and level and follow the relevant lesson."
chapter: practice
order: 4
sequence: 504
level: "Practice"
keywords: ["DSA worked problems","practice problem index"]
---

Pick a prompt, state the expected output on a small case, and explain why one step preserves the invariant. The linked lessons contain the worked Python.

<div class="filter-controls">
<label>Topic <select class="practice-filter" data-field="topic"><option value="">All topics</option><option value="sequences">Sequences</option><option value="search">Search</option><option value="graphs">Graphs</option><option value="structures">Data structures</option><option value="intervals">Intervals &amp; sweeps</option><option value="recursion">Recursion &amp; trees</option><option value="dp">Dynamic programming</option><option value="advanced">Ranges &amp; strings</option><option value="python">Practical Python</option></select></label>
<label>Level <select class="practice-filter" data-field="level"><option value="">All levels</option><option value="core">Core</option><option value="intermediate">Intermediate</option><option value="advanced">Advanced</option></select></label>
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

<div class="practice-item" data-topic="structures" data-level="core"><h3><a href="{{ '/dsa/linear-structures/linked-lists/' | relative_url }}">Find a cycle entry</a></h3><p>Recover a linked-list cycle's first node with constant extra storage.</p></div>
<div class="practice-item" data-topic="structures" data-level="intermediate"><h3><a href="{{ '/dsa/linear-structures/lru-cache/' | relative_url }}">Evict by access order</a></h3><p>Define which reads and writes affect cache order.</p></div>
<div class="practice-item" data-topic="structures" data-level="intermediate"><h3><a href="{{ '/dsa/linear-structures/heaps/' | relative_url }}">Median after every insert</a></h3><p>Balance two heaps and read the middle values.</p></div>
<div class="practice-item" data-topic="structures" data-level="intermediate"><h3><a href="{{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}">Stock quantity updates</a></h3><p>Pop stale entries against an authoritative map.</p></div>
<div class="practice-item" data-topic="intervals" data-level="core"><h3><a href="{{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}">Allocate shared workers</a></h3><p>Compare event deltas and available finish times.</p></div>
<div class="practice-item" data-topic="recursion" data-level="core"><h3><a href="{{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}">Unique permutations</a></h3><p>Swap and undo with duplicate pruning at one depth.</p></div>
<div class="practice-item" data-topic="recursion" data-level="intermediate"><h3><a href="{{ '/dsa/recursive-search/return-values-and-partitions/' | relative_url }}">Build every sentence</a></h3><p>Memoize the completions of a shared suffix.</p></div>
<div class="practice-item" data-topic="recursion" data-level="core"><h3><a href="{{ '/dsa/trees/subtree-state-and-bst/' | relative_url }}">Lowest common ancestor</a></h3><p>Return a subtree signal and identify the meeting point.</p></div>
<div class="practice-item" data-topic="dp" data-level="intermediate"><h3><a href="{{ '/dsa/dynamic-programming/knapsack-and-coin-change/' | relative_url }}">Coin Change II</a></h3><p>Count combinations with the correct loop order.</p></div>
<div class="practice-item" data-topic="dp" data-level="intermediate"><h3><a href="{{ '/dsa/dynamic-programming/grid-and-sequence-dp/' | relative_url }}">Distinct subsequences</a></h3><p>Count take and skip paths without reusing a source character.</p></div>
<div class="practice-item" data-topic="dp" data-level="advanced"><h3><a href="{{ '/dsa/dynamic-programming/stock-trade-reconstruction/' | relative_url }}">2 strictly ordered stock trades</a></h3><p>Return constrained index pairs as well as the profit.</p></div>
<div class="practice-item" data-topic="dp" data-level="advanced"><h3><a href="{{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}">Choose compatible weighted events</a></h3><p>Move compatibility work outside the take and skip states.</p></div>
<div class="practice-item" data-topic="advanced" data-level="advanced"><h3><a href="{{ '/dsa/range-queries/fenwick/' | relative_url }}">Smaller values to the right</a></h3><p>Compress values and count prior inserted ranks.</p></div>
<div class="practice-item" data-topic="advanced" data-level="advanced"><h3><a href="{{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}">Longest repeating run after updates</a></h3><p>Merge prefix, suffix, and crossing runs.</p></div>
<div class="practice-item" data-topic="advanced" data-level="intermediate"><h3><a href="{{ '/dsa/math-bits-strings/string-matching/' | relative_url }}">Overlapping substring matches</a></h3><p>Use prefix fallback at mismatches and full matches.</p></div>
<div class="practice-item" data-topic="python" data-level="core"><h3><a href="{{ '/dsa/python/keyed-records/' | relative_url }}">Reconcile 2 snapshots</a></h3><p>Classify keys as added, removed, or changed.</p></div>
<div class="practice-item" data-topic="python" data-level="core"><h3><a href="{{ '/dsa/python/nested-and-streaming/' | relative_url }}">Flatten nested records</a></h3><p>Yield leaves with storage tied to depth.</p></div>
<div class="practice-item" data-topic="python" data-level="intermediate"><h3><a href="{{ '/dsa/python/sessionization/' | relative_url }}">Sessionize an ordered stream</a></h3><p>Maintain timestamps independently for every key.</p></div>

<div class="practice-item" data-topic="search" data-level="intermediate"><h3><a href="{{ '/dsa/search/equal-area-cut/' | relative_url }}">Find a balancing cut</a></h3><p>Return the lowest real height, then remove the coordinate range from the cost.</p></div>
<div class="practice-item" data-topic="intervals" data-level="intermediate"><h3><a href="{{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }}">Count shared bookings</a></h3><p>Compare peak and pair counts with both endpoint rules.</p></div>
<div class="practice-item" data-topic="intervals" data-level="intermediate"><h3><a href="{{ '/dsa/greedy-intervals/interval-subtraction/' | relative_url }}">Remove maintenance windows</a></h3><p>Keep a cut active across disjoint base ranges.</p></div>
<div class="practice-item" data-topic="recursion" data-level="intermediate"><h3><a href="{{ '/dsa/trees/element-symbol-segmentation/' | relative_url }}">Spell words with element symbols</a></h3><p>Build the trie once and reconstruct one or all answers.</p></div>

For prompts that hide the technique, try the [mixed revision drills]({{ '/dsa/practice/revision-drills/' | relative_url }}).
