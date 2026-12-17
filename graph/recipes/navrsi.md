---
id: recipe:navrsi
type: recipe
title: NavRSI
method: method:navrsi
task: task:agent-harness-runtime
target_hardware: 'Paper: Qwen3.5-9B / Qwen3.8-27B / DeepSeek-V4.1-Flash / Gemini-3.8-Flash / Gemini-4-Argon'
framework: PyTorch
repo_url: https://github.com/UCSB-AI/NavRSI
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- navrsi
---

# NavRSI

## Hardware & Environment Setup
- Code: `https://github.com/UCSB-AI/NavRSI`.
- `code_status: released`. `python -m pip install -e ./safety_harness` and `./utility_harness`.
- Search mode `parent_skill_screen`. daiguangzhao/NavRSI is not the train repo.

## Quickstart Implementation

```python
from __future__ import annotations


def navrsi_mode(screen_guidance: bool, screen_skill: bool) -> str:
    if screen_guidance and screen_skill:
        return "parent_skill_screen"
    return "vanilla"
```

Do not retarget locked SOTA from this recipe.
