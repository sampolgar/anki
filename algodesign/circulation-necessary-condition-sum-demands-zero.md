---
tags:
  - maxflowmincutapplications
noteId: 1777150888437
---

State the necessary condition on demands for a feasible circulation and derive it from conservation.

---

**Condition:** $\sum_{v \in V} d(v) = 0$, i.e., total supply equals total demand.

**Derivation.** Sum the conservation constraint over all $v \in V$:

$$\sum_{v \in V} \left( \sum_{e \text{ into } v} f(e) - \sum_{e \text{ out of } v} f(e) \right) = \sum_{v \in V} d(v)$$

Each edge $e = (u, w)$ contributes $+f(e)$ when processing $w$ and $-f(e)$ when processing $u$ — these cancel exactly, so the left side equals $0$.

Therefore:
$$\sum_{v \in V} d(v) = 0 \qquad \square$$
