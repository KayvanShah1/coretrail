---
title: "Container costs & record ordering"
description: "Compare Python operation costs, stable sort keys, and copy behavior."
chapter: "python"
order: 1
sequence: 151
level: "Core"
keywords: ["Python interview","list slicing","stable sort","deque complexity"]
---

| Operation | Expected or worst documented cost to use in an interview |
|---|---|
| List index or replace | O(1) |
| List append or pop from the end | Amortized O(1) for append, O(1) to pop the last position |
| List insert or pop near the front | O(n) shifting |
| Slice k elements | O(k) time and a new list of references |
| Dict/set lookup and insert | Expected O(1) with typical hashing |
| Deque append or pop at either end | O(1) |
| Sort n records with constant-cost keys and comparisons | O(n log n) worst case |

A shallow copy shares nested objects. Use `[[0] * cols for _ in range(rows)]` for independent grid rows. With `[[0] * cols] * rows`, writing one row changes every alias.

```python
def rank_records(records):
    """Records are (name, score); break tied scores by name."""
    return sorted(records, key=lambda row: (-row[1], row[0]))
```

Python's sort is stable, so equal keys keep their input order. The explicit secondary key controls the names among tied scores. `rank_records([("B", 5), ("A", 5), ("C", 3)])` puts A before B. Reading a result requires knowing whether order came from the input, a key, or the test contract. Time is O(n log n) and extra space is O(n), including the sorted copy.
