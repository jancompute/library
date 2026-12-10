---
id: recipe:stopped-sum
type: recipe
title: Stopped-sum
method: method:stopped-sum
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen2.5-Math-1.5B LoRA, B=24, c=8'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- stopped-sum
---

# Stopped-sum

## Hardware & Environment Setup
- No public GitHub as of 2026-12-10.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def both_outcomes(rewards: list[float]) -> bool:
    pos = any(r > 0.0 for r in rewards)
    neg = any(r <= 0.0 for r in rewards)
    return pos and neg
```

Do not retarget locked SOTA from this recipe.
