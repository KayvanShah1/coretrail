---
title: "Linked-list pointer patterns"
description: "Use dummy heads, saved next pointers, and fast/slow runners."
chapter: "linear-structures"
order: 1
sequence: 321
level: "Core"
keywords: ["reverse linked list","merge linked lists","Floyd cycle detection","reorder list"]
---

The templates share this singly linked node. Reverse and merge reuse existing nodes.

```python
class ListNode:
    def __init__(self, value=0, next_node=None):
        self.value = value
        self.next = next_node
```

## Reverse an acyclic list

Save `node.next` before changing it. Otherwise the rest of the list is lost.

```python
def reverse_list(head):
    previous, node = None, head
    while node is not None:
        following = node.next
        node.next = previous
        previous, node = node, following
    return previous
```

**Time** `O(n)`. **Auxiliary space** `O(1)`.

## Merge 2 sorted lists

Use a dummy node to handle the first append like every later append. The input lists must be disjoint and acyclic.

```python
def merge_lists(first, second):
    """Merge two disjoint, ascending acyclic lists in place."""
    dummy = tail = ListNode()
    while first is not None and second is not None:
        if first.value <= second.value:
            tail.next, first = first, first.next
        else:
            tail.next, second = second, second.next
        tail = tail.next
    tail.next = first if first is not None else second
    return dummy.next
```

**Time** `O(m + n)`. **Auxiliary space** `O(1)`.

## Find the cycle entry with Floyd’s algorithm

The fast and slow pointers meet inside the cycle. Move a new pointer from the head and the meeting pointer at the same speed. Their distances to the entry match modulo the cycle length.

```python
def cycle_entry(head):
    slow = fast = head
    while fast is not None and fast.next is not None:
        slow, fast = slow.next, fast.next.next
        if slow is fast:
            seeker = head
            while seeker is not slow:
                seeker, slow = seeker.next, slow.next
            return seeker
    return None
```

**Time** `O(n)` over distinct nodes. **Auxiliary space** `O(1)`.

## Reorder or remove a node

To reorder from alternating ends, split at the middle, sever the first half, reverse the second, then weave them. To remove the kth from the end, use a dummy head and keep a gap of `k` nodes so the trailing pointer stops at the predecessor.
