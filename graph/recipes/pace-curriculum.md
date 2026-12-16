---
id: recipe:pace-curriculum
type: recipe
title: PACE Curriculum
method: method:pace-curriculum
task: task:outcome-only-long-horizon-agent-rl
target_hardware: 'Paper: Qwen3-4B / 1.7B ALFWorld, WebShop, Search QA'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- pace-curriculum
---

# PACE Curriculum

## Hardware & Environment Setup
- No public repo as of 2026-12-16.
- `code_status: none`. MUST NOT reuse slug `pace`.

## Quickstart Implementation

```python
from __future__ import annotations

from typing import Mapping


def pace_category_priority(recent_drop: Mapping[str, float]) -> list[str]:
    return sorted(recent_drop, key=lambda k: recent_drop[k], reverse=True)
```

Do not retarget locked SOTA from this recipe.
