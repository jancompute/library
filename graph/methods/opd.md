---
id: method:opd
type: method
title: "OPD (On-Policy Distillation)"
category: "distillation"
status: sota
sota_for:
  - task:student-distillation
supersedes:
  - method:on-policy-distillation
do_not_use_for:
  - when: 'sign-stratified |A_t| keep-mask (DSD; not OPD default / not sparse-opd-supervision / not IER-OPD)'
    reason: 'OPD remains reverse-KL matching; DSD ranks |A_t| independently inside each sign. MUST NOT confuse paper TIDE with method:tide'
    use_instead: method:dsd
  - when: 'anti-OPD defense via student-conditioned signal decoupling (SASR; not a training method / not SP-OPD)'
    reason: 'Gotcha: SASR weakens student-conditioned OPD supervision while keeping teacher top-1. Does not retarget OPD'
    use_instead: paper:sasr-opd-defense
  - when: 'student continuation outcomes tilt teacher targets at Q2 prefixes (SCOUT-OPD; not OPD default / not SCOUT teacher RL)'
    reason: 'OPD remains reverse-KL matching; SCOUT-OPD keeps a frozen teacher and corrects Q2 prefixes from student continuation outcomes. MUST NOT reuse slug scout'
    use_instead: method:scout-opd
  - when: 'granularity-decoupled privileged OPD then RLVR (DIGE; not OPD default / not VISTA)'
    reason: 'OPD remains reverse-KL matching; DIGE is privileged-teacher then RLVR'
    use_instead: method:dige
  - when: 'needs-driven synthesizer then OPD then GRPO after one cold-start (SENS; not OPD default / not J-Zero)'
    reason: 'OPD remains matching distillation; SENS synthesizes interpreter-verified integer tasks then OPD then GRPO'
    use_instead: method:sens
  - when: 'black-box teacher locates earliest wrong step then placebo-calibrated self-teacher (MinCPSD; not OPD default)'
    reason: 'OPD remains reverse-KL matching; MinCPSD is privileged first-wrong-step self-teacher, not a matching default'
    use_instead: method:mincpsd
  - when: 'K-way restricted FKL + windowed rollouts / lagged sync (DWC; not Flash-OPD / not SH-OPD)'
    reason: 'OPD remains reverse-KL matching; DWC is a throughput rewrite of OPD'
    use_instead: method:dwc
  - when: 'routing-preserving IS for MOPD (VISTA-MOPD; not gold-solution VISTA / not Open-MOPD default)'
    reason: 'OPD remains single-teacher matching; VISTA-MOPD is cheaper multi-teacher IS. MUST NOT reuse slug vista'
    use_instead: method:vista-mopd
  - when: 'adaptive OPD / prefix replay of teacher histories (AdaOPD; not CARE-OPD student-prefix replay)'
    reason: 'OPD remains live reverse-KL matching; AdaOPD samples teacher histories with adaptive q_a'
    use_instead: method:adaopd
  - when: 'time-reversal OPD for Video-LLMs (TROD; not text OPD default)'
    reason: 'OPD remains text matching; TROD pulls on matching order and pushes on reverse for Video-LLMs'
    use_instead: method:trod
  - when: 'prefix-replay OPD (CARE-OPD; not SWE-OPD / not CARE-PO)'
    reason: 'OPD remains live reverse-KL matching; CARE-OPD replays student prefixes into a teacher then gates by confidence'
    use_instead: method:care-opd
  - when: 'uniform merge then short full-vocab reverse-KL MOPD (Uni-MOPD; not Open-MOPD default / not BaC-MOPD)'
    reason: 'OPD remains single-teacher matching; Uni-MOPD merges same-base specialists then short MOPD'
    use_instead: method:uni-mopd
  - when: 'action-only distill with empty think block / CoT-proxies (CoT-Proxy; not ActionOPD / not Muted Distillation)'
    reason: 'OPD remains reverse-KL matching; CoT-Proxy is action-only SFT with an empty think block plus optional short proxies'
    use_instead: method:cot-proxy
  - when: 'branch-and-consolidate multi-teacher OPD of drifted specialists (BaC-MOPD; not Open-MOPD default)'
    reason: 'OPD remains single-teacher matching; BaC-MOPD consolidates drifted specialists'
    use_instead: method:bac-mopd
  - when: 'reuse teacher GRPO traces as SFT/DPO instead of regenerating (Rollout Reuse; not live reverse-KL OPD)'
    reason: 'OPD remains reverse-KL matching on student rollouts; Rollout Reuse SFT/DPO-trains from a saved teacher GRPO archive'
    use_instead: method:rollout-reuse
  - when: 'state-conditioned FKL/RKL OPD from student coverage of teacher top-p (State-KL OPD; not Cal-OPD / not AOPD)'
    reason: 'OPD remains reverse-KL matching; State-KL routes FKL/RKL from coverage of the teacher top-p set'
    use_instead: method:state-kl-opd
  - when: 'black-box NL consult then privileged OPSD+RL (COPD; not matching default)'
    reason: 'OPD remains logit matching; COPD consults a black-box teacher then privileged OPSD'
    use_instead: method:copd
  - when: 'skill-conditioned teacher rollouts then SFT (AutoMaster / Skill-FT; not matching default)'
    reason: 'OPD remains logit matching; AutoMaster is skill-guided teacher SFT'
    use_instead: method:automaster
  - when: 'which tokens / order / reverse-KL vanishing in OPD objectives'
    reason: 'Gotcha: sequence-level future-agreement bias and reverse-KL vanishing; does not retarget matching'
    use_instead: paper:opd-token-order
  - when: 'OPD for agentic coding / offline cached teacher (SWE-OPD)'
    reason: 'OPD remains matching; SWE-OPD is agentic-coding OPD with a cached teacher'
    use_instead: method:swe-opd
  - when: 'shared-batch stochastic horizons OPD (SH-OPD; not matching default)'
    reason: 'OPD remains full-horizon matching; SH-OPD samples a shared batch horizon'
    use_instead: method:sh-opd
  - when: 'experience-calibrated multi-turn teacher weights (ECOD; not matching default)'
    reason: 'OPD remains matching; ECOD reweights teacher losses from student experience'
    use_instead: method:ecod
  - when: 'OPD as a teacher-SFT backdoor propagation channel'
    reason: 'Gotcha: OPD transfers teacher SFT backdoors with tiny trigger exposure; does not retarget matching'
    use_instead: paper:opd-backdoor-propagation
  - when: 'fold N teacher layers into a shared loop then FKL+CE (Concertina; not reverse-KL OPD)'
    reason: 'OPD remains reverse-KL matching; Concertina folds teacher layers into a looped student'
    use_instead: method:concertina
  - when: 'forward-KL from teacher highest-prob vocab fraction (Sparse Teacher Support; not reverse-KL OPD)'
    reason: 'OPD remains reverse-KL matching; Sparse Teacher Support is a forward-KL vocab-support cut'
    use_instead: method:sparse-teacher-support
  - when: 'multi-agent communication as token-level OPSD credit (OPSD4MAS; not matching default)'
    reason: 'OPD remains matching; OPSD4MAS turns communication into token-level self-distill credit'
    use_instead: method:opsd4mas
  - when: 'bootstrapped OPSD then OPD (BOPD; not matching default)'
    reason: 'OPD remains matching; BOPD retires a privileged OPSD teacher then distills a fresh init'
    use_instead: method:bopd
  - when: 'failure-only LCS action-sequence OPD (LCS-OPD; not matching default)'
    reason: 'OPD remains matching; LCS-OPD selects a same-task success by longest common action subsequence'
    use_instead: method:lcs-opd
  - when: 'on-policy mid-training distillation (OPMD-CPT; not post-train matching)'
    reason: 'OPD remains post-train matching; OPMD-CPT is reverse-KL continual pretrain'
    use_instead: method:opmd-cpt
  - when: 'observation-aligned MOPD for VL agents (Reframe)'
    reason: 'OPD remains matching; Reframe is multimodal teacher mix on a GD-GRPO host'
    use_instead: method:reframe
  - when: 'DRO domain-mixture scheduling for multi-teacher OPD (RDS-MOPD)'
    reason: 'OPD remains matching; RDS-MOPD schedules domain shares across teachers'
    use_instead: method:rds-mopd
  - when: 'mine discarded GRPO checkpoints via HCN+LAD (Agentic-OPD)'
    reason: 'OPD remains reverse-KL matching; Agentic-OPD mines discarded GRPO checkpoints'
    use_instead: method:agentic-opd
  - when: 'OPD train-inference mismatch / FP8 first-last BF16'
    reason: 'Gotcha: OPD tolerates mismatch that breaks RL; all-layer FP8 still fails; does not retarget matching'
    use_instead: paper:opd-train-infer-mismatch
  - when: 'prefix-20% overlap-gated α-divergence OPD (O2PD)'
    reason: 'OPD remains full-token reverse-KL matching; O2PD gates FKL/RKL on a prefix'
    use_instead: method:o2pd
  - when: 'failure profiling + branching-point reachability SFT (FPRT; not OPD matching)'
    reason: 'OPD remains matching; FPRT constructs an SFT corpus from profiled failures'
    use_instead: method:fprt
  - when: 'parameter-prior MOPD (experts as trainable mixing coefficients; P2-MOPD)'
    reason: 'OPD remains single-teacher matching; P2-MOPD is multi-teacher parameter priors'
    use_instead: method:p2-mopd
  - when: 'strong-to-weak OPD vs GRPO FLOPs (external teacher loses; self-GRPO + MOPD wins)'
    reason: 'Gotcha: external-teacher reverse-KL OPD loses to GRPO per FLOP; does not retarget matching'
    use_instead: paper:opd-grpo-flops
  - when: 'black-box step queries then SFT when the teacher hides CoT (Stepwise Querying)'
    reason: 'OPD remains matching when teacher logp is available; Stepwise Querying is black-box SFT'
    use_instead: method:stepwise-querying
  - when: 'EMA teacher-student displacement replaces Muon momentum (Muon-RT)'
    reason: 'OPD remains matching; Muon-RT is a Muon-family optimizer for EMA self-distillation'
    use_instead: method:muon-rt
  - when: 'steering-vector residual-stream hook in SFT/distill (SV-Training)'
    reason: 'OPD remains matching; SV-Training injects a steering direction during teacher-forced distill'
    use_instead: method:sv-training
  - when: 'adaptive teacher prefix splice for long-sequence OPD (ATI-OPD)'
    reason: 'OPD remains matching; ATI-OPD repairs drifted prefixes'
    use_instead: method:ati-opd
  - when: 'calibrated multi-teacher OPD for dynamic MoE (C-MOPD)'
    reason: 'OPD remains single-teacher matching; C-MOPD is calibrated Top-K MOPD'
    use_instead: method:c-mopd
  - when: 'entropy-shape correlation predicts the OPD teacher (ESC)'
    reason: 'Gotcha/protocol on where-to-branch; does not retarget OPD'
    use_instead: paper:opd-entropy-shape
  - when: 'rollout-free multi-task consolidation from domain-RL history (DoubleFree)'
    reason: 'OPD remains matching; DoubleFree consolidates historical RL traces without live rollouts'
    use_instead: method:doublefree
  - when: "gradient-informed filtering of distillation tokens inside distillation-augmented RL (GIFT)"
    reason: "OPD remains matching; GIFT keeps distillation tokens whose gradient agrees with the RL objective"
    use_instead: "method:gift"
  - when: "advantage-gated on-policy distillation (AOPD / when to follow the teacher)"
    reason: "OPD remains matching at every student state; AOPD follows the teacher only when the advantage says it helps the student"
    use_instead: "method:aopd"
  - when: "minimal-edit on-policy distillation for multimodal reasoning (Edit-OPD)"
    reason: "OPD remains token matching; Edit-OPD edits the student's own trajectory instead of imitating a full teacher trace"
    use_instead: "method:edit-opd"
  - when: "frontier / learning-edge on-policy distillation for multi-turn agents (Frontier-OPD)"
    reason: "OPD remains matching; Frontier-OPD supervises only decision states on the student's learning frontier"
    use_instead: "method:frontier-opd"
  - when: "reverse-KL OPD statistical guarantees and coverage limits"
    reason: "Gotcha on reverse-KL coverage / teacher-payload; does not retarget OPD"
    use_instead: "paper:reverse-kl-limits"
  - when: "hierarchical on/off-policy level for LLM agent distillation"
    reason: "Gotcha: history policy vs token-prefix policy; does not retarget OPD"
    use_instead: "paper:hier-agent-distill"
  - when: "common-support distillation for cross-tokenizer knowledge transfer (CSD)"
    reason: "OPD remains same-tokenizer matching; CSD is cross-tokenizer common-support"
    use_instead: "method:csd"
  - when: "conflict-aware joint RL and distillation (CORD)"
    reason: "OPD remains matching; CORD projects conflicting RL and distillation gradients once per mini-batch"
    use_instead: "method:cord"
  - when: "family-native reasoning traces when the teacher hides CoT (TraceForge)"
    reason: "OPD needs teacher logp or tokens; TraceForge regenerates a student-family trace from context plus the teacher's answer"
    use_instead: "method:traceforge"
  - when: "synthesize data for OPD (Ask-to-Distill)"
    reason: "OPD remains matching; Ask-to-Distill synthesizes the prompt bank"
    use_instead: "method:ask-to-distill"
  - when: "projected distillation of failed student attempts into close correct targets"
    reason: "OPD remains matching on student rollouts; projected distillation edits failed attempts"
    use_instead: "method:projected-distillation"
  - when: "on-policy transition distillation (layer-to-layer logp increments)"
    reason: "OPD remains final-layer matching; OPTD also matches transitions"
    use_instead: "method:optd"
  - when: "adaptive pullback at OPD penalty jumps (AP-OPD)"
    reason: "OPD remains matching; AP-OPD rescales supervision after penalty jumps"
    use_instead: "method:ap-opd"
  - when: "reward-free teacher repair for agentic OPD (R2S)"
    reason: "OPD remains matching; R2S repairs a myopic teacher scorer first"
    use_instead: "method:r2s"
  - when: "native safety reuse via OPD (small-to-large safety pretrain transfer)"
    reason: "Gotcha/reuse path: native safety can travel through OPD; still not a matching default"
    use_instead: "paper:native-safety-opd"
  - when: "success-preserving agentic OPD overshoot (SPOD)"
    reason: "OPD remains matching; SPOD masks teacher conflict on protected successes"
    use_instead: "method:spod"
  - when: "credit-aware tool-use OPD (ToolOPD)"
    reason: "OPD remains uniform token matching; ToolOPD is outcome-asymmetric action credit"
    use_instead: "method:toolopd"
  - when: "contextual-digest takeover OPD (CD-OPD)"
    reason: "OPD remains takeover matching; CD-OPD inserts a teacher digest then meta-reweights"
    use_instead: "method:cd-opd"
  - when: "recovery-aligned iterative layer prune via OPD (LOOP)"
    reason: "OPD remains matching; LOOP iterates prune and recover"
    use_instead: "method:loop-opd"
  - when: "trace-bridged self-distillation when teacher logp is missing"
    reason: "OPD needs teacher logp; BSD uses a same-model self-teacher over an external trace"
    use_instead: "method:bridged-self-distill"
  - when: "OPD learning vs forgetting / teacher-source retention (OPDArena)"
    reason: "Gotcha: SFT teachers forget more under OPD than RLVR teachers; does not retarget matching"
    use_instead: "paper:opdarena"
  - when: "group-relative sequence credit for OPD (GR-OPD)"
    reason: "OPD remains matching; GR-OPD aggregates token feedback into sequence credit"
    use_instead: "method:gr-opd"
  - when: "relational / similarity OPD (SimOPD)"
    reason: "OPD remains token matching; SimOPD matches teacher similarity distributions"
    use_instead: "method:simopd"
  - when: "on-policy mechanism distillation beyond output supervision (OPMD)"
    reason: "OPD remains output matching; OPMD transfers student-compatible intermediate computation"
    use_instead: "method:opmd"
  - when: "Leader-Searcher-Answerer hierarchical OPD (MultiAgent-OPD)"
    reason: "OPD remains single-agent matching; MultiAgent-OPD jointly trains a search team"
    use_instead: "method:multiagent-opd"
  - when: "one-step prefix-augmented OPD for continued pretrain (PA1-OPD)"
    reason: "OPD remains post-train student matching; PA1-OPD adds one student token at corpus prefixes"
    use_instead: "method:pa1-opd"
  - when: "critique-guided rewrite of incorrect rollouts then privileged scoring (CriticOPD)"
    reason: "OPD assumes teacher recoverability; CriticOPD restores it on incorrect prefixes"
    use_instead: "method:criticopd"
  - when: "action-level OPD without teacher token probabilities"
    reason: "OPD remains token matching; ActionOPD aligns semantic actions"
    use_instead: "method:actionopd"
  - when: "where the teacher's advantage lives along student trajectories (token-flip diagnostic)"
    reason: "Gotcha on OPD corrections; does not retarget matching"
    use_instead: "paper:opd-teacher-advantage"
  - when: "(M)OPD IND consolidation vs OOD forgetting after RL"
    reason: "Gotcha: in-distribution (M)OPD can mask OOD drops below base; does not retarget OPD"
    use_instead: "paper:opd-ood-consolidation"
  - when: "branch-parallel OPD for speculative drafters (SpecOPD; not text matching)"
    reason: "OPD remains student matching; SpecOPD trains SD drafters"
    use_instead: "method:specopd"
  - when: "OPD restricted to problems the student fails"
    reason: "Fail-set OPD degrades accuracy while KL drops; keep a non-failure mix"
    use_instead: "paper:opd-failure-problems"
  - when: "bilevel learned token weights from post-update validation loss"
    reason: "OPD remains matching; MetaOPD learns keep-weights from a virtual student update"
    use_instead: "method:metaopd"
  - when: "probability-space token keep-mask that downweights low-low tokens"
    reason: "OPD remains matching; DIAL-OPD scores sampled tokens by log-mean probability"
    use_instead: "method:dial-opd"
  - when: "offline initial-student rollouts instead of live on-policy sampling"
    reason: "Live OPD wins only at high initial overlap; Semi-OPD freezes init rollouts otherwise"
    use_instead: "method:semi-opd"
  - when: "OPD vanishing learning signals / larger-scale teacher plateaus"
    reason: "Larger-scale teachers can starve OPD gradients; self-RL teachers recovered in that study"
    use_instead: "paper:opd-vanishing-signals"
  - when: "reverse-KL OPD to inject facts the student does not already have"
    reason: "Reverse-KL OPD transfers compositional skill, not new knowledge"
    use_instead: "paper:opd-skill-not-knowledge"
  - when: "cross-tokenizer OPD (strict 1:1 coverage / student-selected top-16 shared-vocab reverse-KL)"
    reason: "OPD remains same-tokenizer matching; Cross-Tokenizer OPD owns disagreeing vocabs"
    use_instead: "method:cross-tokenizer-opd"
  - when: "negative-policy rollouts complement teacher OPD when overlap is low"
    reason: "OPD remains matching; NP-OPD adds negative-policy rollouts"
    use_instead: "method:np-opd"
  - when: "OPD used for safety alignment / backdoor transfer risk"
    reason: "A backdoored safety teacher transfers hidden behavior under OPD"
    use_instead: "paper:opd-safety-backdoor"
  - when: "safety-preserving OPD token mask (SP-OPD; not matching default)"
    reason: "OPD remains matching; SP-OPD masks KL terms that conflict with a safety reference"
    use_instead: "method:sp-opd"
  - when: "RL-train the teacher on fixed student prefixes then freeze before distillation"
    reason: "OPD keeps a frozen teacher; Prep-OPD is prepare-then-freeze, SCOUT is interleaved"
    use_instead: "method:prep-opd"
  - when: "SMC / sequence-level power distillation from a frozen teacher (one generation)"
    reason: "OPD is token-level reverse-KL; OPPD trains against a sequence-level power distribution"
    use_instead: "method:oppd"
  - when: "adaptive per-trajectory OPD rollout horizon via first-passage of low teacher–student compatibility"
    reason: "OPD remains matching; Flash-OPD stops rollouts at a compatibility first-passage"
    use_instead: "method:flash-opd"
  - when: "latent OPD collapse / last-layer crossfade into token OPD"
    reason: "OPD remains the matching default; LastOPD is a latent-collapse schedule on reverse top-k OPD"
    use_instead: "method:lastopd"
  - when: "Direct-OPD / weak-to-strong policy-shift token selection by teacher–ref JSD"
    reason: "OPD is strong-teacher matching; S2D-OPD is a Direct-OPD keep-mask"
    use_instead: "method:s2d-opd"
  - when: "sample-efficient / off-policy OPD (Huber quadratic matching + replay)"
    reason: "OPD remains the matching default; LSPD is least-square + entropy with optional replay"
    use_instead: "method:lspd"
  - when: "maximal-coupling-routed teacher supervision / TRB accept-correction routing"
    reason: "OPD is student-rollout reverse-KL; SAKI routes TRB coupling events"
    use_instead: "method:saki"
  - when: "adapting the OPD teacher on student prefixes / off-policy teacher, not frozen-teacher OPD"
    reason: "OPD keeps a frozen teacher; SCOUT RL-adapts the teacher on student prefixes"
    use_instead: "method:scout"
  - when: "distilling RL gains via representation residuals rather than logits"
    reason: "OPD is reverse-KL matching; RIDE extrapolates RL-induced hidden-state residuals"
    use_instead: "method:ride"
  - when: "multi-task OPD and teacher can be wrong on some tasks"
    reason: "OPD ignores joint outcomes; DuoOPD gates direction and teacher support from who was correct"
    use_instead: "method:duoopd"
  - when: "multi-turn agent OPD at pivotal early mistakes (prevent reverse-KL + recover forward-KL)"
    reason: "OPD is matching; PivotOPD is prevent+recover at pivotal turns"
    use_instead: "method:pivotopd"
  - when: "act-first / reason-later multi-turn OPD (inverse dynamics + async full-response distill)"
    reason: "OPD waits for think-then-act; ActFirst-OPD acts via inverse dynamics then distills asynchronously"
    use_instead: "method:actfirst-opd"
  - when: "rubric-privileged OPD warm start before rubric-based RL"
    reason: "OPD remains matching distillation; RP-OPD is a rubric-privileged warm start then rubric RL"
    use_instead: "method:rp-opd"
