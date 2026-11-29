---
title: "Array transformations & successors"
description: "Reuse prefix and suffix state and find the next lexicographic arrangement."
chapter: "patterns"
order: 3
sequence: 483
level: "Core"
keywords: ["Product of Array Except Self","Next Permutation","prefix suffix products","lexicographic successor"]
---

These 2 array problems both scan from the right, with different jobs for the suffix.

| Goal | What the suffix gives you |
|---|---|
| [Product of Array Except Self]({{ '/dsa/sequences/prefix-sums/' | relative_url }}#product-of-array-except-self) | The product strictly to the right of each index. Multiply it by the prefix stored at that index. |
| [Next permutation]({{ '/dsa/sequences/next-permutation/' | relative_url }}) | The descending run where you find the smallest possible successor for the pivot. Reverse the remainder. |

For maximum product over a **contiguous** subarray, track both ends of the product range in [rolling states]({{ '/dsa/dynamic-programming/state-and-rolling-storage/' | relative_url }}).
