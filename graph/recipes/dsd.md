---
id: recipe:dsd
type: recipe
title: DSD
method: method:dsd
task: task:student-distillation
target_hardware: 'Paper: Qwen3 1.5B–14B / Coder-30B-A3B, veRL OPD'
framework: PyTorch
repo_url: https://github.com/baidu-frontier-research/DSD
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- dsd
---

# DSD

## Hardware & Environment Setup
- Code: `https://github.com/baidu-frontier-research/DSD`.
- `code_status: released`. Paper TIDE is not library `method:tide`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def dsd_keep_mask(advantages: torch.Tensor, rho: float = 0.4) -> torch.Tensor:
    if advantages.numel() == 0:
        return advantages.new_zeros(advantages.shape, dtype=torch.bool)
    pos = advantages > 0
    neg = advantages < 0
    mask = torch.zeros_like(advantages, dtype=torch.bool)
    n_pos = int(pos.sum().item())
    n_neg = int(neg.sum().item())
    if n_pos > 0:
        k = max(int(rho * n_pos), 1)
        idx = advantages.masked_fill(~pos, float("-inf")).topk(min(k, n_pos)).indices
        mask[idx] = True
    if n_neg > 0:
        k = max(int(rho * n_neg), 1)
        idx = (-advantages).masked_fill(~neg, float("-inf")).topk(min(k, n_neg)).indices
        mask[idx] = True
    return mask
```

Do not retarget locked SOTA from this recipe.
