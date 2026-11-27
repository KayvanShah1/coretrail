---
title: "Union-find & minimum spanning trees"
description: "Maintain connectivity and select cheap edges without closing cycles."
chapter: "graphs"
order: 7
sequence: 407
level: "Core"
keywords: ["DSU","union find","Kruskal","Prim","minimum spanning tree","redundant connection"]
---

Union-find, also called disjoint set union, stores a representative for each component. Compress paths while finding roots and attach the smaller component to the larger. Edges that connect two existing roots merge components.

```python
class DisjointSet:
    def __init__(self, n):
        self.parent = list(range(n))
        self.size = [1] * n
        self.components = n

    def find(self, node):
        while self.parent[node] != node:
            self.parent[node] = self.parent[self.parent[node]]
            node = self.parent[node]
        return node

    def union(self, a, b):
        a, b = self.find(a), self.find(b)
        if a == b:
            return False
        if self.size[a] < self.size[b]:
            a, b = b, a
        self.parent[b] = a
        self.size[a] += self.size[b]
        self.components -= 1
        return True


def kruskal(n, edges):
    """Undirected edges are (weight, a, b). Return a minimum spanning forest."""
    sets = DisjointSet(n)
    chosen, total = [], 0
    for weight, a, b in sorted(edges):
        if sets.union(a, b):
            chosen.append((weight, a, b))
            total += weight
    return total, chosen
```

With edges `[(4, 0, 1), (1, 0, 2), (2, 1, 2)]`, the spanning tree costs 3. Each union/find costs amortized O(α(V)), where α is the inverse Ackermann function. Kruskal runs in O(V + E log(E + 1)) time and O(V + E) extra space including its sorted copy. The least edge crossing a cut can belong to a minimum spanning tree, which justifies joining components in order. Prim grows from a chosen component using a heap of outgoing edges. In Dijkstra, the heap key is total distance from the source. In Prim, it is the single crossing edge cost.
