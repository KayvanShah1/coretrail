---
title: "30-minute revision drills"
description: "Reconstruct core patterns, predict outputs, and explain what changed."
chapter: practice
order: 3
sequence: 503
level: "Practice"
keywords: ["30-minute DSA revision","mixed coding drills","interview hints"]
---

Spend 5 minutes on each of the first 5 prompts. Predict the output before opening a hint. Use the last 5 minutes to explain why your hardest answer works and derive its time and space.

## Count target-sum subarrays

How many nonempty contiguous subarrays of `[1, -1, 1, -1]` sum to 0? Name the state that tells you how many valid starts correspond to each ending index.

<details markdown="1">
<summary>Hint</summary>

Two prefix totals differ by the sum of the intervening elements. Multiple earlier positions can have the same total.

</details>
<details markdown="1">
<summary>Answer</summary>

4. Count earlier prefixes equal to the current total before recording it, with an initial count of 1 at total 0. The [template]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) takes expected O(n) time and O(n) space in the worst case.

</details>

## Search beyond the given range

A monotone predicate first succeeds at integer 73, and only queries to that predicate are available. Find an initial bracket. Then explain what would change for a real boundary and a tolerance of 0.001.

<details markdown="1">
<summary>Hint</summary>

Choose probes whose values grow quickly, then use the last failure and first success.

</details>
<details markdown="1">
<summary>Answer</summary>

Doubling finds (64, 128]. The integer search stops when only the right endpoint remains. Real bisection stops when the bracket width is at most the tolerance. Derive the check counts from the bound and width in [unknown bounds and precision]({{ '/dsa/search/unknown-bounds-and-precision/' | relative_url }}).

</details>

## A cheap detour

Edges S → A, S → B, and B → A cost 1, 0, and 0 respectively. What is the least cost to A? What if the costs are replaced with 5, 1, and 1?

<details markdown="1">
<summary>Hint</summary>

The number of moves and total cost differ. Ask which ordering makes the next result final.

</details>
<details markdown="1">
<summary>Answer</summary>

The first costs 0 and can use a deque. The second costs 2 and can use a heap. In both, the best route takes 2 edges. Follow the [frontier trace]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}).

</details>

## Count coin combinations

With coins `[1, 2]` and target `3`, how many combinations are there? How many if order matters?

<details markdown="1">
<summary>Hint</summary>

Choose whether to loop over coin values or subtotals first.

</details>

<details markdown="1">
<summary>Answer</summary>

2 combinations and 3 ordered sequences. Coin-first counts each combination once. Subtotal-first tries each possible last coin. See [Coin Change loop order]({{ '/dsa/dynamic-programming/knapsack-and-coin-change/' | relative_url }}).

</details>

## Count booking pairs

For half-open bookings `[(1, 3), (3, 5), (3, 4)]`, give the peak number active and the total number of overlapping pairs.

<details markdown="1">
<summary>Hint</summary>

At time 3, expire bookings whose end is at or before the next start.

</details>

<details markdown="1">
<summary>Answer</summary>

Peak `2` and `1` pair. Only the 2 bookings starting at time 3 overlap. In the [active heap]({{ '/dsa/greedy-intervals/overlap-counting/' | relative_url }}), count live bookings before inserting the new one.

</details>

## Shortest-path follow-ups

### 2 equal shortest routes

S points to A and B, both of which point to T. Return every shortest route. At which step is it safe to stop the search?

<details markdown="1">
<summary>Hint</summary>

Check whether the previous layer has finished when T is first discovered.

</details>

<details markdown="1">
<summary>Answer</summary>

Return S → A → T and S → B → T. Save both parents of T during breadth-first search, then reconstruct with depth-first search. Stop when T leaves the queue, after the entire preceding layer has been expanded. See [BFS parents and DFS recovery]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}).

</details>

### The cheaper arrival runs out of edges

S → A → X costs 2, S → X costs 5, and X → T costs 1. What is the cheapest route with at most 2 edges? Which state would a heap search keep?

<details markdown="1">
<summary>Hint</summary>

Compare the arrivals at X by cost and edges used.

</details>

<details markdown="1">
<summary>Answer</summary>

The cost is 6 via S → X → T. Keep separate costs for (X, 1) and (X, 2). The cheaper arrival (X, 2) has exhausted the edge budget. The [layered template]({{ '/dsa/graphs/expanded-state/' | relative_url }}) derives a solution without storing the full expanded graph.

</details>
