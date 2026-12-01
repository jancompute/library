---
id: recipe:fork-preference-distillation
type: recipe
title: Fork Preference Distillation
method: method:fork-preference-distillation
task: task:student-distillation
target_hardware: 'Paper: Qwen3-1.7B / 4B sampled-token OPD host'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- fork-preference-distillation
---

# Fork Preference Distillation

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-01.

## Quickstart Implementation

```python
from __future__ import annotations

FORK_BT = True


def at_fork(teacher_top1: int, foil_top1: int) -> bool:
    return teacher_top1 != foil_top1
```

Do not retarget locked SOTA from this recipe.
