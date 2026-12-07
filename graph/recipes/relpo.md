---
id: recipe:relpo
type: recipe
title: ReLPO
method: method:relpo
task: task:diffusion-lm-ar-delta-recycle
target_hardware: 'Paper: AR–diffusion LM RL'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- relpo
---

# ReLPO

## Hardware & Environment Setup
- No public GitHub as of 2026-12-07.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def rlov_advantage(shared_v: torch.Tensor, returns: torch.Tensor) -> torch.Tensor:
    return returns - shared_v.detach()
```

Do not retarget locked SOTA from this recipe.
