---
tags:
  - maxflowmincut
noteId: 1776891211070
---

Why are all capacities set to 1 in the bipartite matching flow network?

---

Unit capacities enforce the **matching constraint**:
- Each node in $L$ can send at most 1 unit out → matched to **at most one partner**
- Each node in $R$ can receive at most 1 unit in → matched to **at most one partner**
