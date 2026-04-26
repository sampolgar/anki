---
tags:
  - maxflowmincut
noteId: 1776891211464
---

What are the running times of Ford-Fulkerson variants and max-flow algorithms?

---

| Algorithm | Running Time |
| --------- | ------------ |
| Basic Ford-Fulkerson | $O(mF)$ |
| Ford-Fulkerson with maximum-bottleneck augmenting path | $O(m^2 \log F)$ |
| Ford-Fulkerson with shortest augmenting path | $O(nm^2)$ |
| Best known max-flow algorithm | $O(nm)$ |

Where $F$ is the value of the maximum flow, $n$ is the number of nodes, and $m$ is the number of edges.

If capacities are integers, these algorithms return an **integral max flow**.
