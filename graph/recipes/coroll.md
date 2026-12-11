---
id: recipe:coroll
type: recipe
title: CoRoll
method: method:coroll
task: task:frontier-rl-posttrain-stack
target_hardware: 'Paper: 2B–8B, 8–64 GPUs, verl+vLLM'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- coroll
---

# CoRoll

## Hardware & Environment Setup
- No public GitHub as of 2026-12-11.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def coroll_apply_delta(anchor: torch.Tensor, idx: torch.Tensor, delta: torch.Tensor) -> torch.Tensor:
    out = anchor.clone()
    out.view(-1)[idx] = delta
    return out
```

Do not retarget locked SOTA from this recipe.
