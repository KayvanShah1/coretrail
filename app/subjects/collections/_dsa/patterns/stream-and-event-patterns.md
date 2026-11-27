---
title: "Stream & event interview patterns"
description: "Handle input order and keyed state before calculating an event result."
chapter: "patterns"
order: 2
sequence: 482
level: "Core"
keywords: ["sessionization Python","event data","ordered stream","data engineer coding interview"]
---

Sessions can start when two consecutive events for the same key are more than a given gap apart. With unordered events, sort by key and time. With already time-ordered input, a map can remember the previous timestamp independently for every active key.

```python
def session_counts(events, gap):
    """Events are (key, timestamp) pairs ordered by time."""
    previous, sessions = {}, {}
    for key, time in events:
        if key not in previous or time - previous[key] > gap:
            sessions[key] = sessions.get(key, 0) + 1
        previous[key] = time
    return sessions
```

For `[("a", 0), ("b", 2), ("a", 5), ("a", 11)]` with gap 5, the result is `{"a": 2, "b": 1}`. The event at 5 stays in the first A session because the rule says **more than** five. Expected time is O(n) and space O(u) for u distinct keys. Sorting unordered events adds O(n log n) time and storage for a sorted copy.

For occupancy, count logical intervals with a [sweep line]({{ '/dsa/greedy-intervals/sweep-and-room-assignment/' | relative_url }}). For snapshots, use [key reconciliation]({{ '/dsa/python/keyed-records/' | relative_url }}). For a resource being demoted at any time, use [heap plus current-state map]({{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}). State the unit of output, the ordering guarantee, and what happens on a tied timestamp before selecting the pass.
