---
id: recipe:suffice
type: recipe
title: SuffiCE
method: method:suffice
task: task:long-horizon-tool-agent
target_hardware: 'Paper: Qwen3-4B / Qwen2.5-7B-Instruct agentic RL'
framework: PyTorch
repo_url: https://github.com/xxyQwQ/SuffiCE
code_status: released
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- suffice
---

# SuffiCE

## Hardware & Environment Setup
- Official: `https://github.com/xxyQwQ/SuffiCE`.
- `code_status: released` as of 2026-12-02.

## Quickstart Implementation

```python
from __future__ import annotations


def suffix_compat(logp_full: float, logp_compact: float) -> float:
    return logp_compact - logp_full
```

Do not retarget locked SOTA from this recipe.
