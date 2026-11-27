---
title: "Knapsack, Coin Change & loop order"
description: "Match the loop direction to item reuse and the order of the counted outputs."
chapter: "dynamic-programming"
order: 2
sequence: 442
level: "Core"
keywords: ["Coin Change II","0/1 knapsack","unbounded knapsack","subset sum","Partition Equal Subset Sum"]
---

Coin Change II branches on the current denomination. Skip advances i. Take leaves i unchanged and reduces the amount. Memoization addresses repeated states. Bottom-up code makes combinations canonical with a coin-first loop.

```python
def coin_combinations(coins, amount):
    """Distinct positive denominations, nonnegative amount."""
    ways = [1] + [0] * amount
    for coin in coins:
        for subtotal in range(coin, amount + 1):
            ways[subtotal] += ways[subtotal - coin]
    return ways[amount]


def fewest_coins(coins, amount):
    unreachable = amount + 1
    best = [0] + [unreachable] * amount
    for subtotal in range(1, amount + 1):
        for coin in coins:
            if coin <= subtotal:
                best[subtotal] = min(best[subtotal], best[subtotal - coin] + 1)
    return -1 if best[amount] == unreachable else best[amount]


def subset_total(values, target):
    """Nonnegative values; each index is available once."""
    possible = [True] + [False] * target
    for value in values:
        for subtotal in range(target, value - 1, -1):
            possible[subtotal] |= possible[subtotal - value]
    return possible[target]
```

`coin_combinations([1, 2, 5], 5)` returns 4. Counting ordered sequences uses subtotal-first iteration, considering each coin as a last step. For `[1, 2]` and total 3 there are 2 combinations and 3 ordered sequences. In a 0/1 problem, descending capacity prevents a single index from feeding its own update. Thus `subset_total([2], 4)` is false. For equal partition, reject an odd total and call subset sum on half of an even total.

For n denominations or items and target A, complexity is O(nA + n + A) time and O(A + 1) extra space. A recursive coin memo uses O(nA) states plus recursion depth, which can reach O(n + A/min_coin).
