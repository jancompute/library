---
id: recipe:duet
type: recipe
title: DUET
method: method:duet
task: task:full-lowbit-finetune
target_hardware: 'Paper: Qwen3 8B–235B-A22B ternary FT, 4×H200'
framework: PyTorch
repo_url: https://github.com/HYU-VAIL/DUET
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- duet
---

# DUET

## Hardware & Environment Setup
- Announced: `https://github.com/HYU-VAIL/DUET` (README-only as of 2026-12-14).
- `code_status: announced`.

## Quickstart Implementation

```python
from __future__ import annotations


def duet_transition_count(abs_delta: list[float], spacing: float) -> float:
    return sum(abs_delta) / spacing
```

Do not retarget locked SOTA from this recipe.
