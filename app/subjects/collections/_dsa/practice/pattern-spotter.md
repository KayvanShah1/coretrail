---
title: "Pattern Spotter"
description: "Choose a DSA technique from the contract, then check what would change that choice."
chapter: "practice"
order: 1
sequence: 501
level: "Practice"
keywords: ["Pattern Spotter","pattern recognition","choose a DSA algorithm","interview prompt clues","blind DSA drills"]
interview_queries: ["how do I spot the algorithm pattern","what data structure should I use in an interview"]
references: [{"title":"LeetCode Top Interview 150","url":"https://leetcode.com/studyplan/top-interview-150/"},{"title":"NeetCode 150 topic index","url":"https://neetcode.io/practice/practice/neetcode150"},{"title":"MIT OpenCourseWare Introduction to Algorithms","url":"https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-fall-2011/video_galleries/lecture-videos/"},{"title":"USACO Guide Two Pointers","url":"https://usaco.guide/silver/two-pointers"},{"title":"DataDriven Two Pointers","url":"https://datadriven.io/learn/py_pattern_two_pointers_beginner"}]
---

Take 30 seconds per prompt. Name the output, the constraint that picks the pattern, and the state you would keep. Give time and space before revealing the answer.

## Blind drills

### A. Count target sums in a signed log

An ordered log stores adjustments `[1, -1, 2, 0]`. Count nonempty contiguous ranges whose total is 2. What part of the input determines whether moving the left pointer is safe?

<details markdown="1">
<summary>Reveal the pattern</summary>

**Prefix sum + frequency map.** A prefix difference gives the sum for any start. Negative adjustments prevent the window sum from changing predictably as a pointer moves. 4 ranges qualify. A single pass takes expected O(n) time and O(n) auxiliary space. If the bounds of many static sum queries are already supplied, a prefix array answers each after linear preprocessing. [Worked prefix sums]({{ '/dsa/sequences/prefix-sums/' | relative_url }})

</details>

### B. Count shared bookings

These 3 bookings share a resource type. `[(1, 3), (3, 5), (3, 4)]`. Report peak concurrency and the number of overlapping pairs. What should you clarify about time 3?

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

2 squares of side 2 start at heights 0 and 4. Find the lowest horizontal cut leaving half the total area below it. What changes when the coordinate range is huge?

<details markdown="1">
<summary>Reveal the pattern</summary>

**First-true real bisection**, with an **edge sweep** alternative. Area below the cut is nondecreasing, so compare it to half the total and keep searching left on equality. The answer is height 2 even though every height up to 4 also balances. Count predicate scans and halving steps for bisection. An exact sweep sorts edge events and interpolates inside a band in O(n log(n + 1)) time and O(n) space, regardless of the coordinate range. [Worked area cut]({{ '/dsa/search/equal-area-cut/' | relative_url }})

</details>

### E. Split words using the same symbols

An input feed contains many words. Each word must be split using the same set of 1- and 2-letter symbols. For `"cone"` and `["C", "O", "Co", "Ne"]`, find 1 decomposition, then return them all.

<details markdown="1">
<summary>Reveal the pattern</summary>

**Suffix dynamic programming with a reusable token index.** From each position, keep matches whose remaining suffix can finish. Either `("C", "O", "Ne")` or `("Co", "Ne")` can be the first answer. A trie can be shared across all words. With a 2-letter cap, a hash set needs at most 2 probes per position and runs in expected O(n) time per word. Enumeration additionally pays for the symbols it emits. [Worked element segmentation]({{ '/dsa/trees/element-symbol-segmentation/' | relative_url }})

</details>

### F. Reach a gate with free transfers

A graph has ordinary moves that cost 1 and transfers that cost 0. Return the cheapest route cost. Which input change would make you replace the frontier?

<details markdown="1">
<summary>Reveal the pattern</summary>

**0–1 breadth-first search (BFS).** Cost 0 goes to the front of the deque. Cost 1 goes to the back. **Time** `O(V + E)`. **Auxiliary space** `O(V + E)` with stale entries. Unit costs alone use a queue. General nonnegative costs use Dijkstra’s min-heap. [Worked weighted frontiers]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }})

</details>

### G. Add a limited number of weighted bookings

There is 1 room. Each event occupies inclusive calendar days and has a value. Select at most k events to maximize their total value. Would finishing earlier always help?

<details markdown="1">
<summary>Reveal the pattern</summary>

**Sort + compatible successor + dynamic programming.** A lower-value early finish can be worse than taking a high-value event. Precompute the next start strictly greater than each end. Then each state considers taking or skipping its event. Rolling rows give O(n log(n + 1) + nk) time and O(n) auxiliary space. [Worked interval DP]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }})

</details>

### H. Update the longest equal-character run

Start with `"aabaa"`. After replacing the middle character with `"a"`, return the longest equal-character run. The same operation will happen repeatedly across a long string. What would 2 adjacent segments need to know about each other?

<details markdown="1">
<summary>Reveal the pattern</summary>

**Segment tree with an ordered merge.** Keep the first and last character, equal prefix and suffix lengths, total length, and best run for each segment. A crossing run can combine matching boundaries. The replacement makes the best run 5. After O(n) build time and space, each update repairs O(log(n + 1)) summaries. [Worked run updates]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }})

</details>

## Check the pattern

Use [Choose the right technique]({{ '/dsa/practice/pattern-map/' | relative_url }}) for the clue-to-pattern table. Look up costs in the [Big-O tables]({{ '/dsa/foundations/complexity/' | relative_url }}).
