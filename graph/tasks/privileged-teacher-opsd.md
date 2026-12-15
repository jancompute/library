---
id: task:privileged-teacher-opsd
type: task
title: "Privileged-Teacher On-Policy Self-Distillation"
domain: "post-training"
summary: "On-policy self-distillation where a same-size teacher is privileged with a gold reference solution and a deterministic outcome verifier, rather than a larger frozen teacher model."
redirects:
  - when: "granularity-decoupled privileged OPD then RLVR (DIGE; not gold-solution VISTA)"
    to: "method:dige"
  - when: "black-box teacher locates earliest wrong step then placebo-calibrated self-teacher (MinCPSD; not gold-solution VISTA / not RC-OPD / not Air-OPD)"
    to: "method:mincpsd"
  - when: "reasoning-induced action lock-in / reconsideration marker + action continuation (ReActOPSD; not VISTA / not ActionOPD / not PivotOPD)"
    to: "method:reactopsd"
  - when: "routing-preserving IS for MOPD (VISTA-MOPD; not gold-solution VISTA)"
    to: "method:vista-mopd"
  - when: "zero-data on-policy self-evolution / synthesizer GRPO plus privileged OPSD of self-written hints (OPSE; not VISTA / not J-Zero default)"
    to: "method:opse"
  - when: "training-free residual-stream offset after privileged OPSD (OPSD Recentering; not VISTA / not NSD / not Steer-Teacher / not TRA)"
    to: "method:opsd-recentering"
  - when: "time-reversal OPD for Video-LLMs (TROD; not gold-solution VISTA / not PhysOPSD / not OraRL)"
    to: "method:trod"
  - when: "privileged teachers as thinking switches / reverse alignment (TRA; not VISTA / not NSD / not Steer-Teacher)"
    to: "method:teacher-reversal-alignment"
  - when: "OPSD does not require verified privileged info / incorrect expert traces still help"
    to: "paper:opsd-incorrect-pi"
  - when: "more informed RAG teachers, less reliable OPD (gold evidence vs answer-only)"
    to: "paper:privileged-opd-rag"
  - when: "termination-aware OPSD / stop-continue plus repetition unlikelihood (TA-OPSD)"
    to: "method:ta-opsd"
  - when: "MLLM crop-filter privileged OPSD (VisAlloc; not gold-solution VISTA / not Where-OPD)"
    to: "method:visalloc"
  - when: "OPSD without GT via self-generated problem briefs (B-OPSD; not bootstrapped BOPD)"
    to: "method:b-opsd"
  - when: "code-as-privilege video OPSD (PhysOPSD; not gold-solution VISTA)"
    to: "method:physopsd"
  - when: "bootstrapped OPSD then OPD (BOPD; not gold-solution VISTA)"
    to: "method:bopd"
  - when: "environment-calibrated command-only OPSD (ECOS; not gold-solution VISTA)"
    to: "method:ecos"
  - when: "reachability-aligned privileged self-distill (Self-Steered Reasoner; not successive scale racing)"
    to: "method:self-steered-reasoner"
  - when: "teachable prefixes + recoverability verification against Teacher Drift (TOPSD)"
    to: "method:topsd"
  - when: "teacher-evolution self-distillation (TESD)"
    to: "method:tesd"
  - when: "token-level multi-teacher adaptive OPSD (MTA-OPSD)"
    to: "method:mta-opsd"
  - when: "multi-mask selective self-distillation (MASS)"
    to: "method:mass-opsd"
  - when: "steered-teacher OPSD against reference hallucination / reconsideration suppression"
    to: "method:steer-teacher"
  - when: "stage-matched privileged OPSD for localize/reproduce/patch (SWE-Ladder)"
    to: "method:swe-ladder"
  - when: "multi-view privileged OPSD that reduces reference sensitivity (One Teacher, Many Views)"
    to: "method:multi-view-opsd"
  - when: "bidirectional preference OPSD so the teacher learns how to teach (TeachBack)"
    to: "method:teachback"
  - when: "privileged retrospective distillation without GT or verifier rewards (RSD)"
    to: "method:rsd"
  - when: "predicting privileged-information effectiveness for OPSD (KL / Δd_err protocol)"
    to: "paper:privileged-pi-effectiveness"
  - when: "progressive misalignment from benign recursive self-distillation"
    to: "paper:progressive-misalignment"
  - when: "gated RL policy-shift OPD using an intermediate teacher checkpoint (not gold-solution OPSD)"
    to: "method:waypoint-opd"
  - when: "rollout-free step-aligned privileged distillation of a reference solution (SAPD)"
    to: "method:sapd"
  - when: "hindsight-to-foresight distillation when verifier groups are silent (SRD)"
    to: "method:srd"
  - when: "privileged-context content (demo vs feedback vs rephrase) as OPSD drift, not a trainer"
    to: "method:privileged-context-drift"
  - when: "outcome-guided FKL/RKL OPSD with entropy prefix cutoff"
    to: "method:og-opsd"
  - when: "OPSD entropy overshoot (student entropy past the teacher; exemplar-guided + entropy-aware KL)"
    to: "method:e2-opsd"
  - when: "TSD calibration of teacher–student discrepancy during OPD (not teacher update)"
    to: "method:cal-opd"
  - when: "Adaptive Retirement of a privileged self-OPD teacher then pure agent RL"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "privileged teacher co-evolves with the student (DCE) plus shorter verified rewrites (SRCL)"
    to: "method:dce-srcl"
  - when: "privileged OPSD gains collapse at scale; verified on-policy scaffolds"
    to: "method:oasis"
  - when: "MLLM privileged OPSD with textual spatial guidance from synthetic scenes (not crop-zoom teachers)"
    to: "method:where-opd"
  - when: "neighborhood expert privileged OPSD (frozen local perturbations)"
    to: "method:n-opsd"
  - when: "MCMC projection sampling of expert traces then ordinary SFT (not a privileged-teacher update)"
    to: "method:sampling-sft"
  - when: "adaptive iterative error-to-repair guidance for OPSD"
    to: "method:air-opd"
  - when: "root-cause diagnosis of the student's own failed reasoning then differentiated prefix/error distillation"
    to: "method:rc-opd"
  - when: "critique-conditioned privileged OPSD (teacher critiques then scores, not scoring-only)"
    to: "method:cc-opsd"
  - when: "hidden-state privileged OPSD after GRPO (PR-OPD / invisible advantage)"
    to: "method:pr-opd"
  - when: "system-prompt verbal regularization of a privileged teacher (VRSD)"
    to: "method:vrsd"
  - when: "self-distillation OOD: SDPO/OPSD gains largely do not transfer"
    to: "paper:self-distillation-ood"
