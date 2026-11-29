---
title: "Stone Game II"
description: "Use the remaining suffix and the opponent’s best share to score each move."
chapter: "dynamic-programming"
order: 7
sequence: 447
level: "Core"
keywords: ["Stone Game II","game DP","minimax","suffix sum"]
---

Take `1` to `2m` piles from the front. For the next turn, set `m = max(m, taken)`. Start at `m = 1`. The current player gets the remaining total minus the opponent’s best share.

```python
def stone_game_ii(piles):
    """Pile sizes are positive."""
    n = len(piles)
    suffix = [0] * (n + 1)
    for i in range(n - 1, -1, -1):
        suffix[i] = suffix[i + 1] + piles[i]
    memo = {}

    def share(i, m):
        if i + 2 * m >= n:
            return suffix[i]
        state = (i, m)
        if state not in memo:
            opponent = min(share(i + take, max(m, take)) for take in range(1, 2 * m + 1))
            memo[state] = suffix[i] - opponent
        return memo[state]

    return share(0, 1)
```

`[2, 7, 9, 4, 4]` gives 10. A call returns the best share for whoever moves next. The players divide a fixed remaining suffix, so maximizing the current share minimizes the opponent's share. There are O(n²) states and O(n) transitions per state, for O(n³) time and O(n²) space including the memo.

For the interval pattern that chooses a last action, see [Burst Balloons]({{ '/dsa/dynamic-programming/interval-and-game-dp/' | relative_url }}).
