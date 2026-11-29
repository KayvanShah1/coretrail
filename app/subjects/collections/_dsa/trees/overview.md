---
title: "Trees & tries"
description: "Traverse by level, propagate subtree state, and index shared prefixes."
chapter: "trees"
order: 0
sequence: 360
level: "Chapter overview"
nav_title: "Overview"
---

A tree call can pass a bound downward, return a summary upward, or maintain a path. A trie instead stores one state per useful string prefix.

| Problem signal | Template to try |
|---|---|
| Visit by depth | Breadth-first level traversal |
| Combine child results | Postorder depth-first search |
| Exploit search tree order | Inorder traversal or ancestor bounds |
| Share dictionary prefixes | Trie, optionally with DFS |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/trees/traversals/' | relative_url }}">Tree traversal templates</a><span>Choose preorder, inorder, postorder, or level order.</span></li>
<li><a href="{{ '/dsa/trees/subtree-state-and-bst/' | relative_url }}">Subtree state, LCA &amp; BST bounds</a><span>Separate what a recursive call returns from what the answer needs.</span></li>
<li><a href="{{ '/dsa/trees/construction-and-tries/' | relative_url }}">Tree construction &amp; prefix tries</a><span>Rebuild a tree by indexed boundaries and share dictionary work across prefixes.</span></li>
<li><a href="{{ '/dsa/trees/element-symbol-segmentation/' | relative_url }}">Segment words into element symbols</a><span>Reuse a trie across a batch and recover every viable decomposition.</span></li>
</ul>
