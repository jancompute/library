---
id: recipe:content-clipping
type: recipe
title: Content Clipping
method: method:content-clipping
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen3.5-9B GRPO AIME'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- content-clipping
---

# Content Clipping

## Hardware & Environment Setup
- No public GitHub as of 2026-12-09.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def spike_batch(grad_norms: list[float], p: float = 0.95) -> list[int]:
    ranked = sorted(grad_norms)
    cut = ranked[max(int(p * (len(ranked) - 1)), 0)]
    return [i for i, g in enumerate(grad_norms) if g >= cut]
```

Do not retarget locked SOTA from this recipe.
