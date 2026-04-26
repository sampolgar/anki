---
noteId: 1776653112043
tags:
  - 'maxflowmincut'
---

# What is the bottleneck of an augmenting path, and how is it used?

---

The **bottleneck** $b$ is the minimum residual capacity along path $P$:

$$b = \min_{(u,v) \in P} c_f(u, v)$$

It's the most flow you can push through $P$ without violating any edge capacity.

After finding $P$ via BFS, walk the path to compute $b$, then augment $f$ by $b$ on every edge in $P$.
