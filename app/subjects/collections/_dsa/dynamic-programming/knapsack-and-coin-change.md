---
title: "Knapsack, Coin Change & loop order"
description: "Match the loop direction to item reuse and the order of the counted outputs."
chapter: "dynamic-programming"
order: 2
sequence: 442
level: "Core"
keywords: ["Coin Change II","0/1 knapsack","unbounded knapsack","subset sum","Partition Equal Subset Sum"]
---

| Goal | Loop order |
|---|---|
| Count combinations with reusable coins | Coin first, subtotal upward |
| Count ordered sequences | Subtotal first, try each last coin |
| Fewest reusable coins | Subtotal first, minimize over last coins |
| Reach a target with each item used at most once | Item first, subtotal downward |

## Coin Change II: count combinations

Coin loop first. `1 + 2` and `2 + 1` count once. Scan subtotals upward to reuse the coin.

```python
def coin_combinations(coins, amount):
    """Distinct positive denominations, nonnegative amount."""
    ways = [1] + [0] * amount
    for coin in coins:
        for subtotal in range(coin, amount + 1):
            ways[subtotal] += ways[subtotal - coin]
    return ways[amount]
```

`coin_combinations([1, 2, 5], 5)` returns `4`. With `[1, 2]` and target `3` there are 2 combinations and 3 ordered sequences. For ordered sequences, subtotal first lets each coin be the last step.

To recall the top-down version, memoize `(coin_index, remaining)`. Skipping advances the index. Taking reduces the amount and keeps the same index. With `n` coins and amount `A`, this uses up to `O(nA)` memo states for positive `A`, plus stack depth `O(n + A / min_coin)`.

## Minimum coins

Try each coin as the last step. Return `-1` when the amount is unreachable.

```python
def fewest_coins(coins, amount):
    unreachable = amount + 1
    best = [0] + [unreachable] * amount
    for subtotal in range(1, amount + 1):
        for coin in coins:
            if coin <= subtotal:
                best[subtotal] = min(best[subtotal], best[subtotal - coin] + 1)
    return -1 if best[amount] == unreachable else best[amount]
```

## 0/1 subset sum

Scan downward so an item cannot feed its own update. `subset_total([2], 4)` is `False`. For equal partition, reject an odd total and target half of an even total.

```python
def subset_total(values, target):
    """Nonnegative values; each index is available once."""
    possible = [True] + [False] * target
    for value in values:
        for subtotal in range(target, value - 1, -1):
            possible[subtotal] |= possible[subtotal - value]
    return possible[target]
```

**Time** `O(nA + n + A)` for these scans, with `n` items or denominations and target `A`. **Auxiliary space** `O(A + 1)`.
