---
id: recipe:blade
type: recipe
title: BLADE
method: method:blade
task: task:full-lowbit-finetune
target_hardware: 'Paper: LLaMA-2-7B 2:4; Qwen3-0.6B/4B / GPT-OSS-20B 4:8'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- blade
---

# BLADE

## Hardware & Environment Setup
- No public GitHub as of 2026-12-09.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def n_m_keep(scores: list[float], n: int, m: int) -> list[bool]:
    keep = [False] * len(scores)
    for start in range(0, len(scores), m):
        group = scores[start : start + m]
        ranked = sorted(range(len(group)), key=lambda i: group[i], reverse=True)
        for i in ranked[: min(n, len(group))]:
            keep[start + i] = True
    return keep
```

Do not retarget locked SOTA from this recipe.
