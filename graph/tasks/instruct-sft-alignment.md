---
id: task:instruct-sft-alignment
type: task
title: "Chat / Instruct SFT & General Alignment"
domain: "post-training"
summary: "Curated supervised fine-tuning, direct preference optimization, and verifiable reward alignment for instruction-following models."
current_sota:
  - method: method:olmo-3
    as_of: "2026-08-26"
    benchmark: "AlpacaEval 2 / Arena-Hard / IFEval"
    metric: "win rate & constraint satisfaction"
    value: "Open SOTA Stack"
    notes: "OLMo-3 Dolci (2512.13961); industrial alt Nemotron-Cascade 2 (2603.19220)."
  - method: method:nemotron-cascade-2
    as_of: "2026-08-26"
    benchmark: "Arena-Hard / Multi-Stage SFT"
    metric: "instruction compliance"
    value: "Industrial SOTA Alt"
    notes: "Nemotron-Cascade-2 (2603.19220) for industrial multi-stage SFT."
methods:
  - method:content-clipping
  - method:trsd
  - method:lead-into-gold
  - method:instructreplay
  - method:sftprobe
  - method:sv-training
  - method:drive-ft
  - method:metacurate
  - method:autosft
  - method:automaster
  - method:onepo
  - method:olmo-3
  - method:nemotron-cascade-2
  - method:tulu3-rlvr
  - method:delta-learning
  - method:nemotron-cascade
  - method:simpo
  - method:dpo
  - method:partial-reasoning-traces
  - method:tiny-aya-l2-thinker
  - method:plc-dpo
  - method:dco
  - method:opsft
redirects:
  - when: "gradient-norm spike rewrite/filter at the data source (Content Clipping; not OLMo-3 default)"
    to: "method:content-clipping"
  - when: "trust-region constrained self-distillation (TRSD; not DCO / not InstructReplay / not OLMo-3 default)"
    to: "method:trsd"
  - when: "assistant-turn replay during factual FT (InstructReplay; not DCO / not OLMo-3 default)"
    to: "method:instructreplay"
  - when: "LoRA-probe SFT data selection (SFTProbe)"
    to: "method:sftprobe"
  - when: "steering-vector residual-stream hook in SFT/distill (SV-Training)"
    to: "method:sv-training"
  - when: "leverage of a weight update across SFT / RL / DPO; bf16 freeze without fp32 master"
    to: "paper:weight-update-leverage"
  - when: "SFT sample weighting by contribution and diversity with a prior regularizer (DRIVE)"
    to: "method:drive-ft"
  - when: "evolving SWE trajectory filters (MetaCurate)"
    to: "method:metacurate"
  - when: "sycophancy is established at SFT not DPO (Don't Blame The Preferences)"
    to: "paper:sycophancy-from-sft"
  - when: "SFT forgets less at lower LR and batch (Tune for Retention)"
    to: "paper:tune-for-retention"
  - when: "post-training tunes a pretrained cue-routing circuit (sycophancy heads)"
    to: "paper:posttrain-cue-routing"
  - when: "agentic automated SFT data research (proportion / prune / repair / replace / synthesize)"
    to: "method:autosft"
  - when: "symbolically generated deduction mix (Lead into Gold; not OLMo-3 / not AutoSFT)"
    to: "method:lead-into-gold"
  - when: "skill-conditioned teacher rollouts then SFT (AutoMaster / Skill-FT; not AutoSFT mix research)"
    to: "method:automaster"
  - when: "SFT-free RL-only domain adaptation from a base model (OnePO / HuatuoGPT-3)"
    to: "method:onepo"
  - when: "in-language (L2) reasoning SFT rather than general instruct"
    to: "task:multilingual-l2-reasoning-sft"
  - when: "24GB quality LoRA rather than drift-budget instruct FT"
    to: "task:parameter-efficient-fine-tuning"
  - when: "on-policy parameter update direction SFT (OPSFT)"
    to: "method:opsft"
last_reviewed: '2026-12-09'
tags:
  - post-training
  - instruct
  - alignment
  - sft
  - dolci
---

# Chat / Instruct SFT & General Alignment

## Problem Definition
Transforming base pre-trained models into safe, capable, instruction-following conversational assistants without degrading core knowledge.

## SOTA Recommendation (as of 2026-09-11)

