---
id: recipe:sens
type: recipe
title: SENS
method: method:sens
task: task:data-free-self-evolution
target_hardware: 'Paper: Qwen3-4B, 8×A100 80GB'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- sens
---

# SENS

## Hardware & Environment Setup
- No public GitHub as of 2026-12-15 (`code_status: none`).
- Paper: 8×A100 80GB, lr 1e-6, K=16.

## Quickstart Implementation

```python
from __future__ import annotations

from typing import Iterable


def sens_kl_need(student_logp: Iterable[float], teacher_logp: Iterable[float]) -> float:
    total = 0.0
    n = 0
    for ps, pt in zip(student_logp, teacher_logp):
        total += ps - pt
        n += 1
    return total / max(n, 1)
```

Do not retarget locked SOTA from this recipe.
