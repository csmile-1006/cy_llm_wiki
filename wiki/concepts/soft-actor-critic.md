---
      title: "Soft Actor-Critic"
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
- "[[critic-optimization]]"
- "[[normalization-in-rl]]"
- "[[distributional-critics]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Soft Actor-Critic


      Soft Actor-Critic is an off-policy actor-critic algorithm for continuous control. In this wiki, SAC is the base scaffold modified by FlashSAC, XQC, and SimbaV2.

      ## Local Synthesis

      These papers do not treat vanilla SAC as enough. FlashSAC adds large-scale data/model scaling, norm constraints, distributional critics, and exploration changes. XQC uses BN+WN+CE to improve critic conditioning. SimbaV2 constrains weights/features on a hypersphere and replaces MSE value regression with distributional value learning.

