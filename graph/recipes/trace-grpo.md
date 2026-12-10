---
id: recipe:trace-grpo
type: recipe
title: TRACE-GRPO
method: method:trace-grpo
task: task:all-zero-verifier-groups
target_hardware: 'Paper: Qwen3-0.6B FrozenLake; Qwen3-8B BFCL / τ²'
framework: PyTorch
repo_url: https://github.com/Andyldm/trace-grpo
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- trace-grpo
---

# TRACE-GRPO

## Hardware & Environment Setup
- Code: `https://github.com/Andyldm/trace-grpo`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def draft_keep_mask(group_size: int, rho: float = 0.4) -> list[bool]:
    keep = max(int(rho * group_size), 1)
    return [i < keep for i in range(group_size)]
```

Do not retarget locked SOTA from this recipe.
