---
id: recipe:va-spo
type: recipe
title: VA-SPO
method: method:va-spo
task: task:math-code-rl-moe
target_hardware: 'Paper: Qwen3-VL-2B/8B VeRL; Qwen3-1.7B/8B text'
framework: PyTorch
repo_url: https://github.com/shufangxun/vaspo
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- va-spo
---

# VA-SPO

## Hardware & Environment Setup
- Code: `https://github.com/shufangxun/vaspo`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def va_spo_bounds(sigma_r: float, alpha: float = 5.0, beta: float = 5.0) -> tuple[float, float]:
    lower = 1.0 / (1.0 + alpha * max(sigma_r, 0.0))
    upper = 1.0 + beta * max(sigma_r, 0.0)
    return lower, upper
```

Do not retarget locked SOTA from this recipe.
