---
title: "Time & space complexity"
description: "Compare Big-O bounds for data structures, sorting, and algorithms, then derive them from the actual code."
chapter: foundations
order: 2
sequence: 102
level: "Core"
keywords: ["Big-O","Big-O cheat sheet","amortized complexity","auxiliary space","output-sensitive complexity","data structure operations","sorting complexity"]
aliases: ["time complexity","space complexity","algorithm complexity table"]
references:
  - title: "CPython built-in operation complexity"
    url: "https://docs.python.org/3.14/builtins/time-complexity.html"
  - title: "NeetCode sorting algorithms reference"
    url: "https://neetcode.io/cheatsheets/sorting-algorithms"
  - title: "Princeton Algorithms performance tables"
    url: "https://algs4.cs.princeton.edu/cheatsheet/"
---

Jump to [data structure operations](#data-structure-operations), [sorting and selection](#sorting-and-selection), or [algorithms by pattern](#algorithms-by-pattern).

## Data structure operations

Storage describes the structure itself. Read a bound together with its operation and assumptions. Python hash-table bounds assume constant-cost hashing and equality. Array resizing costs are amortized where indicated. Segment tree bounds assume constant-size summaries and constant-time merges.

| Data structure | Access or search | Insert or update | Delete or remove | Storage |
| --- | --- | --- | --- | --- |
| [Python list]({{ '/dsa/python/container-costs/' | relative_url }}) | Index O(1). Find by value O(n). | Append amortized O(1). Insert before position i in O(n − i + 1). | Pop from the end amortized O(1). Removing near the front O(n). | O(n) |
| [Python dict or set]({{ '/dsa/python/keyed-records/' | relative_url }}) | Key lookup expected O(1), worst-case O(n). | Expected amortized O(1), worst-case O(n) for one operation. | Expected O(1), worst-case O(n). | O(n) for n entries in a table sized proportionally to its contents. |
| [Stack or deque]({{ '/dsa/linear-structures/stacks-and-deques/' | relative_url }}) | Top or either deque end O(1). Deque middle access O(n). | Stack push amortized O(1) with a list. Deque append at either end O(1). | Stack pop amortized O(1) with a list. Deque pop at either end O(1). | O(n) |
| [Linked list]({{ '/dsa/linear-structures/linked-lists/' | relative_url }}) | Find by value or index O(n). | O(1) after a known node. | O(1) with the predecessor in a singly linked list or the node in a doubly linked list. | O(n) |
| [Sorted array]({{ '/dsa/search/boundaries/' | relative_url }}) | Index O(1). Binary search O(log n). | O(n) worst case for shifting. | O(n) worst case for shifting. | O(n) |
| [Binary heap]({{ '/dsa/linear-structures/heaps/' | relative_url }}) | Peek at the root O(1). Find an arbitrary value O(n). | Push O(log n), amortized with dynamic-array growth. | Pop the root O(log n), amortized with dynamic-array resizing. | O(n) |
| [Binary search tree]({{ '/dsa/trees/subtree-state-and-bst/' | relative_url }}) | Find O(h). | Insert O(h). | Delete by key O(h). | O(n) |
| [Trie]({{ '/dsa/trees/prefix-tries/' | relative_url }}) | Word or prefix of length L in expected O(L) with dict-backed edges. | Expected O(L). | Expected O(L), including pruning unused nodes. | O(P) for P distinct stored prefixes, plus the root. |
| [Union-find]({{ '/dsa/graphs/union-find-and-mst/' | relative_url }}) | Find amortized O(α(n)). | Union amortized O(α(n)). | Edge deletion requires a different connectivity structure. | O(n) |
| [Fenwick tree]({{ '/dsa/range-queries/fenwick/' | relative_url }}) | Prefix or range sum O(log n). | Point addition O(log n). | Removing a contribution is a negative addition. | O(n) |
| [Segment tree]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}) | Range query O(log n). | Point replacement O(log n). | Reset a leaf to its identity value in O(log n). | O(n) |
| [Adjacency list]({{ '/dsa/graphs/traversal-and-components/' | relative_url }}) | Scan neighbors of u in O(deg(u) + 1). | Append an edge in amortized O(1) when duplicate detection is unnecessary. | Find and remove a directed edge in O(deg(u) + 1) with a list. | O(V + E) |
| Adjacency matrix | Check an edge O(1). Scan a row O(V). | Set an edge O(1). | Clear an edge O(1). | O(V²) |

For a search tree, h is its height. It is O(log n) when balanced and can grow to n in a skewed tree. A binary heap can be built from n items in O(n). Union-find's α is the inverse Ackermann function, and the bound assumes path compression and union by size or rank.

## Sorting and selection

Times assume constant-cost comparisons and key evaluations. Auxiliary space counts live working storage and call stack, excluding the input and returned output. Stability means equal-key records retain their input order.

