---
id: task:student-distillation
type: task
title: "Small Local Student Distillation from Strong Teacher"
domain: "post-training"
summary: "Distilling reasoning and conversational capabilities from multi-hundred-billion parameter frontier teachers into small local student models."
redirects:
  - when: "sign-stratified |A_t| keep-mask on reverse-KL OPD (DSD; not global |A_t| ranking / not IER / not library TIDE)"
    to: "method:dsd"
  - when: "anti-OPD defense via student-conditioned signal decoupling (SASR; not a training method / not SP-OPD)"
    to: "paper:sasr-opd-defense"
  - when: "student continuation outcomes tilt teacher targets at Q2 prefixes (SCOUT-OPD; not OPD default / not SCOUT teacher RL)"
    to: "method:scout-opd"
  - when: "granularity-decoupled privileged OPD then RLVR (DIGE; not OPD default / not VISTA)"
    to: "method:dige"
  - when: "needs-driven synthesizer then OPD then GRPO after one cold-start (SENS; not OPD default / not J-Zero)"
    to: "method:sens"
  - when: "black-box teacher locates earliest wrong step then placebo-calibrated self-teacher (MinCPSD; not OPD default / not VISTA)"
    to: "method:mincpsd"
  - when: "safety-preserving token mask on OPD (SP-OPD; not OPD default / not OPSA)"
    to: "method:sp-opd"
  - when: "calibrated reward-extrapolation multi-teacher OPD of flow-matching (CARE-OPD-flow; not prefix-replay CARE-OPD / not CARE-PO / not Open-MOPD default)"
    to: "method:care-opd-flow"
  - when: "off-policy hindsight distillation of teacher GRPO traces (OPHD; not live reverse-KL OPD / not Rollout Reuse / not CARE-OPD)"
    to: "method:ophd"
  - when: "K-way restricted FKL + windowed rollouts / lagged sync (DWC; not Flash-OPD / not SH-OPD / not Sparse Teacher Support / not ResOPD)"
    to: "method:dwc"
  - when: "routing-preserving IS for MOPD (VISTA-MOPD; not gold-solution VISTA / not Open-MOPD default / not MOPD-Router)"
    to: "method:vista-mopd"
  - when: "style-gap adaptive OPD/SFT mix for medical VLMs (AdaOPD-style; not prefix-replay AdaOPD)"
    to: "method:adaopd-style-gap"
  - when: "adaptive OPD for multi-turn agents / prefix replay of teacher histories (AdaOPD; not CARE-OPD / not ReOPD)"
    to: "method:adaopd"
  - when: "time-reversal OPD for Video-LLMs (TROD; not OraRL / not PhysOPSD)"
    to: "method:trod"
  - when: "sampled-token OPD at decision forks + Bradley-Terry (FPD; not BranchOPD / not SAKI / not RouteOPD)"
    to: "method:fork-preference-distillation"
  - when: "progress-aware FKL/RKL from answer-readiness (Delta-OPD; not PivotOPD / not LookAheadOPD)"
    to: "method:progress-aware-opd"
  - when: "short-horizon lookahead at teacher-student action disagreements (LookAheadOPD; not Delta-OPD)"
    to: "method:lookaheadopd"
  - when: "privileged teachers as thinking switches / reverse alignment (TRA; not VISTA / not NSD)"
    to: "method:teacher-reversal-alignment"
  - when: "three-signal fusion of verifier + teacher discrepancy + teacher adaptation (MOPA; not Open-MOPD default / not OPDVR)"
    to: "method:mopa"
  - when: "more informed RAG teachers, less reliable OPD (gold evidence vs answer-only)"
    to: "paper:privileged-opd-rag"
  - when: "uniform merge then short full-vocab reverse-KL MOPD (Uni-MOPD; not Open-MOPD default / not BaC-MOPD)"
    to: "method:uni-mopd"
  - when: "prefix-replay OPD (CARE-OPD; not SWE-OPD / not CARE-PO)"
    to: "method:care-opd"
  - when: "action-only distill with empty think block / CoT-proxies (CoT-Proxy; not ActionOPD / not Muted Distillation)"
    to: "method:cot-proxy"
  - when: "branch-and-consolidate multi-teacher OPD of drifted specialists (BaC-MOPD; not Open-MOPD default)"
    to: "method:bac-mopd"
  - when: "verifier-grounded dense OPD via teacher implicit reward (VOPD; not OPDVR ReLU gating / not gold-solution VISTA)"
    to: "method:vopd"
  - when: "dual-branch strong/weak teacher contrast at student prefixes (cOPD; not COPD communicative OPD / not Open-MOPD)"
    to: "method:contrastive-opd"
  - when: "hide student thoughts from the OPD teacher / tail-only reverse-KL (Muted Distillation; not OPD-EOS)"
    to: "method:muted-distillation"
  - when: "convert the student to cross-token recurrence during OPD (Recurrent Student OPD; not ELR / not Concertina)"
    to: "method:recurrent-student-opd"
  - when: "reuse teacher GRPO traces as SFT/DPO instead of regenerating (Rollout Reuse; not live reverse-KL OPD)"
    to: "method:rollout-reuse"
  - when: "state-conditioned FKL/RKL OPD from student coverage of teacher top-p (State-KL OPD; not Cal-OPD / not AOPD)"
    to: "method:state-kl-opd"
  - when: "black-box NL consult then privileged OPSD+RL (COPD; not matching default / not ActionOPD)"
    to: "method:copd"
  - when: "skill-conditioned teacher rollouts then SFT (AutoMaster / Skill-FT; not matching default)"
    to: "method:automaster"
  - when: "MLLM crop-filter privileged OPSD (VisAlloc; not matching default / not Where-OPD)"
    to: "method:visalloc"
  - when: "which tokens / order / reverse-KL vanishing in OPD objectives"
    to: "paper:opd-token-order"
  - when: "VLM GSPO teachers then MOPD then MixRL (M3OPD-Reasoner; not Open-MOPD / not Reframe observation mix)"
    to: "method:m3opd-reasoner"
  - when: "OPD for agentic coding / offline cached teacher (SWE-OPD)"
    to: "method:swe-opd"
  - when: "shared-batch stochastic horizons OPD (SH-OPD; not Flash-OPD first-passage)"
    to: "method:sh-opd"
  - when: "experience-calibrated multi-turn teacher weights (ECOD; not matching default)"
    to: "method:ecod"
  - when: "OPD as a teacher-SFT backdoor propagation channel"
    to: "paper:opd-backdoor-propagation"
  - when: "pretraining optimizer gains do not transfer to short-horizon KL distill"
    to: "paper:optimizer-kl-distill"
  - when: "fold N teacher layers into a shared loop then FKL+CE (Concertina; not reverse-KL OPD)"
    to: "method:concertina"
  - when: "forward-KL from teacher's highest-prob vocab fraction (Sparse Teacher Support; not reverse-KL OPD)"
    to: "method:sparse-teacher-support"
  - when: "multi-agent communication as token-level OPSD credit (OPSD4MAS; not matching default)"
    to: "method:opsd4mas"
  - when: "on-policy mid-training distillation (OPMD-CPT; not post-train mechanism OPMD)"
    to: "method:opmd-cpt"
  - when: "bootstrapped OPSD then OPD (BOPD; not matching default)"
    to: "method:bopd"
  - when: "failure-only LCS action-sequence OPD (LCS-OPD; not matching default)"
    to: "method:lcs-opd"
  - when: "file-based coding-agent memory via async OPD (CAMP-II; not matching default)"
    to: "method:camp-ii"
  - when: "observation-aligned MOPD for VL agents (Reframe)"
    to: "method:reframe"
  - when: "DRO domain-mixture scheduling for multi-teacher OPD (RDS-MOPD)"
    to: "method:rds-mopd"
  - when: "mine discarded GRPO checkpoints via HCN+LAD (Agentic-OPD)"
    to: "method:agentic-opd"
  - when: "OPD train-inference mismatch / FP8 first-last BF16"
    to: "paper:opd-train-infer-mismatch"
  - when: "prefix-20% overlap-gated α-divergence OPD (O2PD; not default reverse-KL)"
    to: "method:o2pd"
  - when: "parameter-prior MOPD (experts as trainable mixing coefficients; P2-MOPD)"
    to: "method:p2-mopd"
  - when: "failure profiling + branching-point reachability SFT (FPRT; not OPD matching)"
    to: "method:fprt"
  - when: "strong-to-weak OPD vs GRPO FLOPs (external teacher loses; self-GRPO + MOPD wins)"
    to: "paper:opd-grpo-flops"
  - when: "branch-parallel OPD for speculative drafters (SpecOPD; not text matching)"
    to: "method:specopd"
  - when: "(M)OPD IND consolidation vs OOD forgetting after RL"
    to: "paper:opd-ood-consolidation"
  - when: "observation-coordinated reverse/forward KL OPD (OC-OPD)"
    to: "method:oc-opd"
  - when: "Bernoulli token-prob matching OPD (high-confidence student tokens)"
    to: "method:bernoulli-opd"
  - when: "ordinal top-K OPD without probability values (O3PD)"
    to: "method:order-only-opd"
  - when: "knowledge-injection OPD under information asymmetry (APD)"
    to: "method:adaptive-policy-distill"
  - when: "evidence-paired document OPD against evidence bypass (EP-OPD)"
    to: "method:ep-opd"
  - when: "black-box step queries then SFT when the teacher hides CoT (Stepwise Querying)"
    to: "method:stepwise-querying"
  - when: "EMA teacher-student displacement replaces Muon momentum (Muon-RT)"
    to: "method:muon-rt"
  - when: "steering-vector residual-stream hook in SFT/distill (SV-Training)"
    to: "method:sv-training"
  - when: "adaptive teacher prefix splice for long-sequence OPD (ATI-OPD)"
    to: "method:ati-opd"
  - when: "calibrated multi-teacher OPD for dynamic MoE (C-MOPD)"
    to: "method:c-mopd"
  - when: "entropy-shape correlation predicts the OPD teacher (ESC)"
    to: "paper:opd-entropy-shape"
  - when: "teacher-guided geometric-mixture OPD rollouts (MPOPD)"
    to: "method:mpopd"
  - when: "unified discrete-diffusion cross-paradigm OPD (NLD-Uni; not text OPD default)"
    to: "method:nld-uni"
  - when: "rollout-free multi-task consolidation from domain-RL history (DoubleFree)"
    to: "method:doublefree"
  - when: "gradient-informed filtering of distillation tokens inside distillation-augmented RL (GIFT)"
    to: "method:gift"
  - when: "advantage-gated on-policy distillation (AOPD / when to follow the teacher)"
    to: "method:aopd"
  - when: "minimal-edit on-policy distillation for multimodal reasoning (Edit-OPD)"
    to: "method:edit-opd"
  - when: "frontier / learning-edge on-policy distillation for multi-turn agents (Frontier-OPD)"
    to: "method:frontier-opd"
  - when: "reverse-KL OPD statistical guarantees and coverage limits"
    to: "paper:reverse-kl-limits"
  - when: "hierarchical on/off-policy level for LLM agent distillation"
    to: "paper:hier-agent-distill"
  - when: "common-support distillation for cross-tokenizer knowledge transfer (CSD)"
    to: "method:csd"
  - when: "conflict-aware joint RL and distillation (CORD)"
    to: "method:cord"
  - when: "family-native reasoning traces when the teacher hides CoT (TraceForge)"
    to: "method:traceforge"
  - when: "capability-aware multi-teacher OPD (CA-MOPD)"
    to: "method:ca-mopd"
  - when: "synthesize data for OPD (Ask-to-Distill)"
    to: "method:ask-to-distill"
  - when: "projected distillation of failed student attempts into close correct targets"
    to: "method:projected-distillation"
  - when: "on-policy transition distillation (layer-to-layer logp increments)"
    to: "method:optd"
  - when: "adaptive pullback at OPD penalty jumps (AP-OPD)"
    to: "method:ap-opd"
  - when: "reward-free teacher repair for agentic OPD (R2S)"
    to: "method:r2s"
  - when: "native safety reuse via OPD (small-to-large safety pretrain transfer)"
    to: "paper:native-safety-opd"
  - when: "success-preserving agentic OPD overshoot (SPOD)"
    to: "method:spod"
  - when: "credit-aware tool-use OPD (ToolOPD)"
    to: "method:toolopd"
  - when: "contextual-digest takeover OPD (CD-OPD)"
    to: "method:cd-opd"
  - when: "recovery-aligned iterative layer prune via OPD (LOOP)"
    to: "method:loop-opd"
  - when: "trace-bridged self-distillation when teacher logp is missing"
    to: "method:bridged-self-distill"
  - when: "OPD learning vs forgetting / teacher-source retention (OPDArena)"
    to: "paper:opdarena"
  - when: "group-relative sequence credit for OPD (GR-OPD)"
    to: "method:gr-opd"
  - when: "relational / similarity OPD (SimOPD)"
    to: "method:simopd"
  - when: "on-policy mechanism distillation beyond output supervision (OPMD)"
    to: "method:opmd"
  - when: "Leader-Searcher-Answerer hierarchical OPD (MultiAgent-OPD)"
    to: "method:multiagent-opd"
  - when: "MoE bidirectional high-k then distill-back OPD (MoEvolve)"
    to: "method:moevolve"
  - when: "gated policy-shift OPD using an intermediate teacher checkpoint (Waypoint-OPD)"
    to: "method:waypoint-opd"
  - when: "OPD curriculum for long-horizon multimodal search (easy↔hard Refine)"
    to: "method:mmsearch-opd"
  - when: "training-free / forward-only fusion of same-base specialists"
    to: "method:training-free-opd"
  - when: "skill-decoupled OPD for unified VLMs (SCOPED)"
    to: "method:scoped"
  - when: "bilevel learned token weights from post-update validation loss (MetaOPD)"
    to: "method:metaopd"
  - when: "probability-space token keep-mask that downweights low-low tokens (DIAL-OPD)"
    to: "method:dial-opd"
  - when: "offline initial-student rollouts instead of live on-policy sampling (Semi-OPD)"
    to: "method:semi-opd"
  - when: "multi-teacher OPD via teacher-minus-base logit shifts (Delta-MOPD)"
    to: "method:delta-mopd"
  - when: "ultra-low-bit QAT recovery via on-policy reverse-KL (OnlineQAT)"
    to: "method:onlineqat"
  - when: "rollout-free step-aligned privileged distillation of a reference solution (SAPD)"
    to: "method:sapd"
  - when: "OPD vanishing learning signals / larger-scale teacher plateaus"
    to: "paper:opd-vanishing-signals"
  - when: "reverse-KL OPD transfers compositional skill but not new facts"
    to: "paper:opd-skill-not-knowledge"
  - when: "cross-tokenizer OPD (strict 1:1 coverage / student-selected top-16 shared-vocab reverse-KL)"
    to: "task:cross-tokenizer-opd"
  - when: "negative-policy rollouts complement teacher OPD when overlap is low"
    to: "method:np-opd"
  - when: "safety-preserving token mask / SP-OPD (not poison-ASR warning / not small-to-large safety reuse)"
    to: "method:sp-opd"
  - when: "OPD used for safety alignment / backdoor transfer risk"
    to: "paper:opd-safety-backdoor"
  - when: "MOPD vs tuned off-policy SFT/Soft-KD confound (training design / GPU-hour cost)"
    to: "paper:rethink-mopd"
  - when: "SMC / sequence-level power distillation from a frozen teacher (one generation)"
    to: "method:oppd"
  - when: "difficulty-gated mixing of OPD teacher signal with GRPO outcome reward"
    to: "method:diffgate"
  - when: "RL-train the teacher on fixed student prefixes then freeze before distillation (prepare-then-freeze)"
    to: "method:prep-opd"
  - when: "adaptive per-trajectory OPD rollout horizon via first-passage of low teacher–student compatibility"
    to: "method:flash-opd"
  - when: "unbiased full-vocab reverse-KL under sparse Top-k / sampled-token OPD payloads (tail residualization)"
    to: "method:resopd"
  - when: "privileged OPD TSD calibration (residual discrepancy during OPD, not teacher retirement)"
    to: "method:cal-opd"
  - when: "Adaptive Retirement of a privileged self-OPD teacher then pure agent RL"
    to: "task:outcome-only-long-horizon-agent-rl"
  - when: "sparse OPD token selection by gradient-estimation reliability (IER), not usefulness keep-mask only"
    to: "method:ier-opd"
  - when: "distill optimized-harness behaviors into weights under a fixed target harness (action-space mismatch)"
    to: "task:harness-distillation"
  - when: "multi-stage agent capability stacking (MMOPD / SDFT / LoRA experts, not Open-MOPD default)"
    to: "task:agent-continual-learning"
  - when: "label-routed multi-teacher OPD of SWE category experts"
    to: "task:swe-agent-category-expert-rl"
  - when: "latent OPD collapse / last-layer crossfade into token OPD"
    to: "method:lastopd"
  - when: "Direct-OPD / weak-to-strong policy-shift token selection by teacher–ref JSD"
    to: "method:s2d-opd"
  - when: "token-level ExpertAlign routing over unlabeled multi-teacher pools (no domain labels, no separate router train)"
    to: "method:mopd-router"
  - when: "domain-feedback-scale calibration of labeled MOPD advantages (not token-share budget or ExpertAlign routing)"
    to: "method:dn-mopd"
  - when: "sample-efficient / off-policy OPD (Huber quadratic student–teacher logp matching + replay)"
    to: "method:lspd"
  - when: "maximal-coupling-routed teacher supervision / TRB accept-correction routing (not default OPD)"
    to: "method:saki"
  - when: "multi-teacher OPD subspace protection / task cycling (not token-share or domain-scale)"
    to: "method:pmopd"
  - when: "adapting the OPD teacher on student prefixes / off-policy teacher, not frozen-teacher OPD"
    to: "method:scout"
  - when: "distilling RL gains via representation residuals rather than logits"
    to: "method:ride"
  - when: "multi-task OPD and teacher can be wrong on some tasks"
    to: "method:duoopd"
  - when: "slow (EMA) / fast student coupling in multi-teacher OPD for capability preservation"
    to: "method:sf-mopd"
  - when: "lexicographic priority multi-objective OPD from reward-specialist teachers"
    to: "method:lmopd"
  - when: "representation-level (hidden-state) multi-teacher OPD"
    to: "method:latent-mopd"
  - when: "rubric-privileged OPD warm start before rubric-based RL"
    to: "method:rp-opd"
  - when: "relative policy-difference transfer of OPD (expert-minus-reference log-ratio residuals)"
    to: "method:rpd-opd"
  - when: "contrastive vision OPD for VLMs (positive/negative crops, visual-token gate)"
    to: "method:cv-opd"
  - when: "state-grounded multi-turn agent OPD (matched interaction state, not frozen-teacher text OPD)"
    to: "method:state-opd"
  - when: "continual synthetic self-distillation of small / on-device models (SDFT rewrite fails)"
    to: "method:synthself"
  - when: "cross-tokenizer chunk credit alignment (CAST), not 1:1 coverage"
    to: "method:cast"
  - when: "branch at uncertain / teacher-disagreement tokens then resample student continuations (BranchOPD)"
    to: "method:branchopd"
  - when: "MC reasoning-tree process uncertainty / contract corpus / online routing during CoT-SFT (UGPC)"
    to: "method:ugpc"
  - when: "AR→discrete-dLLM on-policy distillation rather than AR student matching"
    to: "method:justopd"
  - when: "OPD restricted to problems the student fails (accuracy drops while KL drops)"
    to: "paper:opd-failure-problems"
  - when: "one-step prefix-augmented OPD for continued pretrain (PA1-OPD)"
    to: "method:pa1-opd"
  - when: "cross-teacher guarding of domain-routed MOPD (Road MOPD)"
    to: "method:road-mopd"
  - when: "critique-guided rewrite of incorrect rollouts then privileged scoring (CriticOPD)"
    to: "method:criticopd"
  - when: "action-level OPD without teacher token probabilities"
    to: "method:actionopd"
  - when: "where the teacher's advantage lives along student trajectories (token-flip diagnostic)"
    to: "paper:opd-teacher-advantage"
