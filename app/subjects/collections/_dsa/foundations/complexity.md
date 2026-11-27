---
title: "Time & space complexity"
description: "Derive bounds from the operations, live state, and output."
chapter: foundations
order: 2
sequence: 102
level: "Core"
keywords: ["Big-O","amortized complexity","auxiliary space","output-sensitive complexity"]
aliases: ["time complexity","space complexity"]
---

## Count what actually repeats

Use a variable for each independent dimension. A graph can have V vertices and E edges. A grid can have R rows and C columns. If a feasibility test scans n items and binary search performs O(log W) checks, total time is O(n log W).

| Shape | How to count the work |
|---|---|
| Two indices that only move forward | Total movement of both indices, even when one loop is nested in another |
| Recursion with repeated states | Distinct states × transitions per state, plus setup and reconstruction |
| Sorting followed by a scan | Sort cost + scan cost |
| Returning every match | Core work + number and size of emitted results |
| Building a growing Python list | Amortized append cost across all appends |

## Space is peak live storage

Track the recursion stack, helper data, and output explicitly. A depth-first traversal of a tree uses O(h) call-stack space. A skewed tree can have h = n. Copying a slice of k elements takes O(k) time and space. Calling `list.pop(0)` on a list of length k shifts up to k − 1 references, so queue operations can dominate an otherwise linear traversal.

## Derive a useful bound

For [sliding windows]({{ '/dsa/sequences/sliding-windows/' | relative_url }}), the inner loop advances the left index. It can advance at most n times over the entire scan. The two index movements therefore cost O(n) in total. Any frequency map takes space proportional to the number of distinct elements it retains.

When describing a dictionary solution, distinguish its expected lookup cost from a worst-case guarantee. When describing a recursive solution, name the maximum path length and any memo table separately.
