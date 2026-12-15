---
id: recipe:dige
type: recipe
title: DIGE
method: method:dige
task: task:privileged-teacher-opsd
target_hardware: 'Paper: Qwen3-4B/8B on 16×H100 80GB, verl+vLLM'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- dige
---

# DIGE

## Hardware & Environment Setup
- No dedicated GitHub as of 2026-12-15 (`code_status: none`). Paper host is verl+vLLM.

## Quickstart Implementation

```python
from __future__ import annotations

import torch
import torch.nn.functional as F


def dige_info_return(step_logp_gold: torch.Tensor, gamma: float) -> torch.Tensor:
    g = torch.zeros_like(step_logp_gold)
    acc = step_logp_gold.new_zeros(())
    for t in range(step_logp_gold.numel() - 1, -1, -1):
        acc = step_logp_gold[t] + gamma * acc
        g[t] = acc
    return g


def dige_token_rkl(student_logits: torch.Tensor, teacher_probs: torch.Tensor) -> torch.Tensor:
    return F.kl_div(F.log_softmax(student_logits, dim=-1), teacher_probs, reduction="batchmean")
```

Do not retarget locked SOTA from this recipe.
