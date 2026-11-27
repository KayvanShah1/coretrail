---
title: "Lab: diagnose lost state & hidden space"
description: "Find small counterexamples for an incomplete state or an optimistic memory bound."
chapter: "diagnosis"
order: 2
sequence: 492
level: "Core"
keywords: ["diagnosis lab","hidden memory cost","state space","stale heap entries"]
---

| Symptom | Small fixture | What to trace |
|---|---|---|
| A route vanishes after adding a stop limit | Two arrivals at X with different hops used | Log (node, edges used, cost) before each [relaxation]({{ '/dsa/graphs/expanded-state/' | relative_url }}) |
| All-paths output has one route on a diamond | S → A and B → T, with an edge from S to each middle node and each middle node to T | List every parent at the previous depth before [reconstruction]({{ '/dsa/graphs/all-shortest-paths/' | relative_url }}) |
| A lazy heap grows under repeated updates | One highest-price item plus many low-price replacements | Compare current keys with stored entries after each [heap update]({{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}) |
| A recursive tree walk fails on a long chain | Repeatedly attach a single child | Count active frames, then use an [explicit stack]({{ '/dsa/trees/traversals/' | relative_url }}) |

For a heap experiment, pin item A at quantity 1000. Replace item B at quantities 1 through 8 and ask for the maximum each time. The live map stays at two keys. The old B entries remain below A, so the heap can reach nine entries after eight updates to B. This demonstrates why a space bound in terms of only live items fails.

For memory-sensitive code, account for pending outputs too. Enumerating all shortest routes can have a linear graph traversal and still take exponential output space. A generator can bound stored outputs if the consumer processes them one at a time.
