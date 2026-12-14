---
id: recipe:mincpsd
type: recipe
title: MinCPSD
method: method:mincpsd
task: task:privileged-teacher-opsd
target_hardware: 'Paper: Qwen3-4B / 8B thinking; GPT-6 Luna teacher'
framework: PyTorch
repo_url: https://github.com/jimmylihui/MinCPSD
code_status: released
pip_dependencies:
- torch==2.9.0
- transformers==4.57.6
- peft==0.18.1
- vllm==0.13.0
- accelerate==1.12.0
tags:
- recipe
- mincpsd
---

# MinCPSD

## Hardware & Environment Setup
- Code: `https://github.com/jimmylihui/MinCPSD`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch
import torch.nn.functional as F


def mincpsd_teacher_logits(
    unguided: torch.Tensor,
    guided: torch.Tensor,
    placebo: torch.Tensor,
) -> torch.Tensor:
    return unguided + guided - placebo


def mincpsd_reverse_kl(student: torch.Tensor, teacher: torch.Tensor) -> torch.Tensor:
    log_p = F.log_softmax(student, dim=-1)
    log_q = F.log_softmax(teacher, dim=-1)
    return F.kl_div(log_q, log_p, log_target=True, reduction="batchmean")
```

Do not retarget locked SOTA from this recipe.
