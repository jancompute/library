---
id: recipe:anchoropt
type: recipe
title: AnchorOpt
method: method:anchoropt
task: task:agent-harness-runtime
target_hardware: 'Paper: Gemma 4 12B / MiniMax M2.5 / Granite 4.x BFCL and AppWorld'
framework: PyTorch
repo_url: none found
code_status: none
pip_dependencies:
- torch>=2.5.0
tags:
- recipe
- anchoropt
---

# AnchorOpt

## Hardware & Environment Setup
- No public repo as of 2026-12-16.
- `code_status: none`. Unrelated to CLIP AnchorOPT `arXiv:2511.21188`.

## Quickstart Implementation

```python
from __future__ import annotations

from typing import Callable


def anchoropt_accept(incumbent: float, candidate: float, eps: float = 0.0) -> bool:
    return candidate > incumbent + eps
```

Do not retarget locked SOTA from this recipe.
