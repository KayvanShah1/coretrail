---
title: "Horizontal equal-area cut"
description: "Find the first balancing height by continuous bisection or an exact edge sweep."
chapter: "search"
order: 6
sequence: 306
level: "Intermediate"
keywords: ["equal area cut","continuous binary search","bisection tolerance","Separate Squares","sweep interpolation"]
interview_queries: ["how do I divide square area in half","find the lowest balancing height"]
references: [{"title":"LeetCode Separate Squares I","url":"https://leetcode.com/problems/separate-squares-i/"},{"title":"LeetCode Separate Squares II","url":"https://leetcode.com/problems/separate-squares-ii/"}]
mermaid: true
---

Count each square’s area, including any overlap. Return the lowest height with half the total area below it. The input is nonempty, with positive sides and possibly negative heights.

| Squares `(bottom, side)` | Heights that balance | Return |
|---|---|---|
| `[(0, 2), (4, 2)]` | `[2, 4]` | `2` |

{% capture diagram_code %}
flowchart LR
accTitle: Equal-area plateau
A["0 ≤ y ≤ 2: area rises 0 to 4"] --> B["2 ≤ y ≤ 4: area stays 4"] --> C["4 ≤ y ≤ 6: area rises 4 to 8"]
{% endcapture %}
{% capture diagram_fallback %}
The square at heights 0 to 2 adds 4 units of area. No square crosses the gap from 2 to 4, so the area below stays at half the total. The lowest balancing height is 2.
{% endcapture %}
{% include diagram.html title="Area below the cut is flat in the gap" code=diagram_code fallback=diagram_fallback caption=true %}

At height `y`, a square with bottom `b` and side `s` contributes `s * min(s, max(0, y - b))`. The sum never decreases, so search for the first height where `2 * area_below(y) >= total`.

## Bisection within a tolerance

Keep the low bound below the target and the high bound feasible. On equality, move the right bound leftward. Stop when the height bracket fits the tolerance or the midpoint rounds to an endpoint.

```python
from math import isfinite


def equal_area_cut_bisect(squares, eps=1e-7):
    """squares contains (bottom, side) pairs with positive sides."""
    if not isfinite(eps) or eps <= 0:
        raise ValueError("eps must be positive and finite")

    origin = min(bottom for bottom, _ in squares)
    lo = 0.0
    hi = float(max(bottom - origin + side for bottom, side in squares))
    total = sum(side * side for _, side in squares)
    while hi - lo > eps:
        mid = lo + (hi - lo) / 2
        if mid == lo or mid == hi:
            break
        below = sum(
            side * min(side, max(0, mid - (bottom - origin)))
            for bottom, side in squares
        )
        if 2 * below >= total:
            hi = mid
        else:
            lo = mid
    return origin + hi
```

For `[(0, 2), (3, 1)]`, half the total is 2.5. Inside the first square the area below is `2 * y`, so the cut is at 1.25. Shifting the origin improves the comparison when coordinates have a large shared offset. A floating-point result can still round when translated back. Use an exact representation when the requested precision is below the spacing of representable heights.

If the starting width W exceeds eps, there are O(log(W / eps)) checks. Including setup, time is O(n · (1 + log(1 + W / eps))) and auxiliary space is O(1). For the stopping rule and an initially unknown upper bound, see [unknown bounds and precision]({{ '/dsa/search/unknown-bounds-and-precision/' | relative_url }}).

## Exact edge sweep

Between consecutive square edges, the sum of active side lengths is constant. Area increases by that width times the height change. Sort the edge heights, sweep to the first band that reaches half, and interpolate inside it. With integer input the fractional height can be returned exactly.

```python
from fractions import Fraction


def equal_area_cut_sweep(squares):
    """squares contains integer (bottom, side) pairs with positive sides."""
    width_changes = {}
    total = 0
    for bottom, side in squares:
        top = bottom + side
        total += side * side
        width_changes[bottom] = width_changes.get(bottom, 0) + side
        width_changes[top] = width_changes.get(top, 0) - side

    heights = sorted(width_changes)
    previous = heights[0]
    width = below = 0
    for height in heights:
        band_area = width * (height - previous)
        if width and 2 * (below + band_area) >= total:
            return previous + Fraction(total - 2 * below, 2 * width)
        below += band_area
        width += width_changes[height]
        previous = height
    raise AssertionError("positive area must have a balancing height")
```

Test the accumulated area before applying the events at the next height. Using `>=` returns the start of a balancing plateau when the preceding band reaches the target exactly. Sorting up to 2n event heights takes O(n log(n + 1)) time and O(n) auxiliary space, independent of the height span and tolerance in the usual arithmetic-operation model.

If overlaps count once, each active band needs the **union length** of its x-intervals. That version needs x-coordinates, and a segment tree can maintain covered length as squares enter and leave. See [segment tree summaries]({{ '/dsa/range-queries/segment-tree-runs/' | relative_url }}).
