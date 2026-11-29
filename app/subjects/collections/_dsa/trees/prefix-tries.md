---
title: "Prefix tries & wildcard search"
description: "Share prefixes and keep a separate marker for a complete word."
chapter: "trees"
order: 4
sequence: 364
level: "Core"
keywords: ["Trie","Word Dictionary","Word Search II","wildcard search"]
---

A trie shares the path for common prefixes. A node can be both a complete word and the start of a longer word. For `.`, try every child.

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
