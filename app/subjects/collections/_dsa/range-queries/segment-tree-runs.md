---
title: "Segment trees & custom merges"
description: "Store and merge the exact boundary state needed after a point update."
chapter: "range-queries"
order: 3
sequence: 463
level: "Core"
keywords: ["segment tree","Longest Substring of One Repeating Character","custom merge","point update"]
mermaid: true
---

After replacing a character, rebuild only its ancestors. The **crossing run** is the left suffix plus the right prefix when their characters match.

{% capture diagram_code %}
flowchart LR
accTitle: Segment tree merge
L["Left abb: suffix bb (2)"] --> P["Parent abbbc: best run 3"]
R["Right bc: prefix b (1)"] --> P
{% endcapture %}
{% capture diagram_fallback %}
The left suffix is bb and the right prefix is b. Their characters match, so the parent considers the crossing run bbb of length 3. An update to either child recomputes the parent.
{% endcapture %}
{% include diagram.html title="Merging the longest equal-character run" code=diagram_code fallback=diagram_fallback caption=true %}

Each node stores its length, first and last characters, equal prefix and suffix lengths, and best run.

```python
def longest_runs_after_updates(text, updates):
    """Nonempty text; updates are (valid index, replacement character)."""
    def leaf(char):
        return (1, char, char, 1, 1, 1)

    def merge(left, right):
        if left is None:
            return right
        if right is None:
            return left
        n, first, last, prefix, suffix, best = left
        m, start, end, pref, suff, peak = right
        if last != start:
            return (n + m, first, end, prefix, suff, max(best, peak))
        return (
            n + m,
            first,
            end,
            n + pref if prefix == n else prefix,
            m + suffix if suff == m else suff,
            max(best, peak, suffix + pref),
        )

    size = 1
    while size < len(text):
        size *= 2
    tree = [None] * (2 * size)
    for i, char in enumerate(text):
        tree[size + i] = leaf(char)
    for node in range(size - 1, 0, -1):
        tree[node] = merge(tree[2 * node], tree[2 * node + 1])

    result = []
    for i, char in updates:
        node = size + i
        tree[node] = leaf(char)
        while node > 1:
            node //= 2
            tree[node] = merge(tree[2 * node], tree[2 * node + 1])
        result.append(tree[1][-1])
    return result
```

Starting with `"babacc"`, changes `[(1, "b"), (3, "b")]` return `[3, 4]`. Extend the combined prefix only when the left child is entirely one run, and the suffix only when the right child is entirely one run. The tree preserves left-to-right order because this merge has distinct left and right roles.

Build takes O(n) time and space. A point update repairs O(log(n + 1)) nodes and the whole-string result is at the root. In a general range-query template, merge the ordered summaries of O(log(n + 1)) disjoint segments. A sum or minimum uses a simpler summary, while lazy propagation is a further variant for updating entire ranges.