last_reviewed: '2026-12-17'
papers:
  - paper:sasr-opd-defense
  - paper:dsd
  - paper:scout-opd
  - paper:dige
  - paper:sens
  - paper:adaopd
  - paper:trod
  - paper:care-opd
  - paper:uni-mopd
  - paper:cot-proxy
  - paper:bac-mopd
  - paper:rollout-reuse
  - paper:state-kl-opd
  - paper:copd
  - paper:opd-token-order
  - paper:swe-opd
  - paper:sh-opd
  - paper:ecod
  - paper:opd-backdoor-propagation
  - paper:sparse-teacher-support
  - paper:opsd4mas
  - paper:bopd
  - paper:lcs-opd
  - paper:opmd-cpt
  - paper:opd-train-infer-mismatch
  - paper:reframe
  - paper:rds-mopd
  - paper:agentic-opd
  - paper:fprt
  - paper:p2-mopd
  - paper:opd-grpo-flops
  - paper:o2pd
  - paper:opd-ood-consolidation
  - paper:specopd
  - paper:opd-entropy-shape
  - paper:reverse-kl-limits
  - paper:hier-agent-distill
  - paper:native-safety-opd
  - paper:opdarena
  - paper:opd-teacher-advantage
  - paper:pa1-opd
  - paper:criticopd
  - paper:actionopd
  - paper:opd-failure-problems
  - paper:opd-vanishing-signals
  - paper:opd-skill-not-knowledge
  - paper:opd-safety-backdoor
  - paper:sp-opd
  - paper:cross-tokenizer-opd
  - paper:np-opd
  - paper:rethink-mopd
  - paper:prep-opd
  - paper:oppd
  - paper:flash-opd
  - paper:opd
  - paper:opd-one-example
  - paper:opd-hard-cot-selection
  - paper:opd-eos
  - paper:opd-same-family-scaling
  - paper:opd-gains-collapse
  - paper:on-policy-or-off-policy
  - paper:divergence-entropy-distillation
  - paper:gr-opd
  - paper:simopd
  - paper:opmd
  - paper:multiagent-opd
  - paper:progressive-misalignment