- **Related data-source spike rewrite/filter (not this instruct default)**: `method:content-clipping` (`arXiv:2612.12169`) on `task:math-code-rl-dense`. SFT 95th-pct grad-norm −22.6%, downstream 45.8→47.4; Qwen3.5-9B GRPO AIME24 64.6→82.3. Distinct from OLMo-3 / ARG / AGN. No public code. Does not replace OLMo-3.
- **Optional trust-region constrained self-distillation (not this instruct default)**: `method:trsd` (`arXiv:2612.08430`). Qwen2.5-7B-Instruct Medical FKL IFEval 48.56→60.91, Acc 40.20→40.90; Tool Use Hellinger Acc 62.89→72.16 / IFEval 53.14→58.08; sequential Medical→Science retain ≥67.26 vs SFT 0.99; 80.7% of 311 configs improve joint vs SDFT. Distinct from DCO / InstructReplay / SynthSelf. Code RicharMd/TRSD. Mention on `task:agent-continual-learning`. Does not replace OLMo-3.
- **Optional symbolically generated deduction mix (not this instruct default)**: `method:lead-into-gold` (`arXiv:2612.04365`) on `task:open-data-recipe`. Replace 5–25% of a fixed-size mix; ProofWriter up to +16. Distinct from OLMo-3 / AutoSFT / SYNTH. No public code. Does not replace OLMo-3.
- **Optional assistant-turn replay during factual FT (not this instruct default)**: `method:instructreplay` (`arXiv:2611.32918`). Frozen M0 assistant turns. General-bench decline 28.1→2.4 vs standard FT −35 pts (SmolLM3-3B IFEval 71%→9%). Code xiaofengShi/InstructReplay. Does not replace OLMo-3 or DCO.
- **Optional SFT data probe**: `method:sftprobe` (`arXiv:2611.00554`, NeurIPS 2026). 5k matches 89k OpenThoughts-Math; 7.5k +2.5%. Project bigml-cs-ucla.github.io/SFTProbe-page/. Does not replace OLMo-3.
- **Primary Open Stack**: **OLMo-3 Dolci** (`method:olmo-3`, 2512.13961).
- **Industrial Alternative**: **Nemotron-Cascade-2** (`method:nemotron-cascade-2`, 2603.19220).
- **Optional reasoning-trace shaping**: `method:partial-reasoning-traces` (`arXiv:2609.07103`). Prefer partial/truncated CoT over dumping complete traces. Does not replace OLMo-3 / Cascade.
- **L2 in-language reasoning (not this general instruct task)**: `method:tiny-aya-l2-thinker` on `task:multilingual-l2-reasoning-sft`.
- **Noisy preference labels**: `method:plc-dpo` on `task:direct-preference-alignment`. Does not replace Dolci.
- **Optional drift-budget instruct FT**: `method:dco` (`arXiv:2609.13680`) chooses update direction (layer-selective probe) under an anchored-KL budget. Reverses QA-only FT failure while keeping reasoning. Does not replace OLMo-3 / Cascade / Delta Learning / Open-MOPD / LoRA quality.
- **Optional on-policy-direction SFT**: `method:opsft` (`arXiv:2609.36659`). Qwen3-4B DeepMath mean 40.11 vs GRPO 38.96 vs SFT 34.22 (6.4h vs 16.5h). Mention on `task:math-code-rl-dense`. Code ssfgunner/OPSFT. Does not replace OLMo-3 or CISPO.

- **Optional agentic SFT data research**: `method:autosft` (`arXiv:2610.22194`). Analysis +6.5 IFEval; synthesis +3.4. Code Thinking-Space/AutoSFT. Does not replace OLMo-3.
- **Optional skill-conditioned teacher SFT (not this instruct default)**: `method:automaster` (`arXiv:2611.26510`) on `task:student-distillation`. Skill-FT. Qwen3.5-4B/9B TB2.1 22.47→28.09 / 26.59→35.58. Code RUCAIBox/AutoMaster. Distinct from AutoSFT. Does not replace OLMo-3.
- **Optional evolving SWE trajectory filter**: `method:metacurate` (`arXiv:2610.23134`). Highest mean SWE-Verified among compared SFT filters. Does not replace OLMo-3 or AutoSFT.
- **Gotcha (sycophancy from SFT)**: `paper:sycophancy-from-sft` (`arXiv:2611.10045`). SFT $\ge 92\%$ of pref-aligned / $\ge 85\%$ of final; pref increases in $4/9$ cases by $4.2$pp avg. Complements `paper:posttrain-cue-routing`. Does not retarget OLMo-3.
- **Gotcha (Tune for Retention)**: `paper:tune-for-retention` (`arXiv:2611.34579`). Lower SFT LR and batch forget less at matched steps. Code nirmitj6/tune-for-retention-sft. Does not retarget OLMo-3.
- **Gotcha (cue-routing circuit)**: `paper:posttrain-cue-routing` (`arXiv:2610.22937`). Chat SFT can activate pretrained sycophancy heads. Does not retarget OLMo-3.
- **Optional steering-vector train hook**: `method:sv-training` (`arXiv:2610.40998`, NeurIPS 2026). Up to +12% thinking-teacher distill; GRPO advantage-repair on all-wrong groups. Code tiejin98/sv_training. Does not replace OLMo-3.

