---
id: recipe:bdrl
type: recipe
title: BDRL
method: method:bdrl
task: task:passk-reasoning-coverage
target_hardware: 'Paper: SmolLM2-360M; Qwen3-1.7B / 4B; Qwen3.5-9B'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- bdrl
---

# BDRL

## Hardware & Environment Setup
- No public GitHub as of 2026-12-14.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def bdrl_passk_weight(p: float, k: int) -> float:
    q = 1.0 - p
    return k * (q ** (k - 1)) if k >= 1 else 0.0
```

Do not retarget locked SOTA from this recipe.
