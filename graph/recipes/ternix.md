---
id: recipe:ternix
type: recipe
title: Ternix
method: method:ternix
task: task:post-training-ternary-quantization
target_hardware: 'Paper: Ternix-9B from Qwen3.5-9B; CPU Ultra 5 / Apple M6'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- ternix
---

# Ternix

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-11-30. Ternix.cpp is not public. Quiet-Intelligence/TernixEngine is unrelated.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def ternix_quantize(weight: torch.Tensor) -> torch.Tensor:
    if weight.numel() == 0:
        raise ValueError("empty weight")
    scale = weight.abs().mean().clamp_min(1e-8)
    return (weight / scale).round().clamp(-1, 1) * scale
```

Do not retarget locked SOTA from this recipe.
