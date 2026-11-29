---
title: "Pattern Spotter"
description: "Choose a DSA technique from the contract, then check what would change that choice."
chapter: "practice"
order: 6
sequence: 506
level: "Practice"
keywords: ["Pattern Spotter","pattern recognition","choose a DSA algorithm","interview prompt clues","blind DSA drills"]
interview_queries: ["how do I spot the algorithm pattern","what data structure should I use in an interview"]
references: [{"title":"LeetCode Top Interview 150","url":"https://leetcode.com/studyplan/top-interview-150/"},{"title":"NeetCode 150 topic index","url":"https://neetcode.io/practice/practice/neetcode150"},{"title":"MIT OpenCourseWare Introduction to Algorithms","url":"https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/video_galleries/lecture-videos/"},{"title":"USACO Guide Two Pointers","url":"https://usaco.guide/silver/two-pointers"},{"title":"DataDriven Two Pointers","url":"https://datadriven.io/learn/py_pattern_two_pointers_beginner"}]
---

Read a prompt and take 30 seconds to name three things: the output, the constraint that makes one approach viable, and the state you would maintain. Give the cost of your first candidate. If one follow-up changes the answer, explain which part of the reasoning breaks.

## Blind drills

### A. Count target sums in a signed log

An ordered log stores adjustments `[1, -1, 2, 0]`. Count nonempty contiguous ranges whose total is 2. What part of the input determines whether moving the left pointer is safe?

<details markdown="1">
<summary>Reveal the pattern</summary>

**Prefix sum + frequency map.** A prefix difference gives the sum for any start. Negative adjustments prevent the window sum from changing predictably as a pointer moves. Four ranges qualify. A single pass takes expected O(n) time and O(n) auxiliary space. If the bounds of many static sum queries are already supplied, a prefix array answers each after linear preprocessing. [Worked prefix sums]({{ '/dsa/sequences/prefix-sums/' | relative_url }})

</details>

### B. Count shared bookings

These three bookings have the same resource type: `[(1, 3), (3, 5), (3, 4)]`. Report peak concurrency and the number of overlapping pairs. What should you clarify about time 3?

<details markdown="1">
<summary>Reveal the pattern</summary>

**Sort by start + min-heap of live ends.** The number still active at each start contributes that many new pairs. Closed intervals give peak 3 and 3 pairs. Half-open intervals give peak 2 and 1 pair. Sorting dominates the O(n log(n + 1)) time. Auxiliary space is O(n) for the sorted copy. The heap holds at most the peak number of live bookings. [Worked overlap counts]({{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }})

</details>

### C. Remove maintenance windows

A service is open on `[(0, 3), (5, 8), (9, 12)]`. Maintenance covers `[(2, 10)]`. The inputs are sorted and each list is internally disjoint. Return what remains using half-open endpoints.

<details markdown="1">
<summary>Reveal the pattern</summary>

**Two pointers with a cursor.** Emit the piece before a cut and retain a cut whose end extends past the current base range. The result is `[(0, 2), (10, 12)]`. Time is linear in both inputs and the output size. Auxiliary space is constant. [Worked subtraction]({{ '/dsa/greedy-intervals/interval-subtraction/' | relative_url }})

</details>

### D. Find the lowest balancing height

Two separate square layers begin at heights 0 and 4, and each has side 2. Find the lowest horizontal cut leaving half the total area below it. What changes when the coordinate range is huge?

<details markdown="1">
<summary>Reveal the pattern</summary>

**First-true real bisection**, with an **edge sweep** alternative. Area below the cut is nondecreasing, so compare it to half the total and keep searching left on equality. The answer is height 2 even though every height up to 4 also balances. Count predicate scans and halving steps for bisection. An exact sweep sorts edge events and interpolates inside a band in O(n log(n + 1)) time and O(n) space, regardless of the coordinate range. [Worked area cut]({{ '/dsa/search/equal-area-cut/' | relative_url }})

</details>

### E. Split words using the same symbols

An input feed contains many words. Each word must be split using the same set of one- and two-letter symbols. For `"cone"` and `["C", "O", "Co", "Ne"]`, find one decomposition. Then return every decomposition.

<details markdown="1">
<summary>Reveal the pattern</summary>

**Suffix DP with a reusable token index, then path enumeration.** From each position, keep matches whose remaining suffix can finish. Either `("C", "O", "Ne")` or `("Co", "Ne")` can be the first answer. A trie can be shared across all words. The two-letter cap also makes a prebuilt hash set and two probes per position sufficient for expected O(n) time for one word. Enumeration additionally pays for the symbols it emits. [Worked element segmentation]({{ '/dsa/trees/element-symbol-segmentation/' | relative_url }})

</details>

### F. Reach a gate with free transfers

A graph has ordinary moves costing one and transfers costing zero. Return the cheapest route cost. Which input change would make you replace the frontier?

<details markdown="1">
<summary>Reveal the pattern</summary>

**0–1 BFS.** Put a zero-cost relaxation at the front of a deque and a unit-cost relaxation at the back. The order follows possible cost levels. On adjacency lists this runs in O(V + E) time, with O(V + E) a worst-case space bound for a deque that can hold stale entries. Unit costs alone allow ordinary BFS. Arbitrary nonnegative costs call for a priority queue and Dijkstra. [Worked weighted frontiers]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }})

