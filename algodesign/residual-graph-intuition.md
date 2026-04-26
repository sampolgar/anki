---
noteId: 1776653112219
tags:
  - 'maxflowmincut'
---

# What is the intuition behind a residual graph $G_f$?

---

For each edge in $G$, $G_f$ tells you two things:

- **How much more** flow you could push **forward** (remaining capacity)
- **How much existing** flow you could **cancel** (push back)

It encodes all the ways you can still adjust the current flow $f$.
