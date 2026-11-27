---
title: "String matching & palindromes"
description: "Use prefix fallback for overlaps and center expansion for palindromes."
chapter: "math-bits-strings"
order: 3
sequence: 473
level: "Core"
keywords: ["KMP","Rabin Karp","rolling hash","longest palindromic substring","center expansion"]
---

Knuth–Morris–Pratt (KMP) stores the length of the longest proper prefix that also ends at each pattern position. When a mismatch arrives, reuse the longest viable shorter prefix. Reset to a proper prefix after a full match so overlapping matches survive.

```python
def match_positions(text, pattern):
    if not pattern:
        return list(range(len(text) + 1))

    prefix = [0] * len(pattern)
    matched = 0
    for i in range(1, len(pattern)):
        while matched and pattern[i] != pattern[matched]:
            matched = prefix[matched - 1]
        if pattern[i] == pattern[matched]:
            matched += 1
        prefix[i] = matched

    answer = []
    matched = 0
    for i, char in enumerate(text):
        while matched and char != pattern[matched]:
            matched = prefix[matched - 1]
        if char == pattern[matched]:
            matched += 1
        if matched == len(pattern):
            answer.append(i - len(pattern) + 1)
            matched = prefix[matched - 1]
    return answer
```

`match_positions("aaaa", "aa")` returns `[0, 1, 2]`. Every fallback reduces the matched length and each input step can increase it by at most one. Time is O(n + m) and auxiliary space O(m) beyond output.

For palindromes, expand around both odd centers (i, i) and even centers (i, i + 1). There are O(n) centers and O(n) expansions per center, so time is O(n²), with O(1) space when retaining only the best bounds. For many partition decisions, precompute [palindrome membership]({{ '/dsa/recursive-search/return-values-and-partitions/' | relative_url }}). Rolling hash is another substring tool, with collision checks when equality must be exact.
