---
id: recipe:powerrl
type: recipe
title: PowerRL
method: method:powerrl
task: task:multi-reward-rlvr
target_hardware: 'Paper: DeepSeek-R1-Distill-Qwen-1.5B, 8×GB300, 376 GPU-h'
framework: PyTorch
repo_url: https://github.com/Zanette-Labs/PowerRL
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- powerrl
---

# PowerRL

## Hardware & Environment Setup
- Announced: `https://github.com/Zanette-Labs/PowerRL` (project page as of 2026-12-14).
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations


def powerrl_marginal(p: float, r: float = 0.5) -> float:
    if p <= 0.0:
        return 0.0
    return p ** (r - 1.0)
```

Do not retarget locked SOTA from this recipe.
