---
id: recipe:pocketrl
type: recipe
title: PocketRL
method: method:pocketrl
task: task:full-param-memory-efficient-pretrain
target_hardware: 'Paper: 7B one RTX 5090; 27B four GPUs; ActGRA rank 128'
framework: PyTorch
repo_url: https://github.com/dualverse-ai/pocketrl
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- pocketrl
---

# PocketRL

## Hardware & Environment Setup
- Official: `https://github.com/dualverse-ai/pocketrl`.
- `code_status: released` as of 2026-11-30.

## Quickstart Implementation

```python
from __future__ import annotations

import torch


def actgra_basis(activations: torch.Tensor, rank: int) -> torch.Tensor:
    if rank <= 0:
        raise ValueError("rank must be positive")
    q, _ = torch.linalg.qr(activations.flatten(0, -2), mode="reduced")
    return q[:, : min(rank, q.shape[1])]
```

Do not retarget locked SOTA from this recipe.