current_sota:
  - method: method:opd
    as_of: "2026-08-26"
    benchmark: "GSM8k / HumanEval / MT-Bench Student Evaluation"
    metric: "task accuracy vs teacher parity"
    value: "Default SOTA for single-teacher student distillation"
    notes: "OPD 2604.13016 generalized divergence matching on student rollouts."
  - method: method:open-mopd
    as_of: "2026-08-28"
    benchmark: "Multi-Teacher Capability Integration (SmolLM3-3B Benchmark)"
    metric: "oracle ensemble headroom recovery"
    value: "83.4% headroom recovery in a single deployable student"
    notes: "Open-MOPD (2608.19098) fixes multi-teacher imbalance with token-share balancing and gap-aware dynamic budgeting."
methods:
  - method:dsd
  - method:scout-opd
  - method:dige
  - method:sens
  - method:mincpsd
  - method:care-opd-flow
  - method:sp-opd
  - method:ophd
  - method:dwc
  - method:vista-mopd
  - method:adaopd-style-gap
  - method:adaopd
  - method:trod
  - method:fork-preference-distillation
  - method:progress-aware-opd
  - method:lookaheadopd
  - method:teacher-reversal-alignment
  - method:mopa
  - method:uni-mopd
  - method:care-opd
  - method:cot-proxy
  - method:bac-mopd
  - method:vopd
  - method:contrastive-opd
  - method:muted-distillation
  - method:recurrent-student-opd
  - method:rollout-reuse
  - method:state-kl-opd
  - method:copd
  - method:automaster
  - method:visalloc
  - method:m3opd-reasoner
  - method:swe-opd
  - method:sh-opd
  - method:ecod
  - method:concertina
  - method:sparse-teacher-support
  - method:opsd4mas
  - method:opmd-cpt
  - method:bopd
  - method:lcs-opd
  - method:camp-ii
  - method:reframe
  - method:rds-mopd
  - method:agentic-opd
  - method:p2-mopd
  - method:fprt
  - method:o2pd
  - method:specopd
  - method:oc-opd
  - method:bernoulli-opd
  - method:order-only-opd
  - method:adaptive-policy-distill
  - method:ep-opd
  - method:stepwise-querying
  - method:muon-rt
  - method:sv-training
  - method:ati-opd
  - method:c-mopd
  - method:mpopd
  - method:nld-uni
  - method:doublefree
  - method:gift
  - method:aopd
  - method:edit-opd
  - method:frontier-opd
  - method:csd
  - method:cord
  - method:traceforge
  - method:ca-mopd
  - method:ask-to-distill
  - method:projected-distillation
  - method:optd
  - method:ap-opd
  - method:r2s
  - method:spod
  - method:toolopd
  - method:cd-opd
  - method:loop-opd
  - method:bridged-self-distill
  - method:gr-opd
  - method:simopd
  - method:opmd
  - method:multiagent-opd
  - method:moevolve
  - method:waypoint-opd
  - method:mmsearch-opd
  - method:training-free-opd
  - method:scoped
  - method:criticopd
  - method:actionopd
  - method:road-mopd
  - method:pa1-opd
  - method:justopd
  - method:branchopd
  - method:ugpc
  - method:rpd-opd
  - method:cv-opd
  - method:state-opd
  - method:synthself
  - method:cast
  - method:metaopd
  - method:dial-opd
  - method:semi-opd
  - method:delta-mopd
  - method:onlineqat
  - method:sapd
  - method:cross-tokenizer-opd
  - method:np-opd
  - method:oppd
  - method:diffgate
  - method:prep-opd
  - method:flash-opd
  - method:resopd
  - method:opd
  - method:open-mopd
  - method:opdvr
  - method:vista
  - method:tropd
  - method:stable-opd
  - method:opd2
  - method:w2s-opd
  - method:nemotron-cascade-2
  - method:on-policy-distillation
  - method:ra-opd
  - method:opd-one-example
  - method:opd-hard-cot-selection
  - method:ida-opd
  - method:opsa
  - method:rise
  - method:pta
  - method:tgopd
  - method:sparse-opd-supervision
  - method:opd-then-rlvr
  - method:routeopd
  - method:tv-opd
  - method:oprd
  - method:opd-eos
  - method:retireopd
  - method:cal-opd
  - method:ier-opd
  - method:aclarena
  - method:category-aware-swe-experts
  - method:lastopd
  - method:s2d-opd
  - method:mopd-router
  - method:dn-mopd
  - method:lspd
  - method:saki
  - method:pmopd
  - method:scout
  - method:ride
  - method:duoopd
  - method:sf-mopd
  - method:lmopd
  - method:latent-mopd
  - method:rp-opd
