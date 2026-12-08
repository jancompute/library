---
id: recipe:proximal-actor-critic
type: recipe
title: PAC
method: method:proximal-actor-critic
task: task:token-level-critic-rl
target_hardware: 'Paper: Qwen3-8B SearchGym 8×H100'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- proximal-actor-critic
---

# PAC

## Hardware & Environment Setup
- No public GitHub as of 2026-12-08.
- `code_status: none`.
- Slug is `proximal-actor-critic` because `method:pact` is Actor-then-Critic.

## Quickstart Implementation

```python
from __future__ import annotations


def proximal_value(old_v: float, new_v: float, eps: float = 0.2) -> float:
    lo = old_v * (1.0 - eps)
    hi = old_v * (1.0 + eps)
    if new_v < lo:
        return lo
    if new_v > hi:
        return hi
    return new_v
```

Do not retarget locked SOTA from this recipe.
