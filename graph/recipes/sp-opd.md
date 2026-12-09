---
id: recipe:sp-opd
type: recipe
title: SP-OPD
method: method:sp-opd
task: task:student-distillation
target_hardware: 'Paper: Qwen3-1.7B SDFT / OPD(RL)'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- sp-opd
---

# SP-OPD

## Hardware & Environment Setup
- No public GitHub as of 2026-12-09.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def keep_mask(safety_grad: list[float], rho: float = 0.10) -> list[bool]:
    n = max(int(rho * len(safety_grad)), 1)
    ranked = sorted(range(len(safety_grad)), key=lambda i: safety_grad[i])
    drop = set(ranked[:n])
    return [i not in drop for i in range(len(safety_grad))]
```

Do not retarget locked SOTA from this recipe.
