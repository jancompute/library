---
id: recipe:neso
type: recipe
title: Neso
method: method:neso
task: task:outcome-only-long-horizon-agent-rl
target_hardware: 'Paper: 27B then 4B LLM robot-use RL; LIBERO / RoboDojo / OpenARM'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- neso
---

# Neso

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-03.

## Quickstart Implementation

```python
from __future__ import annotations


def anneal_context(step: int, horizon: int, min_ctx: int, max_ctx: int) -> int:
    t = min(1.0, step / max(horizon, 1))
    return int(min_ctx + t * (max_ctx - min_ctx))
```

Do not retarget locked SOTA from this recipe.
