---
    title: "XQC: Well-conditioned Optimization Accelerates Deep Reinforcement Learning"
    type: source-summary
    sources:
      - raw/papers/arxiv-2509-25174-xqc.md
  - raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
    related:
      - "[[reinforcement-learning]]"
  - "[[soft-actor-critic]]"
  - "[[critic-optimization]]"
  - "[[normalization-in-rl]]"
  - "[[distributional-critics]]"
  - "[[off-policy-rl]]"
  - "[[effective-learning-rate]]"
  - "[[hessian-conditioning]]"
      - "[[fast-off-policy-rl-for-robot-control]]"
    created: 2026-06-03
    updated: 2026-06-03
    confidence: high
    ---

    # XQC: Well-conditioned Optimization Accelerates Deep Reinforcement Learning

    Source notes: `raw/papers/arxiv-2509-25174-xqc.md`  
    Local PDF: `raw/papers/pdfs/arxiv-2509-25174-xqc.pdf`  
    arXiv: [2509.25174](https://arxiv.org/abs/2509.25174)  
    DOI: [https://doi.org/10.48550/arXiv.2509.25174](https://doi.org/10.48550/arXiv.2509.25174)  
    Authors: Daniel Palenicek, Florian Vogt, Joe Watson, Ingmar Posner, Jan Peters  
    Submitted: 2025-09-29

    ## Thesis

    XQC argues that sample efficiency can come from improving the critic optimization landscape, not only from bigger models or algorithmic complexity.

    ## Body-Based Notes

    - Analysis: studies critic Hessian eigenspectrum and condition number, linking lower condition numbers and smoother landscapes to better sample efficiency.
- Architecture: extends SAC with a simple four-hidden-layer BN/ReLU MLP, joined forward passes for BN over current/next transitions, a C51 categorical critic with cross-entropy Bellman loss, reward normalization, weight normalization, and learning-rate scheduling.
- Mechanism: BN, weight normalization, and distributional cross-entropy loss each improve conditioning; together they keep parameter norms, gradient norms, and effective learning rate stable.
- Experiments: evaluates 70 continuous-control tasks: 55 proprioceptive tasks across HumanoidBench, DMC, MyoSuite, MuJoCo and 15 vision-based DMC tasks.
- Results: matches or exceeds strong baselines on hard proprioceptive and humanoid tasks, improves vision-based sample efficiency over DRQ-v2 on hard humanoid settings, and uses fewer parameters/FLOPs than SimbaV2-like baselines.
- Ablations: removing BN, WN, or CE loss hurts performance; replacing BN with LN causes the largest drop, reinforcing the paper's conditioning argument.

    ## Local Connections

    [[reinforcement-learning]], [[soft-actor-critic]], [[critic-optimization]], [[normalization-in-rl]], [[distributional-critics]], [[off-policy-rl]], [[effective-learning-rate]], [[hessian-conditioning]], [[fast-off-policy-rl-for-robot-control]].
