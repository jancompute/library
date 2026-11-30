---
id: recipe:mopa
type: recipe
title: MOPA
method: method:mopa
task: task:student-distillation
target_hardware: 'Paper: Qwen3-4B / 1.7B, veRL, one response per prompt'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- mopa
---

# MOPA

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-11-30.

## Quickstart Implementation

```python
from __future__ import annotations

TAU = 0.25
W_V = 1.0
W_O = 1.0 / 8.0
W_D = 1.0 / 32.0


def mopa_weights(v: float, o: float, d: float) -> tuple[float, float, float]:
    return W_V * v, W_O * o, W_D * d
```

Do not retarget locked SOTA from this recipe.