| Sort or selection | Best time | Average or expected time | Worst time | Auxiliary space | Stable |
| --- | --- | --- | --- | --- | --- |
| [Python sort]({{ '/dsa/python/container-costs/' | relative_url }}) | O(n) | O(n log n) | O(n log n) | O(n) worst case | Yes |
| [Merge sort]({{ '/dsa/sorting-selection/merge-and-inversions/' | relative_url }}) | O(n log n) | O(n log n) | O(n log n) | O(n) for array merge and recursion | Yes, if a tie takes from the left half |
| Quicksort, in-place two-way partition and two recursive calls | O(n log n) with balanced splits | O(n log n) with distinct keys and uniform random pivots | O(n²) | O(log n) expected stack, O(n) in the worst case | No |
| Heapsort, iterative in place | O(n) for all-equal keys with early-stop sifting. O(n log n) for distinct keys. | O(n log n) | O(n log n) | O(1) | No |
| Insertion sort | O(n) | O(n²) | O(n²) | O(1) | Yes, if equal keys stay in place |
| [Counting sort]({{ '/dsa/sorting-selection/ordering-and-buckets/' | relative_url }}) | O(n + R) | O(n + R) | O(n + R) | O(R) beyond the returned output | With stable output placement |
| Radix sort, stable passes | O(d(n + B)) | O(d(n + B)) | O(d(n + B)) | O(n + B) with a reusable pass buffer | Yes |
| [Randomized quickselect]({{ '/dsa/sorting-selection/quickselect/' | relative_url }}) | O(n) | O(n) expected | O(n²) | O(1) with iterative in-place partitioning | Not applicable |

R is the number of possible integer key values across the counting sort range. Radix sort makes d passes with B buckets per pass. For quicksort, partitioning evenly gives logarithmic stack depth. An implementation that recurses into the smaller partition and loops over the larger can bound stack depth by O(log n) even when time reaches O(n²).

## Algorithms by pattern

The time and auxiliary space below describe the linked implementation or the specific variant named in the row. Unless stated otherwise, the input representation is already available. Add its construction cost if your implementation builds it. Output storage is excluded, while time spent constructing output is included.

