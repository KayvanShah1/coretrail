---
title: "Trees & tries"
description: "Traverse by level, propagate subtree state, and index shared prefixes."
chapter: "trees"
order: 0
sequence: 360
level: "Chapter overview"
nav_title: "Overview"
---

Pass ancestor bounds down. Send subtree heights up. Use a trie when several words share a prefix.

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
<li><a href="{{ '/dsa/trees/construction-and-tries/' | relative_url }}">Rebuild a binary tree from traversals</a><span>Take the next preorder root and split at its inorder position.</span></li>
<li><a href="{{ '/dsa/trees/prefix-tries/' | relative_url }}">Prefix tries &amp; wildcard search</a><span>Share prefixes and mark terminal words.</span></li>
<li><a href="{{ '/dsa/trees/element-symbol-segmentation/' | relative_url }}">Segment words into element symbols</a><span>Reuse a trie across a batch and recover every viable decomposition.</span></li>
</ul>
