---
id: recipe:reactopsd
type: recipe
title: ReActOPSD
method: method:reactopsd
task: task:privileged-teacher-opsd
target_hardware: 'Paper: Qwen2.5-1.5B / 3B agent OPSD'
framework: PyTorch
repo_url: https://leiye302.github.io/ReActOPSD-Project-Page/
code_status: announced
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- reactopsd
---

# ReActOPSD

## Hardware & Environment Setup
- Project: `https://leiye302.github.io/ReActOPSD-Project-Page/`.
- `code_status: announced` (no train repo as of 2026-12-07).

## Quickstart Implementation

```python
from __future__ import annotations


RECONSIDER = "<reconsider>"


def teacher_prefix(student_action: str) -> str:
    return f"{RECONSIDER}\n{student_action}"
```

Do not retarget locked SOTA from this recipe.
