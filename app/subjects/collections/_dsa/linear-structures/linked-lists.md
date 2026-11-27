---
title: "Linked-list pointer patterns"
description: "Use dummy heads, saved next pointers, and fast/slow runners."
chapter: "linear-structures"
order: 1
sequence: 321
level: "Core"
keywords: ["reverse linked list","merge linked lists","Floyd cycle detection","reorder list"]
---

The snippets use singly linked `ListNode` objects. Reversal and merge reuse the existing nodes. With acyclic inputs, saving `next` before rewriting the current link prevents losing the unresolved suffix.

```python
class ListNode:
    def __init__(self, value=0, next_node=None):
        self.value = value
        self.next = next_node


def reverse_list(head):
    previous, node = None, head
    while node is not None:
        following = node.next
        node.next = previous
        previous, node = node, following
    return previous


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

Reversal takes O(n) time. Merge takes O(m + n) time. The cycle check takes O(n) over distinct nodes. All use O(1) auxiliary space. The fast and slow runners meet at an offset that is a multiple of the cycle length relative to the prefix distance. Moving a new runner from the head and the meeting runner at the same speed makes both reach the entry together.

To reorder a list from alternating ends, split at the middle, sever the first half, reverse the second, then weave them. To remove the kth from the end, use a dummy head and maintain a gap of k nodes so the trailing pointer ends at the predecessor.
