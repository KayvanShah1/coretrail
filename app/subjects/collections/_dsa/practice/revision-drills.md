---
title: "30-minute revision drills"
description: "Reconstruct core patterns, predict outputs, and explain what changed."
chapter: practice
order: 2
sequence: 502
level: "Practice"
keywords: ["30-minute DSA revision","mixed coding drills","interview hints"]
---

Spend about five minutes on each prompt. Read the problem and predict its result before opening a hint. Use the final five minutes to explain an invariant and derive time and space for the problem that took longest.

## Count all matching intervals

How many nonempty contiguous subarrays of `[1, -1, 1, -1]` sum to 0? Name the state that tells you how many valid starts correspond to each ending index.

<details markdown="1">
<summary>Hint</summary>

Two prefix totals differ by the sum of the intervening elements. Multiple earlier positions can have the same total.

</details>
<details markdown="1">
<summary>Answer</summary>

4. Count earlier prefixes equal to the current total before recording it, with one initial count at total zero. The [template]({{ '/dsa/sequences/prefix-sums/' | relative_url }}) takes expected O(n) time and O(n) space in the worst case.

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

The first costs 0 and can use a deque. The second costs 2 and can use a heap. In both, the best route takes two edges. Follow the [frontier trace]({{ '/dsa/graphs/shortest-path-frontiers/' | relative_url }}).

</details>

## Two equal shortest routes

S points to A and B, both of which point to T. Return every shortest route. At which step is it safe to stop the search?

<details markdown="1">
<summary>Answer</summary>

Return S → A → T and S → B → T. Save both parents of T during breadth-first search, then reconstruct with depth-first search. Stop when T leaves the queue, after the entire preceding layer has been expanded. See [BFS parents and DFS recovery]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}).

</details>

## The cheaper arrival runs out of edges

S → A → X costs 2, S → X costs 5, and X → T costs 1. What is the cheapest route with at most two edges? Which state would a heap search keep?

<details markdown="1">
<summary>Answer</summary>

The cost is 6 via S → X → T. Keep separate costs for (X, 1) and (X, 2). The cheaper arrival (X, 2) has exhausted the edge budget. The [layered template]({{ '/dsa/graphs/expanded-state/' | relative_url }}) derives a solution without storing the full expanded graph.

</details>
