---
title: "Linked lists, stacks, queues & heaps"
description: "Track ordering, expiration, and priorities with the right structure."
chapter: "linear-structures"
order: 0
sequence: 320
level: "Chapter overview"
nav_title: "Overview"
---

Each frontier has a removal rule. A linked list exposes adjacency, a stack holds unresolved work, a deque expires entries from the front, and a heap exposes the current best candidate.

| Problem signal | Template to try |
|---|---|
| Rewrite neighboring nodes | Dummy head and pointer rewiring |
| Match or resolve the newest outstanding item | Stack |
| Find a best item in a moving window | Monotonic deque |
| Pick the next ranked candidate | Heap |

## In this chapter

<ul class="topic-list">
<li><a href="{{ '/dsa/linear-structures/linked-lists/' | relative_url }}">Linked-list pointer patterns</a><span>Reverse, merge, and find a cycle without losing links.</span></li>
<li><a href="{{ '/dsa/linear-structures/lru-cache/' | relative_url }}">Least recently used cache</a><span>Combine indexed keys and access order.</span></li>
<li><a href="{{ '/dsa/linear-structures/stacks-and-deques/' | relative_url }}">Stacks, monotonic stacks &amp; deques</a><span>Preserve the next unfinished item or undominated index.</span></li>
<li><a href="{{ '/dsa/linear-structures/heaps/' | relative_url }}">Heaps, top k &amp; streaming median</a><span>Maintain a bounded heap or one heap for each half.</span></li>
<li><a href="{{ '/dsa/linear-structures/lazy-heap-updates/' | relative_url }}">Mutable priorities &amp; lazy deletion</a><span>Treat the latest version of a record as authoritative.</span></li>
</ul>
