---
id: recipe:flowrdm
type: recipe
title: FlowRDM
method: method:flowrdm
task: task:posttrain-diffusion
target_hardware: 'Paper: SD3.5-M 128 GPU-h; FLUX.1-dev 205 GPU-h; 24×H100 reported'
framework: PyTorch
repo_url: https://github.com/vita-epfl/FlowRDM
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- flowrdm
---

# FlowRDM

## Hardware & Environment Setup
- Code: `https://github.com/vita-epfl/FlowRDM`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def flowrdm_centered_weights(rewards: torch.Tensor, beta: float) -> torch.Tensor:
    centered = rewards - rewards.mean()
    return centered / (rewards.numel() * beta)
```

Do not retarget locked SOTA from this recipe.
