---
id: recipe:tsc-grpo
type: recipe
title: TSC-GRPO
method: method:tsc-grpo
task: task:math-code-rl-dense
target_hardware: 'Paper: GRPO host; Thompson-sampled prompt curriculum'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- tsc-grpo
---

# TSC-GRPO

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-01.

## Quickstart Implementation

```python
from __future__ import annotations

def tsc_select(alpha: float, beta: float, rng) -> bool:
    return rng.betavariate(alpha, beta) > 0.5
```

Do not retarget locked SOTA from this recipe.
