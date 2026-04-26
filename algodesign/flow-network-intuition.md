---
noteId: 1776653112092
tags:
  - 'maxflowmincut'
---

# What is the "value" of a flow, and which nodes does it depend on?

---

The **flow value** $|f|$ is the total units moving from source $s$ to sink $t$ — measured only at $s$ (or equivalently at $t$).

$$|f| = \sum_{v} f(s, v)$$

Every other node $v$ is just a **passthrough** — whatever flows in must flow out. The value of the flow is not about individual edges; it's about how much leaves $s$ in total.
