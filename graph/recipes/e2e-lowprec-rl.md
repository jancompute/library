---
id: recipe:e2e-lowprec-rl
type: recipe
title: End-to-End Low-Precision Async RL (SR sync)
method: method:e2e-lowprec-rl
task: task:fp4-rl-train-rollout-alignment
target_hardware: 'Paper: Inkling 2 Mini 26B, 2×8 B300'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- e2e-lowprec-rl
---

# End-to-End Low-Precision Async RL (SR sync)

## Hardware & Environment Setup
- No public GitHub as of 2026-12-14.
- `code_status: none`. MUST NOT reuse slug `bf16-sr`.

## Quickstart Implementation

```python
from __future__ import annotations


def sr_sync(x: float, g_lo: float, g_hi: float, u: float) -> float:
    span = g_hi - g_lo
    f = (abs(x) - g_lo) / span
    mag = g_lo + (span if f > u else 0.0)
    return mag if x >= 0.0 else -mag
```

Do not retarget locked SOTA from this recipe.
