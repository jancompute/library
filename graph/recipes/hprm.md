---
id: recipe:hprm
type: recipe
title: HPRM
method: method:hprm
task: task:outcome-only-long-horizon-agent-rl
target_hardware: 'Paper: multi-turn agent PRM, Agent Lightning host'
framework: PyTorch
repo_url: https://github.com/WLS04/HPRM
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- hprm
---

# HPRM

## Hardware & Environment Setup
- Announced: `https://github.com/WLS04/HPRM` (empty stub as of 2026-12-17).
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def hprm_score_mask(seq_len: int, step_ends: list[int], device: torch.device | None = None) -> torch.Tensor:
    mask = torch.ones(seq_len, seq_len, dtype=torch.bool, device=device)
    mask = torch.tril(mask)
    for t in step_ends:
        if 0 <= t < seq_len:
            mask[t, :] = True
    return mask
```

Do not retarget locked SOTA from this recipe.
