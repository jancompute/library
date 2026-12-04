---
id: recipe:opsd-recentering
type: recipe
title: OPSD Recentering
method: method:opsd-recentering
task: task:privileged-teacher-opsd
target_hardware: 'Paper: Qwen3 1.7B/4B/8B and OLMo 3 7B'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- opsd-recentering
---

# OPSD Recentering

## Hardware & Environment Setup
- No public GitHub as of 2026-12-04.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def recenter(hidden: list[float], offset: list[float]) -> list[float]:
    return [h - o for h, o in zip(hidden, offset)]
```

Do not retarget locked SOTA from this recipe.
