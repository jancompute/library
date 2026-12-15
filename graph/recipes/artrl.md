---
id: recipe:artrl
type: recipe
title: ArtRL
method: method:artrl
task: task:coding-agent-rl-environment-construction
target_hardware: 'Paper: Qwen3.5-9B / 35B-A3B / 122B-A10B terminal RL'
framework: PyTorch
repo_url: https://github.com/facebookresearch/ArtRL
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- artrl
---

# ArtRL

## Hardware & Environment Setup
- Code: `https://github.com/facebookresearch/ArtRL`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations

from typing import Sequence


def artrl_should_rewrite(rewards: Sequence[float], eps: float = 1e-8) -> bool:
    if not rewards:
        return True
    rmin = min(rewards)
    rmax = max(rewards)
    return (rmax - rmin) <= eps
```

Do not retarget locked SOTA from this recipe.
