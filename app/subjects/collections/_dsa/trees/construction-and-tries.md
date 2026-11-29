---
title: "Rebuild a binary tree from traversals"
description: "Use the next preorder value as the root and its inorder index as the split."
chapter: "trees"
order: 3
sequence: 363
level: "Core"
keywords: ["build tree preorder inorder"]
---

## Preorder root, inorder split

With unique values, the first unread preorder value is the root of the next subtree. Its inorder index divides the left and right intervals. Passing bounds avoids copying slices.

```python
def build_preorder_inorder(preorder, inorder_values):
    """Inputs are consistent and values are unique; uses TreeNode."""
    position = {value: i for i, value in enumerate(inorder_values)}
    next_root = 0

    def build(lo, hi):
        nonlocal next_root
        if lo >= hi:
            return None
        value = preorder[next_root]
        next_root += 1
        split = position[value]
        return TreeNode(value, build(lo, split), build(split + 1, hi))

    return build(0, len(inorder_values))
```

For preorder `[2, 1, 3]` and inorder `[1, 2, 3]`, the result has root 2 with children 1 and 3. Time is O(n), extra space O(n) for the index and stack. Use the `TreeNode` class from [tree traversals]({{ '/dsa/trees/traversals/' | relative_url }}).

For shared string prefixes, see [prefix tries]({{ '/dsa/trees/prefix-tries/' | relative_url }}).
