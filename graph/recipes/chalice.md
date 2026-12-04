---
id: recipe:chalice
type: recipe
title: CHALICE
method: method:chalice
task: task:fp4-hardware-training
target_hardware: 'Paper: Qwen3.5 MXFP4/NVFP4 PTQ'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- chalice
---

# CHALICE

## Hardware & Environment Setup
- No public GitHub as of 2026-12-04.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations

import math


def closed_form_scale(weight: list[float], code: list[float]) -> float:
    num = sum(w * c for w, c in zip(weight, code))
    den = sum(c * c for c in code)
    if den == 0.0:
        return 1.0
    return num / den if math.isfinite(num / den) else 1.0
```

Do not retarget locked SOTA from this recipe.
