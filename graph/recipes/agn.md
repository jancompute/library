---
id: recipe:agn
type: recipe
title: AGN
method: method:agn
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen3-0.6B Dr.GRPO'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- agn
---

# AGN

## Hardware & Environment Setup
- No public GitHub as of 2026-12-08.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def decided(successes: int, group_size: int) -> bool:
    return successes == 0 or successes == group_size
```

Do not retarget locked SOTA from this recipe.
