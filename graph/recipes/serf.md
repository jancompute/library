---
id: recipe:serf
type: recipe
title: SERF
method: method:serf
task: task:posttrain-diffusion
target_hardware: 'Paper: SD3.5-M LoRA, PickScore / HPSv2.1, ~3 GPU hours'
framework: PyTorch
repo_url: https://github.com/francescoshox/simple-endpoint-reward-finetuning
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- serf
---

# SERF

## Hardware & Environment Setup
- Official: `https://github.com/francescoshox/simple-endpoint-reward-finetuning`.
- `code_status: released` as of 2026-11-30.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def serf_target(ref_velocity: torch.Tensor, reward_grad: torch.Tensor) -> torch.Tensor:
    if ref_velocity.shape != reward_grad.shape:
        raise ValueError("velocity and reward gradient must match")
    return ref_velocity + reward_grad
```

Do not retarget locked SOTA from this recipe.
