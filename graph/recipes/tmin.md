---
id: recipe:tmin
type: recipe
title: TMin
method: method:tmin
task: task:coding-agent-rl-environment-construction
target_hardware: 'Paper: TMin-4B 4x RTX 6000 Ada; TMin-27B 8xH100'
framework: PyTorch
repo_url: https://github.com/joykirat18/Tmin
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- tmin
---

# TMin

## Hardware & Environment Setup
- Official: `https://github.com/joykirat18/Tmin`.
- `code_status: released` as of 2026-12-04.

## Quickstart Implementation

```python
from __future__ import annotations


def rotate_zpd(pool: list[str], success: dict[str, float], lo: float = 0.2, hi: float = 0.8) -> list[str]:
    keep = [e for e in pool if lo <= success.get(e, 0.0) <= hi]
    return keep or pool
```

Do not retarget locked SOTA from this recipe.
