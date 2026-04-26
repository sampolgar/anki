---
tags:
  - maxflowmincutapplications
noteId: 1777150888506
---

What is a flow network with supplies and demands? Define all components and the two node types.

---

A directed graph $G = (V, E)$ with edge capacities $c(e) \geq 0$ and a demand function $d : V \to \mathbb{R}$ on nodes.

Node types:
- $d(v) > 0$ — **demand node**: requires $d(v)$ more units flowing in than out
- $d(v) < 0$ — **supply node**: pushes $|d(v)|$ units out into the network
- $d(v) = 0$ — **transshipment node**: standard flow conservation
