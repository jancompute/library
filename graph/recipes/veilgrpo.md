---
id: recipe:veilgrpo
type: recipe
title: VeilGRPO
method: method:veilgrpo
task: task:outcome-only-long-horizon-agent-rl
target_hardware: 'Paper: Qwen2.5-1.5B WebShop / ALFWorld'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- veilgrpo
---

# VeilGRPO

## Hardware & Environment Setup
- No public GitHub as of 2026-12-04.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def veil_loss_mask(is_obs: list[bool], drop_next: bool = True) -> list[bool]:
    keep = [True] * len(is_obs)
    for i, obs in enumerate(is_obs):
        if obs:
            keep[i] = False
            if drop_next and i + 1 < len(keep):
                keep[i + 1] = False
    return keep
```

Do not retarget locked SOTA from this recipe.
