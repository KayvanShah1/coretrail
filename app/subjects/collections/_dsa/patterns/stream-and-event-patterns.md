---
title: "Stream & event interview patterns"
description: "Handle input order and keyed state before calculating an event result."
chapter: "patterns"
order: 2
sequence: 482
level: "Core"
keywords: ["sessionization Python","event data","ordered stream","data engineer coding interview"]
---

What comes back from the stream? That decides which part of the past you keep.

| Output | State to keep |
|---|---|
| [Sessions per key]({{ '/dsa/python/sessionization/' | relative_url }}) | Last timestamp and session count for each key. A gap greater than the threshold starts a session. |
| [Peak occupancy]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}) | One interval per logical job, then a running count across events. |
| [Keys added, removed, or changed]({{ '/dsa/python/keyed-records/' | relative_url }}) | One value per key in each snapshot. |
| [Best item after each change]({{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}) | Current value by key plus a heap that can discard stale entries. |

Check input order before coding. Per-key gaps need each key’s timestamps in order. Same-time occupancy changes need an endpoint rule.
