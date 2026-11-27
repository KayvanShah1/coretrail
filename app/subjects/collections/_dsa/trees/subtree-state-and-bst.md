---
title: "Subtree state, LCA & BST bounds"
description: "Return a subtree summary and carry ancestor constraints through recursion."
chapter: "trees"
order: 2
sequence: 362
level: "Core"
keywords: ["diameter of binary tree","lowest common ancestor","validate BST","maximum path sum"]
---

## Return one branch, compare two

A diameter may pass through a node and use both child heights. Its parent can extend only one of those branches. Here diameter is measured in edges.

```python
def diameter(root):
    longest = 0

    def height(node):
        nonlocal longest
        if node is None:
            return -1
        left, right = height(node.left), height(node.right)
        longest = max(longest, left + right + 2)
        return 1 + max(left, right)

    height(root)
    return longest


def lowest_common_ancestor(root, first, second):
    """Both target nodes are present; compare identity."""
    if root is None or root is first or root is second:
        return root
    left = lowest_common_ancestor(root.left, first, second)
    right = lowest_common_ancestor(root.right, first, second)
    if left is not None and right is not None:
        return root
    return left if left is not None else right
```

Both are O(n) time and O(h) stack space for height h. The lowest common ancestor (LCA) is the split point when calls from both sides report a target. A target that is itself an ancestor is returned at its own call. In a binary search tree (BST), compare the two values with the current node to choose just one side until they split. That version takes O(h) time and O(1) space iteratively.

```python
def is_strict_bst(root):
    stack = [(root, None, None)]
    while stack:
        node, lower, upper = stack.pop()
        if node is None:
            continue
        value = node.value
        if lower is not None and value <= lower:
            return False
        if upper is not None and value >= upper:
            return False
        stack.append((node.right, value, upper))
        stack.append((node.left, lower, value))
    return True
```

A value 4 anywhere below the left node of root 3 violates the ancestor bound, even if its immediate parent is smaller than 4. This check visits O(n) nodes with O(h) auxiliary space. For maximum path sum, the same diameter pattern compares both profitable child branches while returning only the better single branch.
