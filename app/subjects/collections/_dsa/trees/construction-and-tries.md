---
title: "Tree construction & prefix tries"
description: "Rebuild binary trees by index boundaries and share overlapping word prefixes."
chapter: "trees"
order: 3
sequence: 363
level: "Core"
keywords: ["build tree preorder inorder","Trie","Word Dictionary","Word Search II"]
---

## Rebuild from traversal constraints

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

## Search a trie with a wildcard

```python
class WordTrie:
    def __init__(self):
        self.root = {}
        self.end = object()

    def add(self, word):
        node = self.root
        for char in word:
            node = node.setdefault(char, {})
        node[self.end] = True

    def starts_with(self, prefix):
        node = self.root
        for char in prefix:
            node = node.get(char)
            if node is None:
                return False
        return True

    def matches(self, pattern):
        def visit(node, i):
            if i == len(pattern):
                return self.end in node
            if pattern[i] == ".":
                return any(visit(child, i + 1) for key, child in node.items() if key is not self.end)
            child = node.get(pattern[i])
            return child is not None and visit(child, i + 1)

        return visit(self.root, 0)
```

Adding `"bad"` gives a match for `".ad"` and prefix `"ba"`, while full word `"ba"` fails. Insert and prefix lookup cost O(L), assuming expected constant-time dict operations. Wildcard cost follows the number of trie nodes and edge choices explored, with O(pattern length) stack space. In Word Search II, the trie restricts the [grid backtracking]({{ '/dsa/recursive-search/combinations-and-boards/' | relative_url }}) branch to prefixes shared by at least one target word.

Use [element-symbol segmentation]({{ '/dsa/trees/element-symbol-segmentation/' | relative_url }}) to reuse the trie across words and recover viable decompositions.
