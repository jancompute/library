---
id: recipe:ophd
type: recipe
title: OPHD
method: method:ophd
task: task:student-distillation
target_hardware: 'Paper: Qwen3-8B thinking-mode mixed-domain'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- ophd
---

# OPHD

## Hardware & Environment Setup
- No public GitHub as of 2026-12-08.
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations


def ophd_weight(teacher_logp: float, student_logp: float, clip: float = 5.0) -> float:
    ratio = teacher_logp - student_logp
    if ratio > clip:
        return clip
    if ratio < -clip:
        return -clip
    return ratio
```

Do not retarget locked SOTA from this recipe.
