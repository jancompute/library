---
id: recipe:cair
type: recipe
title: CaIR
method: method:cair
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen3-1.7B / 4B / 8B; Qwen3-0.6B-AUX'
framework: PyTorch
repo_url: https://github.com/shi-rq/CaIR
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- cair
---

# CaIR

## Hardware & Environment Setup
- Code: `https://github.com/shi-rq/CaIR`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def cair_reward(r_ex: float, n_clusters: int, n: int, beta: float = 1.0) -> float:
    r_in = (n - n_clusters) / (n - 1) if n > 1 else 0.0
    return r_ex * (1.0 + beta * r_in)
```

Do not retarget locked SOTA from this recipe.
