---
title: "Segment words into element symbols"
description: "Reuse a trie across words and reconstruct one or all valid symbol sequences."
chapter: "trees"
order: 5
sequence: 365
level: "Intermediate"
keywords: ["periodic table word segmentation","element symbols","trie batch segmentation","word break","enumerate decompositions"]
interview_queries: ["form a word from periodic table symbols","reuse the dictionary across thousands of words"]
references: [{"title":"NIST Periodic Table of the Elements","url":"https://www.nist.gov/pml/periodic-table-elements"},{"title":"LeetCode Word Break II","url":"https://leetcode.com/problems/word-break-ii/"}]
mermaid: true
---

Split an ASCII word into reusable 1- or 2-letter symbols. Match case-insensitively and return the vocabulary’s spelling.

{% capture diagram_code %}
flowchart LR
accTitle: Element-symbol paths
A["Offset 0"] -->|C| B["Offset 1"]
A -->|Co| C["Offset 2"]
B -->|O| C
C -->|Ne| D["Offset 4"]
{% endcapture %}
{% capture diagram_fallback %}
With C, O, Co, and Ne, the offsets 0 → 1 → 2 → 4 spell C + O + Ne. The offsets 0 → 2 → 4 spell Co + Ne.
{% endcapture %}
{% include diagram.html title="Two ways to spell cone" code=diagram_code fallback=diagram_fallback caption=true %}

Return 1 viable path or enumerate them all.

## Identify the repeated choice

Try tokens that start at the current index. The rest depends only on the next index. For 1- or 2-letter tokens, a shared set and memoized depth-first search (DFS) do constant expected work per index. Choosing the shortest match greedily can fail. With only `["C", "Co", "Ne"]`, choosing C first leaves no valid suffix, while Co succeeds.

## Batch follow-up: build the prefix trie once

Store the trie across words. For each word, walk it from every position, keeping only matches whose remaining suffix can be segmented. Working from right to left makes those suffix decisions available. Recover one answer greedily from these viable choices or enumerate all paths through them.

```python
class ElementSegmenter:
    def __init__(self, symbols):
        self.root = {}
        for symbol in symbols:
            spelling = symbol.lower()
            if len(spelling) not in (1, 2) or not symbol.isascii() or not symbol.isalpha():
                raise ValueError("expected a one- or two-letter ASCII symbol")
            node = self.root
            for char in spelling:
                node = node.setdefault(char, {})
            node.setdefault("", symbol)

    def _choices(self, word):
        n = len(word)
        choices = [[] for _ in range(n + 1)]
        for start in range(n - 1, -1, -1):
            node = self.root
            for end in range(start, min(start + 2, n)):
                node = node.get(word[end])
                if node is None:
                    break
                symbol = node.get("")
                following = end + 1
                if symbol is not None and (following == n or choices[following]):
                    choices[start].append((following, symbol))
        return choices

    def one(self, word):
        choices = self._choices(word.lower())
        end = len(choices) - 1
        if end and not choices[0]:
            return None

        result = []
        position = 0
        while position < end:
            position, symbol = choices[position][0]
            result.append(symbol)
        return tuple(result)

    def segment_words(self, words):
        for word in words:
            yield word, self.one(word)

    def all(self, word):
        choices = self._choices(word.lower())
        end = len(choices) - 1
        path = []
        stack = [(0, 0)]
        while stack:
            position, next_choice = stack[-1]
            if position == end:
                yield tuple(path)
            elif next_choice < len(choices[position]):
                following, symbol = choices[position][next_choice]
                stack[-1] = (position, next_choice + 1)
                path.append(symbol)
                stack.append((following, 0))
                continue
            stack.pop()
            if stack:
                path.pop()
```

With the 4 symbols above, `list(segmenter.all("cOnE"))` gives both decompositions. `segmenter.one("xyz")` is `None`, and the empty word has one empty decomposition. The trie accepts its supplied vocabulary as authoritative. Length and letter checks validate format only. If the task asks whether an input token is a real element symbol, check membership in a curated list.

Building the trie takes expected O(S) time and O(S) space for S characters across the input vocabulary. With the 2-letter cap, one word of length n takes expected O(n) time and O(n) auxiliary space. The batch iterator retains only one word's working state at a time. Enumerating every decomposition adds time proportional to the total number of symbols emitted. The generator uses O(n) working space and avoids Python recursion depth. With arbitrary token lengths up to L, scanning the trie from each start can take O(nL) time in the worst case, and storing every viable transition can use O(nL) space.

Compare [prefix tries]({{ '/dsa/trees/prefix-tries/' | relative_url }}) for vocabulary reuse and [return-value DFS]({{ '/dsa/recursive-search/return-values-and-partitions/' | relative_url }}) for sentence construction with memoization.
