---
id: recipe:dwc
type: recipe
title: DWC
method: method:dwc
task: task:student-distillation
target_hardware: 'Paper: 1×H100, Qwen3-4B → Qwen3-1.7B'
framework: PyTorch
repo_url: https://github.com/dwe-lab/DWC
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- dwc
---

# DWC

## Hardware & Environment Setup
- Code: `https://github.com/dwe-lab/DWC`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch
import torch.nn.functional as F


def kway_fkl(student_logits: torch.Tensor, teacher_logits: torch.Tensor) -> torch.Tensor:
    p = F.softmax(student_logits, dim=-1)
    q = F.softmax(teacher_logits, dim=-1)
    return (p * (p.clamp_min(1e-8).log() - q.clamp_min(1e-8).log())).sum(dim=-1).mean()
```

Do not retarget locked SOTA from this recipe.
