---
id: recipe:prefixopd
type: recipe
title: PrefixOPD
method: method:prefixopd
task: task:posttrain-diffusion
target_hardware: 'Paper: T2I / eight-route editing; project page only'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- prefixopd
---

# PrefixOPD

## Hardware & Environment Setup
- Official: `none found`.
- `code_status: none` as of 2026-12-01.

## Quickstart Implementation

```python
from __future__ import annotations

PREFIX_EDIT_STEP = 1
SKIP_EDIT_FORWARDS = 0.818
```

Do not retarget locked SOTA from this recipe.