last_reviewed: '2026-12-17'
tags:
  - post-training
  - distillation
  - on-policy
  - opd
---

# Small Local Student Distillation from Strong Teacher

## Problem Definition
Training small local students (1B–8B) from large teacher models (70B–405B) with generalized on-policy divergence matching.

## SOTA Recommendation (as of 2026-09-09)

- **Optional sign-stratified |A_t| keep-mask (not this matching default)**: `method:dsd` (`arXiv:2612.26111`). Partition OPD tokens by sign of $A_t$ and keep $\rho=0.4$ from each side. 1.5B math Avg 35.22 vs vanilla OPD 33.24 (+5.96%) / paper TIDE 33.69 / teacher 34.41; 14B→4B 22.46 vs 22.06. MUST NOT confuse paper TIDE with `method:tide`. Code baidu-frontier-research/DSD. Distinct from sparse-opd-supervision / IER-OPD / IDA-OPD. Does not replace OPD.
- **Related black-box first-wrong-step then placebo-calibrated self-teacher (not this matching default)**: `method:mincpsd` (`arXiv:2612.17933`) on `task:privileged-teacher-opsd`. Qwen3-4B all-fail AIME/HMMT pass@4 2→13 vs OPSD 5. Distinct from VISTA / OPD. Code jimmylihui/MinCPSD. Does not replace OPD or VISTA.
- **Related calibrated reward-extrapolation flow OPD (not this matching default; not prefix-replay CARE-OPD)**: `method:care-opd-flow` (`arXiv:2612.16783`) on `task:posttrain-diffusion`. SD3.5-M LoRA r=32 dense Pick / OCR / GenEval 23.70 / 95.09 / 97.00 in 4.1h vs teachers 23.70 / 93.77 / 95.08. MUST NOT reuse slug `care-opd`. GitHub tankuccino/CARE-OPD 404. Distinct from CARE-OPD prefix-replay / LMOPD / Open-MOPD. Does not replace OPD or Open-MOPD.
- **Optional safety-preserving token mask (not this matching default)**: `method:sp-opd` (`arXiv:2612.12969`). Gradient-guided keep-mask of OPD KL terms that conflict with a safety reference. Qwen3-1.7B Biology SDFT 80.00/17.57 → 76.00/7.99; Chem 64.89/13.10 → 61.93/6.07; Physics 67.50/22.04 → 67.50/8.63; ToolAlpaca OPD(RL) 54.64/43.45 → 53.61/36.42. Complements `paper:opd-safety-backdoor` / `paper:native-safety-opd`. Distinct from OPD / OPSA / EOPSA (not a library node). No public code. Does not replace OPD.
- **Optional off-policy hindsight distillation of teacher GRPO traces (not this matching default)**: `method:ophd` (`arXiv:2612.08251`). Teacher GRPO; student replays teacher batches with IS and look-ahead frozen scores. Qwen3-8B thinking-mode mixed-domain MOPHD (D) 38.9% vs GRPO 35.7 / MOPD 36.9 / OPD 35.8 at 1.15× vs 1.99–2.01× step time. OPHD (V+D) ATC 29.9→38.4 (+8.5). IF MOPHD 44.6 vs GRPO 40.2. Distinct from OPD / Rollout Reuse / SRD / CARE-OPD. No public code. Mentions on `task:math-code-rl-dense` / `task:outcome-only-long-horizon-agent-rl` / `task:agentic-async-rl`. Does not replace OPD.
- **Optional style-gap OPD/SFT mix for medical VLMs (not this matching default; not prefix-replay AdaOPD)**: `method:adaopd-style-gap` (`arXiv:2612.02892`). Language-style gap 3.05 nats/token; vanilla OPD collapses. MIMIC-CXR 1/RadCliQ 0.931 vs OPD 0.726. Distinct slug from `method:adaopd` (`arXiv:2612.00078`). Code announced JornyWan/AdaOPD. Does not replace OPD or prefix-replay AdaOPD.
- **Optional adaptive prefix-replay of teacher histories (not this matching default)**: `method:adaopd` (`arXiv:2612.00078`). Adaptive history sampling plus token-prefix weights. Qwen3-30B-A3B-Instruct → Qwen3-8B 100 updates 58.7 vs ReOPD 57.4 vs published online OPD 56.5. Distinct from CARE-OPD / ReOPD (not a library node). Code announced. Mention on `task:outcome-only-long-horizon-agent-rl`. Does not replace OPD or CANOPY.
- **Related time-reversal Video-LLM OPD (not this matching default)**: `method:trod` (`arXiv:2612.01875`) on `task:rl-video-mllm`. Pull on matching order, push on reverse. Qwen2.5-VL-7B 47.8→51.7; ArrowRL+TROD 54.5. Distinct from OraRL / PhysOPSD. No public code. Does not replace OPD or OraRL.
- **Optional fork BT sampled-token OPD (not this matching default)**: `method:fork-preference-distillation` (`arXiv:2611.39843`). Soft-label Bradley-Terry at specialist/foil forks even when neither token is sampled. Qwen3-1.7B vs 4B/8B teachers +3.0 / +8.4 seven-bench avg vs vanilla OPD; Qwen3-4B three-domain +4.6, stable 240 updates vs vanilla degenerates ~180. Distinct from BranchOPD / SAKI / RouteOPD. No public code. Does not replace OPD.
- **Optional progress-aware FKL/RKL OPD (not this matching default)**: `method:progress-aware-opd` (`arXiv:2611.40952`). Answer-readiness switch; reverse KL on progressing steps, forward KL on low-progress. Qwen3.5-4B OmniGAIA 40.8%→45.4%; budget exhaustion 15.3%→9.8% (rel −35.9%). Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from PivotOPD / CARE-OPD / State-OPD / LookAheadOPD. Supplementary code only. Does not replace OPD or CANOPY.
- **Related env-action lookahead OPD (not this matching default)**: `method:lookaheadopd` (`arXiv:2611.38242`) on `task:outcome-only-long-horizon-agent-rl`. Short-horizon progress at teacher/student action disagreements. 4B student > 30B teacher. Distinct from Delta-OPD. No public code. Does not replace OPD or CANOPY.
- **Related privileged-teacher reversal (not this matching default)**: `method:teacher-reversal-alignment` (`arXiv:2611.38946`) on `task:privileged-teacher-opsd`. Drive the student away from a gold-solution teacher. Qwen3-4B mean Avg@16 74.7 vs OPSD 51.7. Code qiangqiang-he/thinking-switches. Distinct from VISTA / NSD. Does not replace OPD or VISTA.
- **Optional three-signal fusion (not this matching default)**: `method:mopa` (`arXiv:2611.37385`). Verifier + discrepancy + teacher-adaptation; Bayesian posterior mean. 79.9% of tokens with three nonzero signals conflict. Qwen3-4B teacher-norm avg 104.06 vs γOPD +1.60; 1.7B 78.62; multi-teacher TotalAvg 105.76 vs γOPD +1.38; vs STAPO +6.76 accuracy. Paper γOPD / Open-MOPD is not the library 83.4% bake-off. Mention on `task:math-code-rl-dense`. Distinct from OPDVR / DiffGate / CORD / VOPD. No public code. Does not replace OPD or Open-MOPD.
- **Gotcha (more informed RAG teachers, less reliable OPD)**: `paper:privileged-opd-rag` (`arXiv:2611.36826`). Gold evidence vs answer-only: HotpotQA F1 −2.05, MuSiQue −2.72, 2Wiki +0.13. Matching scored sequence contracts 93.8–99.3% of the SFT–OPD gradient-coherence gap. Mention on `task:privileged-teacher-opsd`. No public code. Does not retarget OPD or VISTA.
- **Optional uniform-merge then short MOPD (not this matching default)**: `method:uni-mopd` (`arXiv:2611.34397`). Uniform merge of same-base specialists already matches 200 MOPD updates on the base; short full-vocab reverse-KL then outperforms Open-MOPD at 3.3× wall-clock vs released Open-MOPD code. Paper Open-MOPD is not the library 83.4% bake-off. Checkpoints AmberHeart/Uni-MOPD; train framework announced. Distinct from BaC-MOPD / training-free OPD. Does not replace Open-MOPD or OPD.
- **Optional prefix-replay OPD (not this matching default)**: `method:care-opd` (`arXiv:2611.34756`). Student-seeded teacher completions plus confidence gating and hindsight allocation. SWE-Verified 59.5% vs async online OPD; −45% E2E time; −44% env actions. Mention on `task:outcome-only-long-horizon-agent-rl`. Distinct from SWE-OPD / PivotOPD / State-OPD / ECOD / CARE-PO. No public code. Does not replace OPD or CANOPY.
- **Optional action-only / CoT-proxy distill (not this matching default)**: `method:cot-proxy` (`arXiv:2611.33148`). Empty think block plus KL replay. Qwen3-4B AppWorld 7%→18% action-only / 35% with CoT-proxy; GPT-5.6 Luna closed teacher 7%→48% AppWorld, 3%→28% SWE-Verified. Mention on `task:outcome-only-long-horizon-agent-rl`. No public code. Distinct from ActionOPD / Muted Distillation. Does not replace OPD or CANOPY.
- **Optional branch-and-consolidate MOPD (not this matching default)**: `method:bac-mopd` (`arXiv:2611.32515`). Merge init plus error-replay plus balanced reverse-KL. Industrial 97.0% specialist-gain recovery vs IM-MOPD 79.8%. Open Qwen3-4B 95.7% / 97.5% vs IM-MOPD 94.1%. Paper IM-MOPD is not the library 83.4% bake-off. Code announced. Does not replace Open-MOPD or OPD.
- **Optional verifier-grounded OPD (not this matching default)**: `method:vopd` (`arXiv:2611.30325`). Teacher extrapolation with group-relative verifier advantage at \(\lambda=0.25\). Qwen3-4B eight-bench avg 66.38 vs OPD 64.71 / ExOPD 65.25 / teacher 64.16. 4B→1.7B 53.32 vs OPD 50.88. Distinct from OPDVR / VISTA / holi-lab/vOPD 2605.07865. Code juntongshi48/VOPD announced. Does not replace OPD.
- **Optional dual-branch contrastive OPD (not this matching default)**: `method:contrastive-opd` (`arXiv:2611.28359`). Strong/weak teacher contrast. MUST NOT reuse slug `copd`. JustRL Pass@16 77.46 vs JSD 75.14; Qwen3 4B/0.6B/1.7B 65.32 vs W2S-OPD 57.80. No public code. Does not replace OPD or COPD.
- **Optional muted-thought OPD (not this matching default)**: `method:muted-distillation` (`arXiv:2611.28445`). Hide student thoughts from the teacher; reverse-KL on the visible tail. OfficeQA Pro / SpreadsheetBench tokens −57% / −53% vs OPD; SpreadsheetBench pass@1 +4.8. Mention on `task:outcome-only-long-horizon-agent-rl`. No public code. Does not replace OPD.
- **Optional recurrent student OPD (not this matching default)**: `method:recurrent-student-opd` (`arXiv:2611.28603`). Cross-token recurrence during OPD (~+3% params, \(1.1\times\) decode). 0.4B + 3.9B teacher GSM8K/MATH500 +10.7 / +6.0 vs vanilla OPD. Qwen2.5-0.5B + 7B 57.5/41.6 vs 53.7/37.6. Mention on `task:elastic-depth-looped-lm`. Distinct from ELR / Concertina. No public code. Does not replace OPD or ELR.
- **Optional reuse of teacher GRPO traces (not this matching default)**: `method:rollout-reuse` (`arXiv:2611.26803`, NeurIPS 2026). Pass-rate ordered SFT then mixed-success DPO with teacher-top1. Maths avg@8 vs canonical −0.37 (CI includes 0); naive SFT −1.95. Avoids 58.3M maths + 17.6M coding regen. Gemma-2-2B MATH500 4.3%→17.1%. Code vashistht/rollout_reuse. Does not replace OPD.
- **Optional state-conditioned FKL/RKL OPD (not this matching default)**: `method:state-kl-opd` (`arXiv:2611.27125`). Forward KL when student coverage of the teacher top-p set is low. Base math Avg@8 +2.36/+2.50/+1.72 vs sampled-token OPD. Code zhangxinnan123/learning-dynamic-opd. Distinct from Cal-OPD / OPD-EOS / AOPD. Does not replace OPD.
- **Optional black-box communicative OPD (not this matching default)**: `method:copd` (`arXiv:2611.23673`). Student-initiated NL consult then privileged OPSD+RL. CAMG-II 4B 45.3→59.8 vs ActionOPD 51.2 (2.46× gain); 9B 54.2→61.3 vs ActionOPD 54.6. TB 2.1 / SWE-Bench Pro V2 COPD-9B avg 30.3 vs Qwen3.5-35B-A3B 30.6. Distinct from ActionOPD / Bridged Self-Distill / Stepwise Querying / CAMP-II. No public train code. Mention on `task:outcome-only-long-horizon-agent-rl`. Does not replace OPD or CANOPY.
- **Optional skill-conditioned teacher SFT (not this matching default)**: `method:automaster` (`arXiv:2611.26510`). Skill-FT teacher rollouts then SFT. Qwen3.5-4B/9B vs vanilla SFT TB2.1 22.47→28.09 / 26.59→35.58. Code RUCAIBox/AutoMaster. Mentions on `task:instruct-sft-alignment` / `task:outcome-only-long-horizon-agent-rl`. Distinct from AutoSFT / Harness-Zero / Code2Skill / COPD. Does not replace OPD.
- **Related MLLM crop-filter OPSD (not this matching default)**: `method:visalloc` (`arXiv:2611.25069`) on `task:privileged-teacher-opsd`. 4B/9B eight-bench macro 81.44/84.92 vs Vision-OPD 80.47/84.40. Code Kaelyn01/VisAlloc. Does not replace OPD or VISTA.
- **Gotcha (OPD tokens / order / vanishing reverse-KL)**: `paper:opd-token-order` (`arXiv:2611.23397`). Sequence-level future-agreement bias; reverse-KL can vanish. Qwen3-1.7B vs Qwen3-8B: sequence-level OPD refuses nearly all WildJailbreak benign requests (teacher 17.5%). Code princeton-pli/opd-objectives-analysis. Does not retarget OPD.
- **Optional VLM GSPO-then-MOPD-then-MixRL (not this matching default)**: `method:m3opd-reasoner` (`arXiv:2611.23034`). Qwen3.5-9B 21-bench avg@8 MixRL 74.4 → MOPD+MixRL 75.9 (STEM 77.1 / perception 81.9 / video 64.1). Paper MOPD is not the library 83.4% bake-off. Code ngquangtrung57/M3OPD-Reasoner. Distinct from `method:reframe`. Does not replace Open-MOPD or OPD.
- **Optional SWE-agent OPD (not this matching default)**: `method:swe-opd` (`arXiv:2611.21020`). Qwen3.5-9B SWE-bench Pro 35.9→39.4; offline cached teacher 59.4–72.6% fewer GPU-h. Decreasing top-K reverse-KL can still repeat. Code ernie-research/SWE-OPD. Mentions on `task:cross-tokenizer-opd` / `task:software-engineering-agent-harness`. Does not replace OPD or mini-SWE-agent.
- **Optional shared-batch horizon OPD (not this matching default)**: `method:sh-opd` (`arXiv:2611.20687`). Shared horizon per batch; math ~45% / code ~60% of full-OPD per-update cost. Distinct from `method:flash-opd`. Code chen123CtrlS/SH-OPD. Does not replace OPD.
- **Related experience-calibrated multi-turn OPD (not this matching default)**: `method:ecod` (`arXiv:2611.18656`) on `task:outcome-only-long-horizon-agent-rl`. Up to +4.06% vs OPD on ALFWorld unseen. No public code. Does not replace OPD or CANOPY.
- **Gotcha (OPD teacher-SFT backdoor channel)**: `paper:opd-backdoor-propagation` (`arXiv:2611.19207`). Complements `paper:opd-safety-backdoor`. Does not retarget OPD.
- **Gotcha (pretrain optimizer on KL distill)**: `paper:optimizer-kl-distill` (`arXiv:2611.19419`) on `task:llm-pretraining-optimization`. AdamW lowest val KL; Muon/SOAP/Shampoo do not transfer. Does not retarget OPD or Muon2.
- **Optional teacher-layer folding (not this matching default)**: `method:concertina` (`arXiv:2611.18113`). Fold N adjacent teacher layers into a shared loop plus SVD low-rank corrections; FKL+CE. Qwen3-4B N=2 → 2.27B on 22B tokens retains 84% of the teacher; beats Qwen3-1.7B (36T) on 6/8. Code myboker/concertina. Mention on `task:elastic-depth-looped-lm`. Does not replace OPD or ELR.
- **Optional forward-KL sparse teacher vocab (not this matching default)**: `method:sparse-teacher-support` (`arXiv:2611.14850`). Qwen3 4B→1.7B 0.01% vocab ($k=15$ of 151936) no MMLU-Pro drop; 38% step-time cut; 24% peak mem. Distinct from `method:sparse-opd-supervision`. No public code. Does not replace OPD.
- **Optional communication-as-credit OPSD (not this matching default)**: `method:opsd4mas` (`arXiv:2611.16206`). MATH pass@4 up to +20.00 vs GRPO; mean pass@1 +8.87 vs GRPO / +6.14 vs DAPO. Code Camel-Prince/OPSD4MAS. Mention on `task:multi-agent-orchestration`. Does not replace OPD or single-agent-plus-tools.
- **Optional mid-training reverse-KL CPT**: `method:opmd-cpt` (`arXiv:2611.13855`). Distinct from `method:opmd`. Qwen3-1.7B MATH-500 pass@16 $76.6\to 82.8$ vs NTP collapse $18.2$. GitHub ShuidiH20/OPMD 404. Does not replace OPD.
- **Related bootstrapped privileged OPSD (not this matching default)**: `method:bopd` (`arXiv:2611.13680`) on `task:privileged-teacher-opsd`. Stage I OPSD then Stage II OPD from a fresh init. Code YueWu0301/BOPD. Does not replace OPD.
- **Related failure-only LCS OPD (not this matching default)**: `method:lcs-opd` (`arXiv:2611.13135`) on `task:outcome-only-long-horizon-agent-rl`. Longest common action subsequence. No public code. Does not replace OPD.
- **Related file-memory OPD (not this matching default)**: `method:camp-ii` (`arXiv:2611.14009`) on `task:agent-memory`. Ordinary Bash files plus async OPD. No public code. Does not replace OPD.
- **Optional observation-aligned VL MOPD**: `method:reframe` (`arXiv:2611.12886`). GD-GRPO + OG-MOPD. Qwen3.5-9B image $63.46\to 69.48$ / video $49.75\to 53.10$ vs Mix-RL $66.75/51.41$ and MOPD $68.19/52.32$. Code EliYuan30/Reframe. Paper MOPD is not the library $83.4\%$ bake-off. Does not replace Open-MOPD.
- **Optional DRO domain-mixture MOPD**: `method:rds-mopd` (`arXiv:2611.12012`). SmolLM3-3B BO Avg. Rank $1.50$ / recovery $118.1\%$ vs Open-MOPD $2.67$ / $105.6$. No public code. Paper Open-MOPD is not the library $83.4\%$ bake-off. Does not replace Open-MOPD.
- **Optional discarded-checkpoint OPD**: `method:agentic-opd` (`arXiv:2611.12799`). HCN+LAD over GRPO checkpoints. DeepSearch mean vs GRPO $+2.8/+7.4/+2.6$ on Qwen2.5-3B/7B / Qwen3-4B. Mention on `task:outcome-only-long-horizon-agent-rl`. No public code. Does not replace OPD, Open-MOPD, or CANOPY.
- **Gotcha (OPD train–infer mismatch)**: `paper:opd-train-infer-mismatch` (`arXiv:2611.11450`). OPD tolerates mismatch that breaks RL; FP8 first/last BF16 + async $1.62\times$ vs sync BF16. All-layer FP8 fails. Code benyucong/train-inference-mismatch-opd. Does not retarget OPD.
- **Optional parameter-prior MOPD**: `method:p2-mopd` (`arXiv:2611.03953`). Experts as trainable mixing coefficients plus student weights. 1.7B avg recovery $94.7\%$ vs MOPD $80.9\%$. GitHub README-only. Paper Open-MOPD is not the library $83.4\%$ bake-off. Does not replace Open-MOPD.
- **Optional failure-profile SFT (not matching)**: `method:fprt` (`arXiv:2611.09042`). Stubborn/inconsistent/sporadic profiling plus branching-point reachability. Llama-3.1-8B / DeepSeek-Math-7B five-bench avg $79.7$ / $80.6$ vs LEMMA $+2.4$ / $+1.8$. Code visresearch/FPRT. Distinct from projected-distillation. Does not replace OPD.
- **Optional observation-coordinated OPD**: `method:oc-opd` (`arXiv:2611.01965`). Code RuoranXu/OC-OPD. Does not replace OPD.
- **Optional Bernoulli token-match OPD**: `method:bernoulli-opd` (`arXiv:2611.02093`). Code duterscmy/Bernoulli-OPD. Does not replace OPD.
- **Optional ordinal top-K OPD**: `method:order-only-opd` (`arXiv:2611.02112`). Up to +2.9 avg / +5.6 AIME25 vs OPD. No public code. Does not replace OPD.
- **Optional knowledge-injection OPD**: `method:adaptive-policy-distill` (`arXiv:2611.00852`). +54.6% vs OPD; QASPER 0.558 F1 / BioASQ 0.486 MRR. No public code. Does not replace OPD.
- **Optional evidence-paired OPD**: `method:ep-opd` (`arXiv:2611.01967`). Recovers 54–66% of OPD's counterfactual-accuracy loss while keeping 80–85% of original-doc gain. Code RuoranXu/EP-OPD. Does not replace OPD.
- **Single-Teacher Distillation Default**: **OPD** (`method:opd`, `paper:opd` `arXiv:2604.13016`). Unchanged.
- **Multi-Teacher Student Distillation Default**: **Open-MOPD** (`method:open-mopd`, `paper:open-mopd` `arXiv:2608.19098`) for token-share balancing, gap-aware dynamic budget allocation, and student reward refresh across specialized teacher models.
- **Related alternative**: Use `method:vista` instead when the teacher is a privileged same-model copy that sees the gold solution (not a larger frozen teacher). OPD remains the student-distillation default.
- **Optional teacher-OPD filter**: `method:ra-opd` (`arXiv:2608.27960`) keeps trajectories with sign-agree teacher return vs outcome reward. Does not replace OPD.
- **Optional sampled-token entropy plug-in**: `method:ida-opd` (`arXiv:2608.29846`) keeps entropy-expanding $A_y$ and shrinks $\mathcal{I}_H<0$ by $|q-p|/(q+p)$. Does not replace OPD or CISPO.
- **Optional probability-transport plug-in**: `method:routeopd` (`arXiv:2609.08337`) pairwise log-odds transport vs sampled reverse-KL. Does not replace OPD.
- **Optional TV-shaped stability plug-in**: `method:tv-opd` (`arXiv:2609.08341`) sign of token advantages plus a shared TV scale. Relate to RA-OPD / TrOPD / Stable-OPD without supersession.
- **Optional reverse distillation (weak-to-strong)**: `method:oprd` (`arXiv:2609.08798`, code raymin0223/on_policy_reverse_distillation) amplifies verifier-supported student gradients along the teacher policy-shift. Distinct from `method:w2s-opd` (matching). Does not replace OPD or CISPO.
- **Data-efficiency note**: `method:opd-one-example` (`arXiv:2609.04172`) — one query recovers most full-data OPD; ~16 diverse queries ≈ full-data / MOPD. Does not replace OPD.
- **Data-selection sibling**: `method:opd-hard-cot-selection` (`arXiv:2609.05198`) — hard/long-CoT examples drive OPD gains (not high token entropy); 8 hard can match 17K. Does not replace OPD or OPD-II.
- **Related self-extrapolating teacher**: `method:rise` (`arXiv:2609.05295`) synthesizes an OPD teacher from the student's RLVR trajectory. No external teacher. Does not replace OPD, CISPO, or OPSA.
- **Tool-using OPKD**: `method:pta` (`arXiv:2609.04773`, EMNLP 2026 Main) — student-induced but teacher-committed rollouts; tool calls execute only after the teacher verifies the turn. Pre-RL distill for Search-R1 / DeepEyes. Does not replace OPD for text-only distillation.
- **Optional prompt-level teacher gate**: `method:tgopd` (`arXiv:2609.02998`) admits dense OPD only after verifier-scored teacher probes pass; else GRPO. Sibling of RA-OPD / IDA-OPD / VISTA. Does not replace OPD, CISPO, OPSA, or Open-MOPD.
- **Optional sparse token-budget plug-in**: `method:sparse-opd-supervision` (`arXiv:2609.04565`) supervises 1–2 tokens per trajectory (~0.05%) and can match/beat full-token OPD. Does not replace OPD or CISPO.
- **Optional stacking order when both OPD and RLVR will run**: `method:opd-then-rlvr` (`arXiv:2609.04108`) — OPD then RL, not joint one-step fusion. Does not replace OPD or CISPO.
- **No teacher / no labels**: `method:opsa` on `task:teacher-free-on-policy-self-adaptation`. Does not replace OPD when a strong teacher is the goal.
- **Gotcha (EOS mismatch)**: `method:opd-eos` / `paper:opd-eos` (`arXiv:2609.20511`). Teacher/student stop ids can disagree even when declared stop sets match; length inflates under OPD. Semantic-class EOS is the fix. Does not replace OPD.
- **Optional TSD calibration plug-in**: `method:cal-opd` (`arXiv:2609.21619`) estimates the teacher self-deviation region with positive+negative privileged probes and keeps residual discrepancy (~52–65%) as the OPD advantage. Signal calibration during OPD, not teacher retirement. Does not replace OPD, VISTA, or RetireOPD.
- **Optional sparse-OPD reliability plug-in**: `method:ier-opd` (`arXiv:2609.24432`) ranks tokens by information-efficiency ratio (gradient signal-to-noise under an optimal scalar baseline) and fuses with usefulness scores. 0.1%–1% budgets match/exceed full OPD. Does not replace OPD, CISPO, sparse-opd-supervision, IDA-OPD, or Cal-OPD.
- **Optional latent-collapse plug-in**: `method:lastopd` (`arXiv:2609.28845`) applies latent loss only at the last-layer pre-LM-head state and crossfades into reverse top-k OPD over ~10 steps. MATH-500 +5.55 / +4.02 vs token-only OPD on Qwen3-4B/8B → 1.7B. Same-lineage latent-only OPRD-Vanilla can already work; do not retarget OPD or Open-MOPD. Cal-OPD remains TSD calibration.
- **Optional Direct-OPD JSD keep-mask**: `method:s2d-opd` (`arXiv:2609.29142`) ranks student states by teacher–reference JSD and keeps the top ~10% per response. +0.95 mean held-out Acc over dense Direct-OPD (7/8 settings). Not standard strong-teacher OPD.
- **Optional token-level multi-teacher router**: `method:mopd-router` (`arXiv:2609.30837`) ExpertAlign-scores the full teacher pool at each token with no domain labels. Unlabeled +5.88 / +12.3% vs Mean; labeled +3.95 / +7.8% vs standard MOPD. Does not replace Open-MOPD, OPD, S2D-OPD, Cal-OPD, IER-OPD, or LastOPD.
- **Optional domain-feedback-scale plug-in**: `method:dn-mopd` (`arXiv:2609.35347`) rescales labeled-routing OPD advantages by batch log-ratio std (clip 0.25–4). Recovers math under IF-dominated gradients. Code: LiXin97/DN-MOPD. Does not replace Open-MOPD or MOPD-Router.
- **Optional sample-efficient / off-policy OPD**: `method:lspd` (`arXiv:2609.35505`) Huber quadratic student–teacher logp matching + entropy; LSPD-RB matches OPD with ~25% rollouts. Code: UNCSciML/LSPD. Does not replace OPD.
- **Optional coupling-routed teacher-guided OPD**: `method:saki` (`arXiv:2609.36601`) TRB maximal coupling: accept keeps reverse-KL, correction is teacher top-1 NLL. No public GitHub. Does not replace OPD, TrOPD, or RouteOPD.
- **Optional multi-teacher subspace protection**: `method:pmopd` (`arXiv:2609.34605`) projects gradients and Adafactor updates out of protected task SVD bases, with probe ordering and cycling. Paper Open-MOPD 63.54 is not the library 83.4% bake-off. No public GitHub. Does not replace Open-MOPD or DN-MOPD.
- **Optional off-policy-teacher adaptation**: `method:scout` (`arXiv:2609.38360`) RL-adapts the teacher on student-generated prefixes. Complementary to TrOPD/SAKI student-side gating. +1.2–2.6 math / +3.1 code over frozen-teacher OPD. No public GitHub. Does not replace OPD or TrOPD.
- **Optional representation-residual distill**: `method:ride` (`arXiv:2609.36484`) extrapolates RL-induced hidden-state residuals layerwise. Beats output-space extrapolation; code xixixixixxxx/RIDE. Does not replace OPD or S2D-OPD.
- **Optional joint-outcome multi-task OPD**: `method:duoopd` (`arXiv:2609.33711`) student outcome sets direction, joint teacher–student outcome sets support. +2.58 / +5.98 mean macro vs OPD on Qwen3 / Llama. Code YongYuanDeAo/DuoOPD. Does not replace Open-MOPD or PMOPD.
- **Optional slow/fast multi-teacher coupling**: `method:sf-mopd` (`arXiv:2610.02324`) EMA slow student + fast student. Qwen3-VL All Avg 8B 67.7 vs MOPD 65.5 vs Open-MOPD 64.2 (paper Open-MOPD 64.2 is not the library 83.4% bake-off). Does not replace Open-MOPD.
- **Optional lexicographic multi-objective OPD**: `method:lmopd` (`arXiv:2610.02359`) priority-ordered specialist teachers. 30B-A3B two-expert retained-gain avg 84.4 vs Rewarded Soup 67.1. Mention on `task:multi-reward-rlvr`. Does not replace Open-MOPD or CorrGRPO/DARA.
- **Optional representation-level multi-teacher OPD**: `method:latent-mopd` (`arXiv:2610.02381`) hidden-state matching. Same-family 1.5B last-3 Norm 1.05 vs token-only 0.90. Code fangzy96/Latent-MOPD. Does not replace Open-MOPD.
- **Optional rubric-privileged OPD then rubric RL**: `method:rp-opd` (`arXiv:2610.02781`, NeurIPS 2026) Qwen2.5-7B HealthBench/ResearchQA/RubricHub 0.673/0.797/0.829 vs SFT+RL 0.607/0.721/0.815. Beside `method:opd-then-rlvr` (verifiable). Does not replace OPD.
- **Gotcha (OPD as implicit RL / collapse)**: `paper:opd-gains-collapse` (`arXiv:2610.03185`). Teacher as implicit reward; masking 4B→Base avg 10.16→13.24. Code HancCui/opd_hacking. Does not replace OPD.
- **Gotcha (on- vs off-policy distill dynamics)**: `paper:on-policy-or-off-policy` (`arXiv:2609.35259`). KL direction dominates rollout on-policyness. Does not replace OPD.
- **Gotcha (divergence vs entropy)**: `paper:divergence-entropy-distillation` (`arXiv:2610.03529`). Forward KL inflates student entropy; reverse KL deflates. Code NicolasZucchet/Entropy-in-distillation. Does not replace OPD.
- **Optional sparse-payload residual**: `method:resopd` (`arXiv:2610.04882`) unbiased full-vocab reverse-KL under Top-k / sampled-token payloads via tail residualization. GitHub InternLM/ResOPD 404 as of 2026-10-06. Does not replace OPD or sparse-opd-supervision.
- **Optional adaptive OPD horizon**: `method:flash-opd` (`arXiv:2610.06105`) first-passage of low teacher–student compatibility; 2.2×–7.5× vs OPD. Code Onedean/Flash-OPD. Does not replace OPD.
- **Optional prepare-then-freeze teacher**: `method:prep-opd` (`arXiv:2610.04950`) RL-trains the teacher on fixed student prefixes then freezes. Beside SCOUT (interleaved). 4B→1.7B +8.28 vs OPD. No public code. Does not replace OPD or SCOUT.
- **Optional difficulty-gated OPD+GRPO**: `method:diffgate` (`arXiv:2610.04596`) mixes teacher signal with GRPO on failed trajectories. Beside OPD-then-RLVR. Does not replace OPD or CISPO.
- **Optional sequence-level power distill**: `method:oppd` (`arXiv:2610.06804`) SMC against a frozen teacher's power distribution. MATH500 +23.0 / GSM8K +27.3 vs untrained. Code ArminAzizi98/OPPD. Does not replace OPD or CISPO.
- **Optional cross-tokenizer OPD (not this same-tokenizer default)**: `method:cross-tokenizer-opd` on `task:cross-tokenizer-opd` (`arXiv:2610.08448`). Strict 1:1 covers 85.57–96.98% of student tokens; k=16 retains ≥96% of full shared-vocab OPD. Does not replace OPD.
- **Optional negative-policy OPD**: `method:np-opd` (`arXiv:2610.07874`) complements teacher supervision when overlap is low. Code naver-ai/np-opd. Related to NSD, not a replacement of OPD.
- **Gotcha (OPD-for-safety backdoor)**: `paper:opd-safety-backdoor` (`arXiv:2610.07654`). 3% poison → up to 70% ASR; more epochs amplify. Warning on OPD used for safety alignment. Pair with `method:sp-opd` (token mask, not a poison detector). Does not retarget OPD matching.
- **Gotcha (MOPD training-design confound)**: `paper:rethink-mopd` (`arXiv:2610.04272`). Tuned SFT/Soft-KD can approach MOPD; MOPD 14.8–23.1× SFT GPU-h. Announced GitHub 404. Does not retarget Open-MOPD.
- **Optional bilevel OPD token weights**: `method:metaopd` (`arXiv:2610.11989`) learns keep-weights from post-update validation NLL. Avg@8/Pass@8 +1.99/+5.97 (0.6B), +2.25/+6.41 (1.7B) vs uniform OPD. No public code. Does not replace OPD or IER-OPD.
- **Optional probability-space keep-mask**: `method:dial-opd` (`arXiv:2610.11659`) downweights low-low tokens. Up to +5.25pp at 40% tokens; Pass@16 13.33→26.67. Code EIT-NLP/DIAL-OPD. Does not replace OPD, IER-OPD, or sparse-opd-supervision.
- **Optional offline-init rollouts**: `method:semi-opd` (`arXiv:2610.11291`) freezes the rollout policy at the initial student. 14/17 pairs win; up to +13.6% / 11.4× vs live OPD when overlap is low. Live OPD stays better at high overlap. No public code. Does not replace OPD or LSPD.
- **Optional teacher-minus-base multi-teacher OPD**: `method:delta-mopd` (`arXiv:2610.10460`) transfers logit shifts rather than endpoints. +4.11 Math / +1.95 five-benchmark vs endpoint MOPD. Paper Open-MOPD numbers are not the library 83.4% bake-off. No public code. Does not replace Open-MOPD.
- **Gotcha (vanishing OPD signals)**: `paper:opd-vanishing-signals` (`arXiv:2610.11247`). Larger-scale teachers 25.1% vs self-RL teachers 96.2% loss reduction after 200 updates. Code leizhao7/opd-learning-signals. Does not retarget OPD.
- **Gotcha (skill ≠ knowledge)**: `paper:opd-skill-not-knowledge` (`arXiv:2610.09639`). Reverse-KL OPD transfers compositional skill, not new facts. Does not retarget OPD.
- **Not this task (ultra-low-bit QAT recovery)**: `method:onlineqat` (`arXiv:2610.09346`) on `task:full-lowbit-finetune`. On-policy reverse-KL after block-wise QAT. Does not replace OPD or GradCodeS.
- **Not this task (rollout-free privileged step distill)**: `method:sapd` (`arXiv:2610.09665`) on `task:privileged-teacher-opsd`. Code Miaow-Lab/SAPD. Does not replace OPD or VISTA.
- **Optional relative-Δπ OPD transfer**: `method:rpd-opd` (`arXiv:2610.13205`) scores student rollouts with log π_expert − log π_ref. Task-specific FT/RL residuals transfer; scale-only residuals do not. No public code. Does not replace OPD or Semi-OPD.
- **Optional contrastive vision OPD**: `method:cv-opd` (`arXiv:2610.13264`) positive/negative crop teachers plus a visual-token discrepancy gate. Alleviates the masked-region shortcut under vanilla VLM OPD. No public code. Does not replace OPD or Where-OPD.
- **Not this task (state-grounded multi-turn agent OPD)**: `method:state-opd` (`arXiv:2610.13238`) on `task:outcome-only-long-horizon-agent-rl`. Does not replace OPD.
- **Not this task (small-model synthetic SDFT)**: `method:synthself` (`arXiv:2610.13113`) on `task:agent-continual-learning`. Does not replace OPD or ACLArena.
- **Not this task (cross-tokenizer chunk credit)**: `method:cast` (`arXiv:2610.13257`) on `task:cross-tokenizer-opd`. Does not replace OPD.
- **Not this task**: Adaptive Retirement of a privileged self-OPD teacher in agent RL is `method:retireopd` on `task:outcome-only-long-horizon-agent-rl`. Distilling optimized-harness behaviors into weights under a fixed target harness is `method:harness-zero` on `task:harness-distillation`. Multi-stage agent continual learning (MMOPD / SDFT / MLE) is `method:aclarena` on `task:agent-continual-learning` and does not retarget Open-MOPD. Label-routed MOPD of SWE category experts is `method:category-aware-swe-experts` on `task:swe-agent-category-expert-rl`.
- **Optional branch-and-resample OPD**: `method:branchopd` (`arXiv:2610.13481`) branches at uncertain / teacher-disagreement tokens and resamples student continuations; token-level teacher KL on main + branches. +18.55pp math avg@16, +13.8pp ALFWorld vs vanilla OPD; ~19%/31% fewer student tokens vs n=7 multi-rollout. Code chendy25/BranchOPD. Does not replace OPD.
- **Optional CoT-SFT data selection**: `method:ugpc` (`arXiv:2610.12933`) MC reasoning trees for process uncertainty, then a contract corpus with online routing during SFT. Matches/beats full-data reasoning SFT at 0.22–1.91% of the optimization budget. Code Jackbrocp/Learning-More-by-Training-Less. Does not replace OPD or OPD-hard-CoT selection.

