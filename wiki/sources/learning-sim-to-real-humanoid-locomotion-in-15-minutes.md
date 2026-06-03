---
    title: "Learning Sim-to-Real Humanoid Locomotion in 15 Minutes"
    type: source-summary
    sources:
      - raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md
  - raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf
    related:
      - "[[reinforcement-learning]]"
  - "[[off-policy-rl]]"
  - "[[humanoid-control]]"
  - "[[sim-to-real-gap]]"
  - "[[domain-randomization]]"
  - "[[massively-parallel-simulation]]"
  - "[[fast-robot-rl]]"
  - "[[reward-design-for-robot-rl]]"
  - "[[whole-body-tracking]]"
      - "[[fast-off-policy-rl-for-robot-control]]"
    created: 2026-06-03
    updated: 2026-06-03
    confidence: high
    ---

    # Learning Sim-to-Real Humanoid Locomotion in 15 Minutes

    Source notes: `raw/papers/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.md`  
    Local PDF: `raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf`  
    arXiv: [2512.01996](https://arxiv.org/abs/2512.01996)  
    DOI: [https://doi.org/10.48550/arXiv.2512.01996](https://doi.org/10.48550/arXiv.2512.01996)  
    Authors: Younggyo Seo, Carmelo Sferrazza, Juyue Chen, Guanya Shi, Rocky Duan, Pieter Abbeel  
    Submitted: 2025-12-01

    ## Thesis

    A practical recipe combines FastSAC/FastTD3, strong domain randomization, minimalist rewards, and carefully tuned off-policy details to make full-body humanoid sim-to-real iteration minutes-scale.

    ## Body-Based Notes

    - Recipe: uses FastSAC and FastTD3 for full-body humanoid control, with joint-limit-aware action bounds, observation/layer normalization, adjusted critic learning choices, tuned exploration hyperparameters, and Adam settings selected for large-batch training.
- Reward design: deliberately keeps locomotion rewards compact, using essential velocity, foot-height, default-pose, foot-orientation, alive, torso, and action-rate terms plus curricula, rather than heavy humanoid reward shaping.
- Domain randomization: applies rough terrain, push perturbations, action delay, PD-gain randomization, mass/friction randomization, and center-of-mass randomization for G1.
- Experiments: trains G1 and T1 velocity tracking policies on a single RTX 4090 and whole-body tracking policies on multi-GPU L40 setups.
- Results: FastSAC/FastTD3 train G1/T1 locomotion policies in about 15 minutes under strong randomization; FastSAC often outperforms FastTD3 on longer motion tracking, plausibly because maximum-entropy exploration helps.
- Deployment: demonstrates Unitree G1 whole-body tracking policies for long motions such as dance, with deployable behavior rather than just simulation curves.

    ## Local Connections

    [[reinforcement-learning]], [[off-policy-rl]], [[humanoid-control]], [[sim-to-real-gap]], [[domain-randomization]], [[massively-parallel-simulation]], [[fast-robot-rl]], [[reward-design-for-robot-rl]], [[whole-body-tracking]], [[fast-off-policy-rl-for-robot-control]].