current_sota:
  - method: method:vista
    as_of: "2026-08-31"
    benchmark: "AIME24 / AIME25 / HMMT25 Avg@12 (Qwen3-1.7B/4B/8B instruct)"
    metric: "Avg@12 accuracy"
    value: "VISTA 44.0 / 64.3 / 66.9 vs OPSD 43.4 / 63.6 / 64.8 vs GRPO 37.7 / 62.7 / 64.0"
    notes: "VISTA (2608.28306) keeps the OPSD student update and adapts the privileged teacher on verified rollouts at top-k teacher-first KL positions."
methods:
  - method:dige
  - method:mincpsd
  - method:reactopsd
  - method:opsd-recentering
  - method:opse
  - method:trod
  - method:teacher-reversal-alignment
  - method:ta-opsd
  - method:visalloc
  - method:b-opsd
  - method:physopsd
  - method:bopd
  - method:ecos
  - method:topsd
  - method:self-steered-reasoner
  - method:tesd
  - method:mta-opsd
  - method:mass-opsd
  - method:steer-teacher
  - method:swe-ladder
  - method:multi-view-opsd
  - method:teachback
  - method:rsd
  - method:waypoint-opd
  - method:pr-opd
  - method:vrsd
  - method:cc-opsd
  - method:sapd
  - method:srd
  - method:privileged-context-drift
  - method:og-opsd
  - method:e2-opsd
  - method:vista
  - method:opd
  - method:opdvr
  - method:u-opsd
  - method:flowbalance
  - method:verpo
  - method:opsd-collapse-review
  - method:nsd
  - method:scope-opsd
  - method:retireopd
  - method:cal-opd
  - method:dce-srcl
  - method:oasis
  - method:where-opd
  - method:n-opsd
  - method:sampling-sft
  - method:air-opd
  - method:rc-opd
