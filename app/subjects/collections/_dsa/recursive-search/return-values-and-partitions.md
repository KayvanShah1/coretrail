---
title: "Return-value DFS & palindrome partitions"
description: "Memoize suffix decisions or preprocess palindrome tests."
chapter: "recursive-search"
order: 3
sequence: 343
level: "Core"
keywords: ["palindrome partitioning","Word Break II","return-value DFS","memoization"]
---

A boolean word-break call returns whether a suffix can be segmented. A sentence-producing call returns all completions for that suffix. Those results can be memoized without sharing a mutable path. For a partitioning task, a mutable path is useful when a complete output depends on all the pieces chosen so far.

```python
def word_break_sentences(text, words):
    dictionary = {word for word in words if word}
    limit = max(map(len, dictionary), default=0)
    memo = {len(text): [""]}

    def complete(start):
        if start not in memo:
            sentences = []
            for end in range(start + 1, min(len(text), start + limit) + 1):
                word = text[start:end]
                if word in dictionary:
                    for suffix in complete(end):
                        sentences.append(f"{word} {suffix}" if suffix else word)
            memo[start] = sentences
        return memo[start]

    return complete(0)
```

For `"catsanddog"` and words `["cat", "cats", "and", "sand", "dog"]`, return `["cat sand dog", "cats and dog"]`. At a suffix position, slicing and hashing candidate words of length at most L costs O(L²). Beyond dictionary construction and the O(nL²) checks, charge time and memory for the total text materialized across memo states. Many valid sentences can make that term exponential.

## Precompute palindrome membership

```python
def palindrome_partitions(text):
    n = len(text)
    palindrome = [[False] * n for _ in range(n)]
    for left in range(n - 1, -1, -1):
        for right in range(left, n):
            palindrome[left][right] = text[left] == text[right] and (
                right - left < 2 or palindrome[left + 1][right - 1]
            )

    result, path = [], []

    def visit(start):
        if start == n:
            result.append(path.copy())
            return
        for end in range(start, n):
            if palindrome[start][end]:
                path.append(text[start:end + 1])
                visit(end + 1)
                path.pop()

    visit(0)
    return result
```

For `"aab"` the partitions are `[["a", "a", "b"], ["aa", "b"]]`. Preprocessing is O(n²). The search takes O(n2ⁿ) in the worst case including copying and slicing, and uses O(n²) auxiliary space. Enumerating all outputs remains exponential on a string of identical letters. For **minimum cuts**, keep a best count per suffix and reuse the same palindrome table.
