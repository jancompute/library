---
id: recipe:resround
type: recipe
title: ResRound
method: method:resround
task: task:fp4-hardware-training
target_hardware: 'Paper: GPT-2 345M / Llama 1.24B native NVFP4; Llama 2 7B / Llama 3.1 8B throughput'
framework: PyTorch
repo_url: https://github.com/lhn-zhng/ResRound
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- resround
---

# ResRound

## Hardware & Environment Setup
- Code: `https://github.com/lhn-zhng/ResRound`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def sparse_activation_residual(activation: list[float], keep: int) -> list[float]:
    ranked = sorted(range(len(activation)), key=lambda i: abs(activation[i]), reverse=True)
    residual = [0.0] * len(activation)
    for i in ranked[:keep]:
        residual[i] = activation[i]
    return residual
```

Do not retarget locked SOTA from this recipe.
