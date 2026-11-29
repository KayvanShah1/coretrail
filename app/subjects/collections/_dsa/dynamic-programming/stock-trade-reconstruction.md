---
title: "Reconstruct 2 stock trades"
description: "Return the profit and both buy/sell index pairs in strict order."
chapter: "dynamic-programming"
order: 5
sequence: 445
level: "Core"
keywords: ["best two stock trades","return trades","stock DP"]
---

Return exactly 2 positive-profit trades with `buy1 < sell1 < buy2 < sell2`. Keep the best trade on each side of a split, including its indices.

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

For `[100, 120, 150, 90, 80, 130, 40, 200, 180, 190]`, the answer is `(210, (0, 2), (6, 7))`. **Time and auxiliary space** `O(n)`. To return only profit with at most 2 trades, keep 4 rolling states. For exactly 2 trades that can lose money, allow negative profits in the states.