last_reviewed: '2026-12-15'
tags:
  - post-training
  - distillation
  - self-distillation
  - privileged-teacher
  - opsd
  - vista
---

# Privileged-Teacher On-Policy Self-Distillation

## Problem Definition
Train a problem-only student on its own rollouts using dense token-level targets from a same-size teacher that also sees a gold reference solution. The teacher is a privileged copy of the student, not a larger frozen model. A deterministic outcome verifier is available. Vanilla OPSD treats that privileged distribution as a fixed target at every student prefix; the teacher can then over-support reference-specific tokens or suppress valid student continuations.

## Evaluation Protocol
- **Primary Benchmarks**: AIME 2024, AIME 2025, HMMT 2025 Avg@12 on Qwen3 instruct models.
- **Evaluation Pitfalls**: Do not treat this task as single-teacher student distillation from a frontier model (`task:student-distillation` / `method:opd`) or as OPD+RLVR with an external teacher (`task:distill-reasoner-verifier` / `method:opdvr`).

## SOTA Recommendation (as of 2026-09-08)

- **Optional black-box first-wrong-step then placebo-calibrated self-teacher (not this gold-solution default)**: `method:mincpsd` (`arXiv:2612.17933`). Closed teacher locates the earliest wrong step; frozen student+guidance vs placebo is the self-teacher. Qwen3-4B all-fail AIME/HMMT pass@4 2→13 vs OPSD 5 / SFT collapse; 8B 6→14 vs OPSD 11; three rounds 17/20. Mention on `task:student-distillation`. Distinct from VISTA / RC-OPD / Air-OPD / OPD. Code jimmylihui/MinCPSD. Does not replace VISTA.
- **Optional training-free residual-stream offset after privileged OPSD (not this gold-solution default)**: `method:opsd-recentering` (`arXiv:2612.04920`). Recovers full-budget accuracy; retains 58–95% of OPSD short-budget gain; hallucination −56–75% on Qwen3 1.7B/4B/8B + OLMo 3 7B. Distinct from VISTA / NSD / Steer-Teacher / TRA. No public code. Does not replace VISTA.
- **Related zero-data synthesizer GRPO plus hinted OPSD (not this gold-solution default)**: `method:opse` (`arXiv:2612.00577`) on `task:data-free-self-evolution`. Synthesizer writes problem+hint; privileged OPSD of self-written hints. Qwen3-4B 55.7%→59.0% (1 round)→62.6% (3 rounds). Code GasolSun36/OPSE. Distinct from J-Zero / VISTA. Does not replace VISTA or J-Zero.
- **Related time-reversal Video-LLM OPD (not this gold-solution default)**: `method:trod` (`arXiv:2612.01875`) on `task:rl-video-mllm`. Pull on matching order, push on reverse. Qwen2.5-VL-7B 47.8→51.7. Distinct from PhysOPSD / OraRL. No public code. Does not replace VISTA or OraRL.
- **Optional privileged-teacher reversal (not this gold-solution default)**: `method:teacher-reversal-alignment` (`arXiv:2611.38946`). Gold-solution teachers suppress reasoning; reverse target \(r \propto p(p/q)^n\). Qwen3-1.7B/4B/8B mean Avg@16 53.3 / 74.7 / 76.4 vs OPSD 36.7 / 51.7 / 62.2; AIME24 41.0 / 67.1 / 73.8; 21/21 wins. Irrelevant solutions still help. Instruct teaching 1.7B: privilege 53.6%→51.2%. Code qiangqiang-he/thinking-switches. Complements `paper:opsd-incorrect-pi`. Mention on `task:student-distillation`. Distinct from VISTA / NSD / Steer-Teacher. Does not replace VISTA.
- **Gotcha (OPSD does not require correct privileged info)**: `paper:opsd-incorrect-pi` (`arXiv:2611.35936`). Qwen3-4B + Qwen3.6-35B-A3B expert: OPSD +1.95 text avg for both correct and incorrect expert traces; SFT on correct −5.65; B×E✓ OPSD +11.8 vs SFT +5.3. VL incorrect +2.98 vs correct +3.69. Complements privileged-context-drift. No public code. Does not retarget VISTA.
- **Gotcha (more informed RAG teachers, less reliable OPD)**: `paper:privileged-opd-rag` (`arXiv:2611.36826`). Gold evidence vs answer-only: HotpotQA F1 −2.05, MuSiQue −2.72. Matching scored sequence contracts 93.8–99.3% of the SFT–OPD gradient-coherence gap. Mention on `task:student-distillation`. No public code. Does not retarget VISTA or OPD.
- **Optional termination-aware OPSD (not this gold-solution default)**: `method:ta-opsd` (`arXiv:2611.19925`). Stop/Continue Distillation plus Repetition-Aware Unlikelihood. Qwen3 1.7B/4B/8B beats OPSD. Distinct from `method:opd-eos`. Code gtbxdf4/TA-OPSD. Does not replace VISTA.
- **Optional MLLM crop-filter OPSD (not this gold-solution default)**: `method:visalloc` (`arXiv:2611.25069`). Sample-level crop filter plus conserved token-budget OPSD. Qwen3.5-4B/9B eight-bench macro 81.44/84.92 vs Vision-OPD 80.47/84.40. Code Kaelyn01/VisAlloc. Mention on `task:student-distillation`. Distinct from Where-OPD / CV-OPD. Vision-OPD is not a library node. Does not replace VISTA.
- **Optional brief-conditioned OPSD without GT (not this gold-solution default)**: `method:b-opsd` (`arXiv:2611.19273`). Self-generated problem briefs, no answer. Beats OPSD average at three Qwen3 sizes on AIME24/25/HMMT25. Distinct from `method:bopd`. Code ZevineXu/B-OPSD. Does not replace VISTA or u-OPSD.
- **Related code-as-privilege video OPSD (not this gold-solution default)**: `method:physopsd` (`arXiv:2611.12411`) on `task:posttrain-diffusion`. Executable physics code as privilege; not a gold text solution. Does not replace VISTA.
- **Optional bootstrapped OPSD→OPD (not this first hop)**: `method:bopd` (`arXiv:2611.13680`). Stage I privileged OPSD then Stage II reference-free OPD from a fresh init. Qwen3-4B Avg@12 $18.06\to 23.98$ vs continued OPSD $19.63$. Code YueWu0301/BOPD. Mention on `task:student-distillation`. Does not replace VISTA.
- **Related environment-calibrated agent OPSD (not this first hop)**: `method:ecos` (`arXiv:2611.12232`) on `task:outcome-only-long-horizon-agent-rl`. Command-only teacher; full-response teacher collapses. Does not replace VISTA.
- **Optional teachable-prefix OPSD (not this first hop)**: `method:topsd` (`arXiv:2611.08179`). Teachable prefixes plus recoverability verification against Teacher Drift. Qwen3-1.7B/4B/8B PolyMath High Avg@3 $11.60$ / $17.79$ / $25.12$. No public code. Mention on `task:multilingual-l2-reasoning-sft`. Does not replace VISTA.
- **Optional reachability-aligned self-distill**: `method:self-steered-reasoner` (`arXiv:2611.00796`). Recovers 74.6% of pass@64=0 problems; +4.9pp AIME25/26+HMMT26. Distinct from `method:ssr`. No public code. Does not replace VISTA.
- **Primary Method**: **VISTA** (`method:vista`, `paper:vista` `arXiv:2608.28306`) for verifier-informed student-to-teacher adaptation on privileged-teacher OPSD.
- **Not This Task**: `method:opd` remains the single-teacher student-distillation default; `method:opdvr` remains the OPD+RLVR default; `method:u-opsd` remains the unlabeled/no-GT default.
- **Adjacent inner-loop (not this method)**: `method:flowbalance` uses privileged hindsight as a stopped trajectory-balance feature, not a teacher update. VISTA stays this task's first hop.
- **Optional evidence-regularized sibling**: `method:verpo` (`arXiv:2609.06100`). Treats privileged evidence as a proposal on an outcome objective. Does not replace VISTA or CISPO.
- **Collapse playbook (survey)**: `method:opsd-collapse-review` (`arXiv:2608.25936`). Three levers; no code. Does not replace VISTA.
- **Evidence (privileged-context content vs source)**: `method:privileged-context-drift` (`arXiv:2610.07842`). Content (demo vs feedback vs rephrase) drives KL 5.1× more than source. Niche; not a trainer. Does not replace VISTA.
- **Actionable anti-collapse trainer (not this first hop)**: `method:nsd` (`arXiv:2609.11699`). Diverges from a self-generated negative condition instead of imitating privileged traces. Active sibling. VISTA stays this task's first hop.
- **Optional Fisher-subspace OPSD auxiliary (not this first hop)**: `method:scope-opsd` (`arXiv:2609.12579`). Projects the privileged residual onto a frozen rank-64 Fisher-sensitive subspace; matched Random control. Does not replace VISTA, NSD, OPSA, OPD, or CISPO.
- **Not this task (agent RL retirement)**: `method:retireopd` (`arXiv:2609.20784`) on `task:outcome-only-long-horizon-agent-rl` — Adaptive Retirement of a privileged self-OPD teacher then pure RL on ALFWorld/WebShop. Does not replace VISTA.
- **Optional TSD calibration (not this first hop)**: `method:cal-opd` (`arXiv:2609.21619`) on `task:student-distillation` — residual discrepancy beyond a probed teacher-self-deviation region. Signal calibration during OPD, not a teacher update. Does not replace VISTA or RetireOPD.
- **Optional DCE+SRCL co-evolution (not this first hop)**: `method:dce-srcl` (`arXiv:2609.30652`). Privileged teacher refreshes from the student each round; SRCL adds shorter verified rewrites. Qwen3-8B 65.97% Average@12 vs **their** OPSD ~30%. That baseline is **not** the library VISTA bake-off (64.8→66.9). Status active; bake before any retarget. Does not replace VISTA, OPD, Self-OPD, LastOPD, S2D-OPD, or Open-MOPD.
- **Optional scale-collapse scaffold fix (not this first hop)**: `method:oasis` (`arXiv:2609.37915`). Supervise verified on-policy scaffolds; teacher context is another same-problem rollout (answer labels only). OPSD gains collapse with scale; OASIS stays ~+3 pts and beats OPSD by +3.05 at 8B. Does not replace VISTA or u-OPSD.
- **Optional MLLM spatial-hint OPSD (not this first hop)**: `method:where-opd` (`arXiv:2610.02117`). Teacher gets textual object/coord hints from synthetic scenes; student sees the same image. Real-world avg +3.23 on Qwen3.5-4B. VISTA stays text-math first hop. Mention on `task:mllm-finegrained-perception-rl`. Does not replace VISTA, OASIS, or Vision-RL2.
- **Optional neighborhood-expert OPSD (not this first hop)**: `method:n-opsd` (`arXiv:2609.39687`). Frozen local perturbations → denser supervision; Avg@12 +2.75/+1.67/+1.94 vs OPSD. No public code. Not a VISTA bake-off (64.8→66.9) retarget. Does not replace VISTA, OASIS, or DCE+SRCL.
- **Optional error-to-repair iterative OPSD (not this first hop)**: `method:air-opd` (`arXiv:2610.02700`). Qwen3-4B Math Avg External-G 66.7 / Self-G 65.8 vs OPSD 63.1 / GRPO 62.3. Does not replace VISTA or OASIS.
- **Optional root-cause-guided OPD (not this first hop)**: `method:rc-opd` (`arXiv:2610.03515`). Qwen3-1.7B/4B/8B Avg@4 44.17/66.11/66.94 vs OPSD 40.28/62.50/63.33. Code Starrylay/RC-OPD. Does not replace VISTA or OASIS.
- **See also (SFT data projection, not this first hop)**: `method:sampling-sft` (`arXiv:2610.02140`) on `task:math-code-rl-dense`. MCMC-projects off-policy traces then ordinary SFT. Chemistry (Qwen2.5-7B-Instruct) 0.660 vs OPSD 0.618; medical 0.458 vs OPSD 0.466 with prior avg 0.516 vs 0.501. Not a privileged-teacher update. Does not replace VISTA.
- **Optional rollout-free step-aligned distill (not this first hop)**: `method:sapd` (`arXiv:2610.09665`) privileged reference-solution steps, no live rollouts. ~2× vs on-policy. Code Miaow-Lab/SAPD. Does not replace VISTA or OPD.
- **Optional silent-group hindsight distill (not this first hop)**: `method:srd` (`arXiv:2610.08077`) on `task:math-code-rl-dense`. No gold teacher. Does not replace VISTA or VeriGate.
- **Optional critique-conditioned privileged OPSD (not this first hop)**: `method:cc-opsd` (`arXiv:2610.13744`) generates a critique then scores; scoring-only KL/log-ratio neither localizes gold error spans nor yields GRPO advantage on silent prompts. NeurIPS 2026 FLLMPT oral. No public code. Does not replace VISTA or SRD.
- **Optional privileged representation OPSD (not this first hop)**: `method:pr-opd` (`arXiv:2609.36642`). After GRPO, +4.7 ALFWorld / +11.7 WebShop on Qwen2.5-3B-Instruct; skill changes <25% of token probs but >80% of hidden states. Code balibata/PR-OPD. Related PreSO 2610.14001 is SKIP. Does not replace VISTA or NSD.
- **Optional verbal regularization of privileged OPSD (not this first hop)**: `method:vrsd` (`arXiv:2610.16354`). Avg +3.9pp Pass@1; 11/12 settings. Code lijiazheng99/VRSD. Does not replace VISTA or NSD.
- **Gotcha (self-distillation OOD)**: `paper:self-distillation-ood` (`arXiv:2610.18613`). SDPO LCB test_unseen Qwen3-8B −2.5 vs GRPO +3.7; science OOD −7.1 to −16.6. Does not retarget VISTA.

- **Related gated RL policy-shift OPD (not this gold-teacher default)**: `method:waypoint-opd` (`arXiv:2610.21601`) on `task:student-distillation`. Does not replace VISTA.
- **Gotcha (PI selection protocol)**: `paper:privileged-pi-effectiveness` (`arXiv:2610.22512`). 16 PI configs; choose by KL / Δd_err. Does not retarget VISTA.
- **Gotcha (recursive self-distill misalignment)**: `paper:progressive-misalignment` (`arXiv:2610.22467`). Benign recursive OPSD can drift. Does not retarget VISTA.

