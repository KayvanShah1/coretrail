---
title: "LIS & stock trade reconstruction"
description: "Maintain an extendable frontier, then preserve choices when indices matter."
chapter: "dynamic-programming"
order: 4
sequence: 444
level: "Core"
keywords: ["Longest Increasing Subsequence","LIS tails","best two stock trades","return trades","stock DP"]
---

## Smallest tail by length

A smaller last value makes a subsequence of the same length at least as extendable. Keep one best tail per length. Replacing a tail preserves shorter and longer options because each entry tracks a separate length.

```python
def lis_length(values):
    tails = []
    for value in values:
        lo, hi = 0, len(tails)
        while lo < hi:
            mid = (lo + hi) // 2
            if tails[mid] < value:
                lo = mid + 1
            else:
                hi = mid
        if lo == len(tails):
            tails.append(value)
        else:
            tails[lo] = value
    return len(tails)
```

On `[10, 1, 2, 3, 4]`, the answer is 4. A single greedy subsequence can get stuck at 10. Time is O(n log(n + 1)) and space O(n). Use upper bound for the nondecreasing variant. For reconstruction, keep the index for each tail and the predecessor of each chosen index. The O(n²) baseline stores the longest length ending at each index.

## Two strictly ordered trades

For exactly two positive-profit trades, store the best trade in each prefix and each suffix. For every split, combine indices from opposite sides.

```python
def best_two_positive_trades(prices):
    n = len(prices)
    if n < 4:
        return None
    left, right = [None] * n, [None] * n

    low = 0
    for sell in range(1, n):
        profit = prices[sell] - prices[low]
        left[sell] = left[sell - 1]
        if profit > 0 and (left[sell] is None or profit > left[sell][0]):
            left[sell] = profit, low, sell
        if prices[sell] < prices[low]:
            low = sell

    high = n - 1
    for buy in range(n - 2, -1, -1):
        profit = prices[high] - prices[buy]
        right[buy] = right[buy + 1]
        if profit > 0 and (right[buy] is None or profit > right[buy][0]):
            right[buy] = profit, buy, high
        if prices[buy] > prices[high]:
            high = buy

    best = None
    for split in range(1, n - 2):
        first, second = left[split], right[split + 1]
        if first and second:
            profit = first[0] + second[0]
            if best is None or profit > best[0]:
                best = profit, first[1:], second[1:]
    return best
```

For `[100, 120, 150, 90, 80, 130, 40, 200, 180, 190]`, the answer is `(210, (0, 2), (6, 7))`. Time and auxiliary space are O(n). The split enforces `buy1 < sell1 < buy2 < sell2`. A profit-only at-most-two version can keep four rolling states. If exact two trades can lose money, initialize and combine states that allow negative profits.
