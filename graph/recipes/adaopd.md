---
id: recipe:adaopd
type: recipe
title: AdaOPD
method: method:adaopd
task: task:student-distillation
target_hardware: 'Paper: Qwen3-30B-A3B-Instruct teacher / Qwen3-8B student, one node with eight GPUs'
framework: PyTorch
repo_url: none found
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- adaopd
---

# AdaOPD

## Hardware & Environment Setup
- Official: announced, not released.
- `code_status: announced` as of 2026-12-02.

## Quickstart Implementation

```python
from __future__ import annotations


def history_weight(student_logp: float, teacher_logp: float, alpha_h: float) -> float:
    return (student_logp - teacher_logp) / max(alpha_h, 1e-8)
```

Do not retarget locked SOTA from this recipe.