recipes:
  - recipe:opd
claims:
  - benchmark: "GSM8k / HumanEval / MT-Bench Student Distillation"
    metric: "distillation task accuracy"
    value: "Default SOTA for student distillation"
    baseline: "GKD / Offline SFT"
    date: "2026-08-26"
    verified: true
    notes: "Generalized divergence matching on student-generated rollouts."
tags:
  - post-training
  - distillation
  - on-policy
  - opd
  - sota
---

# OPD (On-Policy Distillation)

## Method Overview
OPD (On-Policy Distillation) is the state-of-the-art framework for distilling large frontier teachers into compact local student models:
1. **Student Rollout Generation**: Samples token sequences from the *student* policy rather than teacher traces.
2. **Generalized Divergence Scoring**: Evaluates student tokens using teacher forward log-probabilities with reverse or mixed KL divergence.

## When to Use
- Default SOTA method for distilling reasoning and conversational capabilities into small student models.

## Relation to Existing SOTA
- Remains the single-teacher student-distillation default. For a privileged same-model teacher that sees the gold solution, use `method:vista` instead of vanilla OPSD; that does not replace OPD.
- Optional filter when a verifier is available: `method:ra-opd`. Sampled-token pass@k entropy plug-in: `method:ida-opd`. Teacher-free train-time self-adaptation is `method:opsa` and does not replace OPD when a strong teacher is the goal.
- Data-efficiency companion (`paper:opd-one-example`, `method:opd-one-example`): OPD is data-overfed but algorithm-starved. One query recovers most full-data gain; ~16 semantically diverse queries match full-data / MOPD. Prefer semantic diversity over volume. Does not change this method's status.
- Hard-CoT selection sibling (`paper:opd-hard-cot-selection`, `method:opd-hard-cot-selection`): hard/long-CoT examples drive gains, not high token entropy; 8 hard can match 17K. Does not replace this method or OPD-II.
- Self-extrapolating teacher (`method:rise`): no external teacher; needs RLVR grounding. Does not replace OPD when a white-box teacher is the goal.
- Tool-using OPKD (`method:pta`): student-induced but teacher-committed rollouts; tool calls execute only after the teacher verifies the turn. Does not replace OPD for plain text distillation.
- Prompt-level teacher gate (`method:tgopd`): verifier-scored teacher probes then exclusive OPD vs GRPO. Does not replace this method.
- Sparse token-budget plug-in (`method:sparse-opd-supervision`): 1–2 tokens per trajectory (~0.05%) can match/beat full-token OPD. Does not replace this method.
- Sparse-OPD reliability plug-in (`method:ier-opd`): information-efficiency ratio (gradient SNR under an optimal scalar baseline) fused with usefulness. 0.1%–1% budgets match/exceed full OPD. Does not replace this method.
- Sequential stack (`method:opd-then-rlvr`): OPD then RLVR beats joint one-step fusion when both are used. Does not replace this method or CISPO.
- Optional TSD calibration (`method:cal-opd`): residual discrepancy beyond a probed teacher-self-deviation region. Signal calibration during OPD. Does not replace this method, VISTA, or RetireOPD.
- Latent-collapse schedule (`method:lastopd`): last-layer pre-head latent term, then a ~10-step crossfade into token OPD. Does not replace this method. Same-lineage latent-only can stay on OPRD-Vanilla.
- Direct-OPD JSD keep-mask (`method:s2d-opd`): keep top ~10% student states by teacher–reference JSD. Does not replace this method.
- Multi-stage agent continual learning (`method:aclarena`) compares MMOPD / SDFT / merge then proposes MLE. Does not replace this method or Open-MOPD. Label-routed MOPD of SWE category experts is `method:category-aware-swe-experts`.

