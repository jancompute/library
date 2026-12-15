---
id: recipe:scout-opd
type: recipe
title: SCOUT-OPD
method: method:scout-opd
task: task:student-distillation
target_hardware: 'Paper: Qwen3-0.6B/1.7B/4B students, Qwen3-8B teacher'
framework: PyTorch
repo_url: https://github.com/ddll8/SCOUT-OPD
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- scout-opd
---

# SCOUT-OPD

## Hardware & Environment Setup
- Code: `https://github.com/ddll8/SCOUT-OPD`.
- `code_status: released`. MUST NOT reuse slug `scout`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch
import torch.nn.functional as F


def scout_opd_tilt(teacher_probs: torch.Tensor, delta: torch.Tensor, alpha: float) -> torch.Tensor:
    tilted = teacher_probs + alpha * delta
    tilted = tilted.clamp_min(0.0)
    return tilted / tilted.sum(dim=-1, keepdim=True)


def scout_opd_sparse_rkl(student_logits: torch.Tensor, target: torch.Tensor) -> torch.Tensor:
    log_p = F.log_softmax(student_logits, dim=-1)
    return F.kl_div(log_p, target, reduction="batchmean")
```

Do not retarget locked SOTA from this recipe.
