---
tags:
  - maxflowmincut
noteId: 1776891211047
---

What is the running time for max bipartite matching via flow?

---

$O(mn)$ using Ford-Fulkerson with generic augmenting paths.

**Why:** The max flow value $F \leq n$ (at most $n$ edges in a matching), so $O(mF) = O(mn)$.
