---
id: recipe:learned-rotations-grpo
type: recipe
title: Learned Rotations GRPO
method: method:learned-rotations-grpo
task: task:frontier-rl-posttrain-stack
target_hardware: 'Paper: Qwen2.5-Math-1.5B, 4 simulated PP stages'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- learned-rotations-grpo
---

# Learned Rotations GRPO

## Hardware & Environment Setup
- No public repo as of 2026-12-17.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def apply_learned_rotation(x: torch.Tensor, basis: torch.Tensor) -> torch.Tensor:
    if x.shape[-1] != basis.shape[0]:
        raise ValueError("activation last dim must match rotation rows")
    return x @ basis
```

Do not retarget locked SOTA from this recipe.
