---
id: recipe:care-opd-flow
type: recipe
title: CARE-OPD (Reward Extrapolation)
method: method:care-opd-flow
task: task:posttrain-diffusion
target_hardware: 'Paper: SD3.5-M LoRA r=32, 8×H100'
framework: PyTorch
repo_url: https://github.com/tankuccino/CARE-OPD
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- care-opd-flow
---

# CARE-OPD (Reward Extrapolation)

## Hardware & Environment Setup
- Announced: `https://github.com/tankuccino/CARE-OPD` (404 as of 2026-12-11).
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def care_opd_flow_target(mu_m: torch.Tensor, mu_ref: torch.Tensor, lam: float) -> torch.Tensor:
    return mu_ref + lam * (mu_m - mu_ref)
```

Do not retarget locked SOTA from this recipe. Do not reuse slug `care-opd`.