## Gotchas & Failure Modes
- Do not scale the prompt set when 16-shot already matches full-data OPD. The remaining gap is student absorption / step-efficiency (`method:opd-one-example`).
- Prefer hard/long-CoT over easy short traces when ranking a small set (`method:opd-hard-cot-selection`). Do not treat that as OPD-II's diversity finding.
- Sampled-token OPD can raise pass@1 while flattening pass@k. That is `method:ida-opd`, not more data.
- Teacher/student EOS ids can disagree even when declared stop sets match (`paper:opd-eos`, `arXiv:2609.20511`). The teacher puts stop mass on a token the student never samples; length inflates into the budget. Aligning decode stops is not enough. Score equivalent EOS tokens as one semantic stop (`method:opd-eos`, `EOS_MODE=semantic_class`). A later K2-Horizon inflation mode can remain after alignment. Does not replace this method.
- Same-family OPD scaling (`paper:opd-same-family-scaling`, `arXiv:2609.32722`): early useful-transfer is linear in \(\sqrt{\mathrm{KL}}\) from the student init; peak gold score improves with teacher scale only up to roughly the student's scale; at a matched score, smaller teachers transfer better. Claim note, not a new method.

## Supersession
- Supersedes `method:on-policy-distillation` (GKD baseline) as the primary distillation reference.
