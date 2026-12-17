---
id: recipe:skipstop
type: recipe
title: SkipStop
method: method:skipstop
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen3-8B LoRA'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- skipstop
---

# SkipStop

## Hardware & Environment Setup
- No public repo as of 2026-12-17.
- `code_status: none`. github.com/SkipStop is not this paper.

## Quickstart Implementation

```python
from __future__ import annotations

import torch
import torch.nn.functional as F


def skipstop_skip_loss(skip_logit: torch.Tensor, teacher_skip: torch.Tensor) -> torch.Tensor:
    return F.binary_cross_entropy_with_logits(skip_logit, teacher_skip.clamp(0.0, 1.0))


def skipstop_survival_loss(stop_logits: torch.Tensor, settle_index: torch.Tensor) -> torch.Tensor:
    log_p = F.log_softmax(stop_logits, dim=-1)
    return F.nll_loss(log_p, settle_index)
```

Do not retarget locked SOTA from this recipe.
