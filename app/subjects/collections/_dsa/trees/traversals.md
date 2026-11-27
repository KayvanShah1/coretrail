---
title: "Tree traversal templates"
description: "Choose the traversal order from when a node becomes ready to process."
chapter: "trees"
order: 1
sequence: 361
level: "Core"
keywords: ["inorder","preorder","postorder","level order traversal"]
---

In preorder, handle a node before its children. In inorder, handle it between left and right. In postorder, children finish first. These are depth-first search (DFS) orders. Breadth-first search (BFS) groups nodes by depth.

```python
from collections import deque


class TreeNode:
    def __init__(self, value, left=None, right=None):
        self.value, self.left, self.right = value, left, right


def inorder(root):
    result, stack = [], []
    while stack or root:
        while root:
            stack.append(root)
            root = root.left
        root = stack.pop()
        result.append(root.value)
        root = root.right
    return result


def tree_levels(root):
    if root is None:
        return []
    queue, result = deque([root]), []
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.value)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)
    return result
```

For root 2 with children 1 and 3, inorder gives `[1, 2, 3]` and level order `[[2], [1, 3]]`. Both take O(n) time. DFS uses O(height) auxiliary space and BFS O(maximum width) beyond output. For iterative preorder, push right before left. For iterative postorder, mark an entry as expanded and process it when it reappears after its children. Inorder over a valid strict binary search tree yields ascending values.