- **Related AR→dLLM OPD (not this AR-student default)**: `method:justopd` (`arXiv:2610.17397`) on `task:diffusion-lm-ar-delta-recycle`. Does not replace OPD or A2D.
- **Gotcha (fail-set OPD)**: `paper:opd-failure-problems` (`arXiv:2610.18011`). Five OPD mechanisms degrade on student-failure problems (8/8, p=0.0078) while KL keeps dropping; same pipeline +4.6pp on a non-failure mix. Do not concentrate OPD on all-fail prompts. Does not retarget OPD.
- **Optional prefix overlap-gated OPD**: `method:o2pd` (`arXiv:2611.07731`). Prefix-20% plus overlap-gated $\alpha$-divergence. Seven-suite Avg vs OPD $+1.89$ / $+4.81$ / $+5.29$ (1.7B←4B-NTRL $50.58$ vs $45.29$). No public code. Does not replace OPD.
- **Gotcha (OPD vs GRPO FLOPs)**: `paper:opd-grpo-flops` (`arXiv:2611.08453`). External-teacher reverse-KL OPD loses to GRPO per training FLOP and inflates length; self-GRPO teacher recovers checkpoint math with $50\times$ fewer distill FLOPs; 2-domain MOPD consolidation $42.0\%$ fewer total FLOPs vs joint GRPO. Complements opd-then-rlvr / rethink-mopd / opd-ood-consolidation. Does not retarget OPD or Open-MOPD.
- **Gotcha ((M)OPD OOD consolidation)**: `paper:opd-ood-consolidation` (`arXiv:2611.05609`). IND 96.04–102.73% of teachers; extrapolative OOD 2.45–16.25% below base; compositional OOD 18.19–24.34% below best teachers. Complements self-distillation-ood / opd-failure-problems / opd-skill-not-knowledge. Does not retarget OPD or Open-MOPD.
- **Related branch-parallel SD drafter OPD (not this matching default)**: `method:specopd` (`arXiv:2611.02846`) on `task:diffusion-augmented-ar`. Does not replace OPD.
- **Optional prefix-augmented pretrain OPD**: `method:pa1-opd` (`arXiv:2610.19601`). Stage2 Top10 surprisal adds 48.85% to KD Macro CE gain vs NTP. No public code. Does not replace OPD or Muon2.
- **Optional cross-teacher guarding MOPD**: `method:road-mopd` (`arXiv:2610.13521`). HF Daily 2026-10-15. High-conflict Medical +5.6–8.8pp vs Vanilla MOPD; Qwen3-4B All 47.92 vs ExOPD 45.53. No public code. Does not replace Open-MOPD.
- **Optional critique-guided OPD**: `method:criticopd` (`arXiv:2610.20572`). Teacher recoverability fails on incorrect prefixes. Qwen3-1.7B 50.08→54.65. Code kzhao5/CriticOPD. Distinct from CC-OPSD. Does not replace OPD or VISTA.
- **Optional action-level OPD**: `method:actionopd` (`arXiv:2610.19820`). No teacher token probs / tokenizer match. Qwen3-4B/8B +3.3–6.9pp OOD. Code thu-nics/ActionOPD. Does not replace OPD or CANOPY.
- **Gotcha (where teacher advantage lives)**: `paper:opd-teacher-advantage` (`arXiv:2610.19145`). Repeated flips 28.4%→74.5% vs teacher 76.9%; single flips modest. Does not retarget OPD.
- **Optional gated RL policy-shift OPD**: `method:waypoint-opd` (`arXiv:2610.21601`). Intermediate-checkpoint directional gate. Math +2.18/+1.59/+1.89 vs Direct-OPD; code +2.66/+1.52/+1.19. Code hhhbxloveai/WaypointOPD. Distinct from RPD-OPD. Does not replace OPD, Open-MOPD, or JustOPD.
- **Related multimodal search OPD (not this text default)**: `method:mmsearch-opd` (`arXiv:2610.22240`) on `task:web-search-agent-rl`. 9B avg 60.2 vs workflow 44.9. No public code.
- **Optional training-free same-base fusion**: `method:training-free-opd` (`arXiv:2610.22236`). Forward-only least squares. Olmo 3 7B. No public code. Does not replace OPD.
- **Optional skill-decoupled VLM expert OPD**: `method:scoped` (`arXiv:2610.22217`). Qwen3-VL-8B +5.83 vs backbone / +3.82 vs Mix-RL. Code NEUIR/SCOPED. Does not replace OPD or Open-MOPD.

