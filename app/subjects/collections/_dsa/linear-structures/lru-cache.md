---
title: "Least recently used cache"
description: "Keep key lookup and eviction order synchronized."
chapter: "linear-structures"
order: 2
sequence: 322
level: "Core"
keywords: ["LRU","cache design","OrderedDict","doubly linked list"]
---

The least recently used (LRU) rule depends on what counts as a touch. Here a successful read or write makes the key most recent. A failed lookup leaves the order alone. `OrderedDict` offers constant-time expected key access and reordering.

```python
from collections import OrderedDict


class LRUCache:
    def __init__(self, capacity):
        if capacity < 0:
            raise ValueError("capacity must be nonnegative")
        self.capacity = capacity
        self.entries = OrderedDict()

    def get(self, key):
        if key not in self.entries:
            return -1
        self.entries.move_to_end(key)
        return self.entries[key]

    def put(self, key, value):
        self.entries[key] = value
        self.entries.move_to_end(key)
        if len(self.entries) > self.capacity:
            self.entries.popitem(last=False)
```

With capacity 2, insert A and B, read A, and insert C. B is evicted. Updating A also refreshes its position. Capacity zero evicts every write. Each operation takes expected O(1) time and storage is O(capacity). The miss sentinel assumes stored values distinguish a miss under the interview contract.

If asked to build the ordering manually, use a dict of key to list node and a doubly linked list with dummy endpoints. Every hit detaches and relinks one node, and eviction removes the oldest node from both structures. A singly linked list would also need the predecessor to detach an arbitrary node.
