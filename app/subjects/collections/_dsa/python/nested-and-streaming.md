---
title: "Nested records, parsing & streaming"
description: "Walk nested inputs and parse sorted event streams with bounded state."
chapter: "python"
order: 3
sequence: 153
level: "Core"
keywords: ["flatten nested list","streaming Python","generator","CSV parsing","nested records"]
---

A nested list can be flattened with one iterator per active level. Keeping an iterator makes the walk lazy and avoids copying every unprocessed sibling to a stack.

```python
import csv


def flatten_lists(values):
    pending = [iter(values)]
    while pending:
        try:
            value = next(pending[-1])
        except StopIteration:
            pending.pop()
            continue
        if isinstance(value, list):
            pending.append(iter(value))
        else:
            yield value


def csv_rows(lines):
    for row in csv.reader(lines, strict=True):
        if len(row) != 2:
            raise ValueError("expected a name and a quantity")
        name, quantity = row
        yield name, int(quantity)
```

`list(flatten_lists([1, [2, [], [3]], "ab"]))` returns `[1, 2, 3, "ab"]`. The walk assumes acyclic nested lists and uses O(depth) extra space, O(n) time over visited items and list containers. Iterating `csv_rows(['"A,B",2'])` yields `("A,B", 2)`. Splitting on a comma would split the quoted field. The parser costs O(total input characters) time and buffers at most the current record, apart from the iterable supplied by the caller.

For a streaming deduplication or grouped aggregate, name what expires. An iterator avoids loading the input, but an exact set of all distinct keys can still grow with the stream.
