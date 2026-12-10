---
id: recipe:searchevo
type: recipe
title: SearchEvo
method: method:searchevo
task: task:agent-harness-runtime
target_hardware: 'Paper: DeepSeek-V4.1-Flash / Qwen3.8-27B / Qwen3.5-9B frozen weights'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies: []
tags:
- recipe
- searchevo
---

# SearchEvo

## Hardware & Environment Setup
- No official GitHub as of 2026-12-10 (`kc0ed/SearchEVO` is unrelated).
- `code_status: none`.

## Quickstart Implementation

```python
from __future__ import annotations

LOCKED_EVAL = ("query", "evidence", "answer")
EVOLVABLE = ("plan", "search", "rank", "write")
```

Do not retarget locked SOTA from this recipe.
