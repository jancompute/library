---
id: recipe:arg
type: recipe
title: ARG
method: method:arg
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen2.5-1.5B toollog on NVIDIA L4'
framework: PyTorch
repo_url: https://github.com/ModeLiberaL/asymmetric-reread-grpo
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- arg
---

# ARG

## Hardware & Environment Setup
- Code: `https://github.com/ModeLiberaL/asymmetric-reread-grpo`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def arg_weights(p_unsupported: list[float], advantage: float) -> list[float]:
    if advantage >= 0.0:
        return [1.0] * len(p_unsupported)
    mean_p = sum(p_unsupported) / max(len(p_unsupported), 1)
    return [1.0 + p - mean_p for p in p_unsupported]
```

Do not retarget locked SOTA from this recipe.
