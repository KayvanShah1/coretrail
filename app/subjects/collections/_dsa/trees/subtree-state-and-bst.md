---
title: "Subtree state, LCA & BST bounds"
description: "Return a subtree summary and carry ancestor constraints through recursion."
chapter: "trees"
order: 2
sequence: 362
level: "Core"
keywords: ["diameter of binary tree","lowest common ancestor","validate BST","maximum path sum"]
---

## Tree diameter in edges

Compare the path through both children. Return only the longer branch to the parent, which can extend just 1 side.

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
```

**Time** `O(n)`. **Auxiliary space** `O(h)` for tree height `h`. For maximum path sum, add both profitable child branches to the candidate and return only the better branch.

## Lowest common ancestor

The lowest common ancestor (LCA) is the split point when both sides report a target. A target that is itself an ancestor is returned at its own call.

```python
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

**Time** `O(n)`. **Auxiliary space** `O(h)`. In a binary search tree (BST), compare both values with the current node and follow the same side until they split. The iterative search takes `O(h)` time and `O(1)` space.

## Validate a strict binary search tree

Carry ancestor bounds down the tree. Comparing only with the parent misses deep violations.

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

A value 4 anywhere below the left node of root 3 violates the ancestor bound, even if its immediate parent is smaller than 4. This check visits O(n) nodes with O(h) auxiliary space.