- **Optional group-relative sequence OPD**: `method:gr-opd` (`arXiv:2610.23042`). +10.9 / +11.5 vs vanilla OPD on matched thinking; stabilizes mismatched thinking. No public code. Does not replace OPD.
- **Optional relational similarity OPD**: `method:simopd` (`arXiv:2610.23306`). +2.6 same-arch / +3.1 cross-arch vs strongest paper baselines. No public code. Does not replace OPD or RIDE.
- **Optional mechanism-level OPD**: `method:opmd` (`arXiv:2610.14022`). Student-compatible intermediate computation; highest average in three teacher-student settings. HF 10-16 tail. Does not replace OPD, RIDE, or Latent-MOPD.
- **Optional hierarchical team OPD**: `method:multiagent-opd` (`arXiv:2610.23234`). Leader-Searcher-Answerer 38.68% macro avg@4. Does not replace OPD or single-agent-plus-tools.
- **Related MoE bidirectional OPD (not this dense default)**: `method:moevolve` (`arXiv:2610.23185`) on `task:math-code-rl-moe`.
- **Optional success-preserving agentic OPD**: `method:spod` (`arXiv:2610.25034`). Masks conflicting teacher supervision on protected successes. Up to +15.2 pp; ALFWorld 16.5→82.8 peak. Code Jike338/SPOD. Does not replace OPD or CANOPY.
- **Optional credit-aware tool-use OPD**: `method:toolopd` (`arXiv:2610.25693`). Outcome-asymmetric action-token OPD + GRPO. Code MagicAgent-Search/ToolOPD. Does not replace OPD or SLCA-GRPO.
- **Optional contextual-digest takeover OPD**: `method:cd-opd` (`arXiv:2610.25359`). +1.32 to +7.05 pp; CFR -27.4% to -56.4%. Lengthening takeover does not monotonically reduce CFR. Does not replace OPD or BranchOPD.
- **Optional iterative layer prune via OPD**: `method:loop-opd` (`arXiv:2610.25679`). Qwen3-4B-Instruct +7.37 / +9.10 / +6.34 pp at 15/20/25% prune vs strongest one-shot. Does not replace OPD.
- **Optional trace-bridged self-distill**: `method:bridged-self-distill` (`arXiv:2610.26397`). Privileged self-teacher from an external trace; no teacher logp. Code TUMLegalTech/Bridged-Self-Distillation. Does not replace OPD or Cross-Tokenizer OPD.
- **Gotcha (OPD teacher source / forgetting)**: `paper:opdarena` (`arXiv:2610.25651`). RLVR teachers retain prior skills; SFT teachers forget more. Code StellarCurtain/OPDArena. Does not retarget OPD.
