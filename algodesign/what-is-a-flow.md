---
noteId: 1776653112270
tags:
  - 'maxflowmincut'
---

# What is a flow $f$ in a flow network?

---

An $(s,t)flow$ or just flow is a map that assigns **non-negative value to each edge**
$$f : E \to \mathbb{R}^+$$

$$f(u, v) = \text{units of flow on edge } (u \to v)$$

- $f(u, v) = 0$ — nothing is flowing on that edge
- $f(u, v) = 10$ — 10 units are flowing on that edge

$f$ applies to **edges**, not vertices. The **total flow value** is how much leaves $s$:

$$|f| = \sum_{v} f(s, v)$$