| Algorithm or pattern | Time | Auxiliary space | Where the cost comes from |
| --- | --- | --- | --- |
| [Hash-map scan]({{ '/dsa/foundations/problem-contracts/' | relative_url }}) | Expected O(n) | O(u) for u distinct keys | A constant number of expected-time map operations per item. |
| [Two pointers]({{ '/dsa/sequences/two-pointers/' | relative_url }}) | O(n) for one scan, or O(n log n) with a sort first | O(1) for the scan, plus sorting storage if used | Each pointer advances in its own direction. Three Sum repeats the scan for O(n) anchors. |
| [Sliding window]({{ '/dsa/sequences/sliding-windows/' | relative_url }}) | O(n), expected with hashing | O(1) for a running sum, O(u) for u retained distinct keys | Each index enters and leaves at most once. |
| [Prefix sums and frequencies]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) | O(n) build and O(1) per range sum. Expected O(n) total for exact-sum counting. | O(n) worst case | Store prefix totals or their counts so each difference is a lookup. |
| [Monotonic stack or deque]({{ '/dsa/linear-structures/stacks-and-deques/' | relative_url }}) | O(n) | O(n) for a stack, O(k) for a width-k window deque | Each index is added and removed at most once. |
| [Binary search]({{ '/dsa/search/boundaries/' | relative_url }}) | O(log n) on a sorted array | O(1) when iterative | Each comparison halves the remaining candidates. |
| [Binary search on an answer]({{ '/dsa/search/answer-space/' | relative_url }}) | O(C log(W + 1)) over W integer candidates | O(1) plus the check's storage | Each step runs a feasibility check costing C. |
| [Unknown bounds and real bisection]({{ '/dsa/search/unknown-bounds-and-precision/' | relative_url }}) | O(log(A + 2)) checks to bracket and find first feasible integer A. With real bracket width W and tolerance ε, O(1 + log(1 + W / ε)) checks after bracketing. | O(1) plus the check's storage | Doubling discovers a bracket. Halving reduces its width. Multiply the check count by the predicate cost and include real bracketing if needed. |
| [Heap top-k]({{ '/dsa/linear-structures/heaps/' | relative_url }}) | O(n log(k + 1)) | O(k) | The heap never holds more than k candidates. Frequency-based top-k also builds a map of counts. |
| [Heap k-way merge]({{ '/dsa/search/sorted-matrix-selection/' | relative_url }}) | O(k + N log(k + 1)) for N total items | O(k) | Heapify the initial heads and advance only the stream that produced the current minimum. |
| [Tree DFS or level-order BFS]({{ '/dsa/trees/traversals/' | relative_url }}) | O(n) | DFS O(h) for height h. BFS O(w) for maximum level width w. | The call stack follows one path. The queue keeps at most two adjacent levels. |
| [Graph DFS, BFS, or Kahn]({{ '/dsa/graphs/traversal-and-components/' | relative_url }}) | O(V + E) with adjacency lists | O(V) beyond the input graph | Visit each vertex and inspect its outgoing edges. [Kahn's algorithm]({{ '/dsa/graphs/topological-order/' | relative_url }}) also keeps indegrees. |
| [0–1 BFS or lazy-heap Dijkstra]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}) | 0–1 BFS O(V + E). Heap Dijkstra O(V + E log(E + 1)). | O(V) distances, with O(V + E) a worst-case bound including stale frontier entries | The deque uses the two edge costs. The heap orders tentative distances and may hold old entries. |
| [Bellman–Ford]({{ '/dsa/graphs/negative-edges-and-dependencies/' | relative_url }}) | O(V(V + E)) for the layer-copy version. O(V + VE) for in-place relaxation. | O(V) | Up to V rounds of edge relaxations. Copying a distance layer costs another O(V) each round. |
| [Budgeted shortest paths]({{ '/dsa/graphs/expanded-state/' | relative_url }}) | O(V + L(V + E)) for L edge layers | O(V) with rolling layers | Each extra allowed edge takes one pass. The heap alternative has up to (L + 1)V states and LE transitions. |
| [All shortest paths]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}) | O(V + E + Z), with Z total vertices across returned paths | O(V + E) | BFS stores all shortest predecessors. DFS copies each recovered path. |
| [Interval sweep]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}) | O(n + t log(t + 1)) for t distinct endpoints | O(t) | Accumulate endpoint changes, then sort and scan the distinct times. |
| [Subsets or permutations]({{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}) | Subsets O(n · 2ⁿ). Distinct permutations O(n · n!). | O(n) for the path or simple swaps. Up to O(n²) for the per-depth duplicate sets. | The recursion generates candidates and copies their values into each returned result. |
| [Coin Change II]({{ '/dsa/dynamic-programming/knapsack-and-coin-change/' | relative_url }}) | O(nA) for n positive denominations and positive amount A | O(A) with one row | Each denomination updates the possible subtotals. |
| [Longest common subsequence]({{ '/dsa/dynamic-programming/grid-and-sequence-dp/' | relative_url }}) | O(mn) for two nonempty strings | O(min(m, n)) with a rolling row | Process every pair of prefix lengths once. |
| [Weighted interval DP]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}) | O(n log(n + 1) + nk) for at most k picks | O(n) with rolling rows | Precompute compatible successors once, then take or skip per state. |
| [Burst Balloons]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}) | O(n³) | O(n²) | Try the last balloon for every pair of interval boundaries. |
| [KMP substring matching]({{ '/dsa/math-bits-strings/string-matching/' | relative_url }}) | O(n + m) for text length n and nonempty pattern length m | O(m) | Build prefix fallback once. Each advance or fallback is charged to a change in matched length. |

### 3 costs to say aloud

- **Finding and updating can have different costs.** Binary search finds a sorted Python list's insertion point in O(log n). Inserting near the front then shifts O(n) entries.
- **State can be larger than the input graph.** If reaching a node with a different stop budget, key set, or parity changes future choices, count the distinct states and transitions used by the algorithm.
- **Returned results can dominate space.** Subset recursion may use O(n) auxiliary space, while retaining every subset requires O(n · 2ⁿ) output space.

## Count what actually repeats

Use a variable for each independent dimension. A graph can have V vertices and E edges. A grid can have R rows and C columns. If a feasibility test scans n items and binary search performs O(log W) checks, total time is O(n log W).

| Shape | How to count the work |
|---|---|
| Two indices that only move forward | Total movement of both indices, even when one loop is nested in another |
| Recursion with repeated states | Distinct states × transitions per state, plus setup and reconstruction |
| Sorting followed by a scan | Sort cost + scan cost |
| Returning every match | Core work + number and size of emitted results |
| Building a growing Python list | Amortized append cost across all appends |

## Space is peak live storage

Track the recursion stack, helper data, and output explicitly. A depth-first traversal of a tree uses O(h) call-stack space. A skewed tree can have h = n. Copying a slice of k elements takes O(k) time and space. Calling `list.pop(0)` on a list of length k shifts up to k − 1 references, so queue operations can dominate an otherwise linear traversal.

## Derive a useful bound

For [sliding windows]({{ '/dsa/sequences/sliding-windows/' | relative_url }}), the inner loop advances the left index. It can advance at most n times over the entire scan. The two index movements therefore cost O(n) in total. Any frequency map takes space proportional to the number of distinct elements it retains.

When describing a dictionary solution, distinguish its expected lookup cost from a worst-case guarantee. When describing a recursive solution, name the maximum path length and any memo table separately.
