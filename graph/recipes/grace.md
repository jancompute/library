---
id: recipe:grace
type: recipe
title: Grace
method: method:grace
task: task:fp4-rl-train-rollout-alignment
target_hardware: 'Paper: 0.6B / 1.7B NVFP4-Async RLVR'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- grace
---

# Grace

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-02.

## Quickstart Implementation

```python
from __future__ import annotations


def should_refresh(lag_leak: float, budget: float) -> bool:
    return lag_leak > budget
```

Do not retarget locked SOTA from this recipe.