</details>

### G. Add a limited number of weighted bookings

There is one room. Each event occupies inclusive calendar days and has a value. Select at most k events to maximize their total value. Would finishing earlier always help?

<details markdown="1">
<summary>Reveal the pattern</summary>

**Sort + compatible successor + dynamic programming.** A lower-value early finish can be worse than taking a high-value event. Precompute the next start strictly greater than each end. Then each state considers taking or skipping its event. Rolling rows give O(n log(n + 1) + nk) time and O(n) auxiliary space. [Worked interval DP]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }})

</details>

### H. Update the longest equal-character run

Start with `"aabaa"`. After replacing the middle character with `"a"`, return the longest equal-character run. The same operation will happen repeatedly across a long string. What would two adjacent segments need to know about each other?

<details markdown="1">
<summary>Reveal the pattern</summary>

**Segment tree with an ordered merge.** Keep the first and last character, equal prefix and suffix lengths, total length, and best run for each segment. A crossing run can combine matching boundaries. The replacement makes the best run 5. After O(n) build time and space, each update repairs O(log(n + 1)) summaries. [Worked run updates]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }})

</details>

## Spot the constraint

Use the table after attempting the drills. Each signal depends on the condition in the last column.

| Prompt signal | Candidate pattern | Condition to check |
|---|---|---|
| Complement, duplicate, or count by key | [Hash map or set]({{ '/dsa/sequences/hashing-and-runs/' | relative_url }}) | What counts as the same key? Do you need counts or membership? |
| Sorted values or sorted streams | [Two pointers or merge]({{ '/dsa/sorting-selection/merge-and-inversions/' | relative_url }}) | Does moving a pointer discard only impossible choices? |
| Longest or shortest valid contiguous segment | [Sliding window]({{ '/dsa/sequences/sliding-windows/' | relative_url }}) | Can a boundary move restore validity? Shortest covering windows shrink while valid. |
| Exact sums with negatives | [Prefix frequency map]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) | Count earlier prefixes before recording the current one. |
| First qualifying position in sorted data | [Boundary search]({{ '/dsa/search/boundaries/' | relative_url }}) | Should an equal value pass the predicate? |
| Smallest feasible budget or rate | [Binary search on the answer]({{ '/dsa/search/answer-space/' | relative_url }}) | Prove feasibility changes once. Price each check. |
| Real answer and tolerance | [Bisection or an edge sweep]({{ '/dsa/search/equal-area-cut/' | relative_url }}) | Ask for the leftmost feasible result if equality can span a range. |
| Next greater or smaller element | [Monotonic stack]({{ '/dsa/linear-structures/stacks-and-deques/' | relative_url }}) | Do equal values resolve a previous index? |
| Repeatedly need a best candidate | [Heap or lazy deletion]({{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}) | Can older entries become stale after updates? |
| Rewire neighboring links | [Linked-list pointers]({{ '/dsa/linear-structures/linked-lists/' | relative_url }}) | Which predecessor or next reference must survive the change? |
| Count active intervals or subtract ranges | [Interval counts]({{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }}) or [two-pointer subtraction]({{ '/dsa/greedy-intervals/interval-subtraction/' | relative_url }}) | Decide how endpoints touch and what output is requested. |
| Walk a hierarchy or combine child results | [Tree DFS]({{ '/dsa/trees/subtree-state-and-bst/' | relative_url }}) | What summary does a parent need after processing a child? |
| Many searches share vocabulary prefixes | [Trie + suffix DP]({{ '/dsa/trees/element-symbol-segmentation/' | relative_url }}) | Retain a terminal match even if it can extend to another token. |
| Fewest moves or cheapest weighted path | [BFS, 0–1 BFS, or Dijkstra]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}) | Read the edge weights. A stop budget can require an expanded state. |
| Prerequisites with a possible cycle | [Topological order]({{ '/dsa/graphs/topological-order/' | relative_url }}) | Which way does a dependency edge point? |
| Repeated merges of components | [Union-find]({{ '/dsa/graphs/union-find-and-mst/' | relative_url }}) | Are edges only being added? |
| Return every feasible construction | [Backtracking]({{ '/dsa/recursive-search/subsets-and-permutations/' | relative_url }}) | What changes in the recursive path? Count the output size. |
| Repeated take/skip states | [DP and loop order]({{ '/dsa/dynamic-programming/knapsack-and-coin-change/' | relative_url }}) | State what can be reused and which previous states the loop may read. |
| Select compatible equal-value intervals | [Earliest finish]({{ '/dsa/greedy-intervals/greedy-invariants/' | relative_url }}) | Can an exchange preserve the result? Weighted values can change the solution. |
| Queries interleave with updates | [Fenwick tree or segment tree]({{ '/dsa/range-queries/overview/' | relative_url }}) | Can the answer be derived from a prefix, or does it need an ordered merge? |
| Paired copies cancel | [Bitwise XOR]({{ '/dsa/math-bits-strings/bit-manipulation/' | relative_url }}) | Verify that every ordinary value occurs an even number of times. |

Use the [Big-O tables]({{ '/dsa/foundations/complexity/' | relative_url }}) to check the cost after choosing a candidate. The [pattern map]({{ '/dsa/practice/pattern-map/' | relative_url }}) has more prompt-to-lesson links.
