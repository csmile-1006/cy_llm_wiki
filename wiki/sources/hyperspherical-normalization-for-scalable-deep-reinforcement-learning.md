---
    title: "Hyperspherical Normalization for Scalable Deep Reinforcement Learning"
    type: source-summary
    sources:
      - raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
  - raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
    related:
      - "[[reinforcement-learning]]"
  - "[[normalization-in-rl]]"
  - "[[soft-actor-critic]]"
  - "[[distributional-critics]]"
  - "[[critic-optimization]]"
  - "[[off-policy-rl]]"
  - "[[effective-learning-rate]]"
  - "[[hyperspherical-normalization]]"
      - "[[fast-off-policy-rl-for-robot-control]]"
    created: 2026-06-03
    updated: 2026-06-03
    confidence: high
    ---

    # Hyperspherical Normalization for Scalable Deep Reinforcement Learning

    Source notes: `raw/papers/arxiv-2502-15280-hyperspherical-normalization.md`  
    Local PDF: `raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf`  
    arXiv: [2502.15280](https://arxiv.org/abs/2502.15280)  
    DOI: [https://doi.org/10.48550/arXiv.2502.15280](https://doi.org/10.48550/arXiv.2502.15280)  
    Authors: Hojoon Lee, Youngdo Lee, Takuma Seno, Donghu Kim, Peter Stone, Jaegul Choo  
    Submitted: 2025-02-21

    ## Thesis

    SimbaV2 constrains weights, features, and gradients through hyperspherical normalization so SAC-style RL can scale model size and update ratio more reliably.

    ## Body-Based Notes

    - Architecture: replaces layer normalization with L2 normalization, decouples linear layers into unit-norm weights plus learnable scaling vectors, replaces residual connections with LERP on the hypersphere, and projects weights back to the unit sphere after updates.
- Value learning: replaces MSE Bellman loss with categorical distributional value prediction trained by KL loss, plus reward scaling and target bounding to keep gradients stable under varied reward magnitudes.
- Optimization analysis: SimbaV2 keeps feature norms, weight norms, gradient norms, and effective learning rates more stable than Simba, especially in DMC-Hard and HumanoidBench-Hard.
- Scaling: benefits from increasing critic width/depth and scales with higher UTD ratios without periodic reinitialization, while Simba tends to plateau or degrade.
- Results: reports strong online RL performance across 57 continuous-control tasks; average normalized scores rise from the prior Simba baseline and improve further at high UTD.
- Design study: input hyperspherical projection, magnitude-preserving shift, categorical loss, reward scaling/bounding, and learning-rate decay each matter; removing key projection or value-scaling pieces reduces performance.

    ## Local Connections

    [[reinforcement-learning]], [[normalization-in-rl]], [[soft-actor-critic]], [[distributional-critics]], [[critic-optimization]], [[off-policy-rl]], [[effective-learning-rate]], [[hyperspherical-normalization]], [[fast-off-policy-rl-for-robot-control]].
