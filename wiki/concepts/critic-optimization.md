---
      title: "Critic Optimization"
      type: concept
      sources:
        - raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/arxiv-2509-25174-xqc.md
- raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
- raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
- raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
      related:
        - "[[off-policy-rl]]"
- "[[normalization-in-rl]]"
- "[[distributional-critics]]"
- "[[soft-actor-critic]]"
- "[[effective-learning-rate]]"
- "[[hessian-conditioning]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Critic Optimization


      Critic optimization is the problem of learning stable value functions under bootstrapped, non-stationary RL targets. The critic is the failure point that makes off-policy RL powerful but fragile.

      ## Body-Based Pattern

      FlashSAC constrains critic dynamics with residual blocks, BN/RMSNorm, cross-batch value prediction, distributional critics, reward scaling, and weight normalization. XQC directly analyzes the critic Hessian and designs for low condition number. SimbaV2 stabilizes norms and effective learning rates through hyperspherical constraints and distributional value prediction.

## Representation Geometry Thread

[[simplicial-embeddings]] are not primarily a critic loss or optimizer change, but they affect critic stability by shaping the features that feed value prediction. The SEM paper reports lower TD error, lower critic disagreement, and better critic-distribution calibration when SEM is added.
