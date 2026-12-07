---
id: recipe:case
type: recipe
title: CASE
method: method:case
task: task:math-code-rl-dense
target_hardware: 'Paper: Qwen-3.5-9B GRPO'
framework: PyTorch
repo_url: https://github.com/ElaineZhao92/CASE
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- case
---

# CASE

## Hardware & Environment Setup
- Code: `https://github.com/ElaineZhao92/CASE`.
- `code_status: released`.

## Quickstart Implementation

```python
from __future__ import annotations


def keep_group(successes: int, group_size: int) -> str:
    if 0 < successes < group_size:
        return "train"
    if successes == 0:
        return "teacher_intermediate"
    return "skip_all_success"
```

Do not retarget locked SOTA from this recipe.
