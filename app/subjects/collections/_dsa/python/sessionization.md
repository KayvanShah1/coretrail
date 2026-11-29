---
title: "Count sessions in an event stream"
description: "Keep the previous timestamp for each key and count gaps that start a new session."
chapter: "python"
order: 4
sequence: 154
level: "Core"
keywords: ["sessionization Python","session counts","per-key state","ordered events"]
---

Start a new session on the first event for a key, or when its gap from the previous event exceeds the threshold. On a time-ordered stream, keep the last timestamp for each key.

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

For `[("a", 0), ("b", 2), ("a", 5), ("a", 11)]` with gap 5, the result is `{"a": 2, "b": 1}`. The event at 5 stays in the first session for `a` because the gap must exceed 5. Expected time is O(n) and space O(u) for u distinct keys. Sorting unordered events adds O(n log n) time and storage for a sorted copy.

For unordered input, sort by key and timestamp. For an event problem with a different output, compare [stream and event patterns]({{ '/dsa/patterns/stream-and-event-patterns/' | relative_url }}).
