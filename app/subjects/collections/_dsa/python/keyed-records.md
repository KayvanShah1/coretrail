---
title: "Group records & reconcile snapshots"
description: "Aggregate inputs by key, resolve duplicates, and diff two indexed snapshots."
chapter: "python"
order: 2
sequence: 152
level: "Core"
keywords: ["Python group by","snapshot diff","record reconciliation","latest by key"]
---

Group by the identity the result needs. Aggregating events by customer yields one bucket per customer. Comparing two snapshots by customer requires one version per customer in each snapshot. Decide how duplicate records and ties are resolved first.

```python
from collections import defaultdict


def sum_by_key(events):
    totals = defaultdict(int)
    for key, amount in events:
        totals[key] += amount
    return dict(totals)


def reconcile_snapshots(before, after):
    """Each snapshot contains unique (key, value) pairs."""
    old, new = dict(before), dict(after)
    added = new.keys() - old.keys()
    removed = old.keys() - new.keys()
    changed = {key for key in old.keys() & new.keys() if old[key] != new[key]}
    return added, removed, changed
```

For `[(1, "A"), (2, "B")]` and `[(1, "C"), (3, "D")]`, the result is `({3}, {2}, {1})`. Expected time and space are O(n + m) for the two snapshot indexes. For ordered replay, use a second pass or sort the emitted changes and include that cost. If repeated keys are possible, define a version comparison or reject conflicting rows. Converting directly to a dict uses the last supplied value.

For latest-by-key, scan once, compare each candidate's `(timestamp, sequence)` to the current winner, and replace only when higher. A meaningful secondary key lets independent runs make the same decision.
