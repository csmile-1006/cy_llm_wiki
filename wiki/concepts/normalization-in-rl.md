---
      title: "Normalization In RL"
      type: concept
      sources:
        - raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/arxiv-2509-25174-xqc.md
- raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
- raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
- raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
      related:
        - "[[critic-optimization]]"
- "[[off-policy-rl]]"
- "[[distributional-critics]]"
- "[[effective-learning-rate]]"
- "[[hyperspherical-normalization]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Normalization In RL


      Normalization in RL controls feature, weight, activation, gradient, or target scale so learning remains stable with non-stationary replay and bootstrapping.

      ## Local Synthesis

      FlashSAC uses pre-activation batch normalization, RMSNorm, weight normalization, and reward scaling. XQC argues BN works better than LN for its critic-conditioning goal and pairs it with WN. SimbaV2 goes further by placing features and weights on hyperspheres.

## Relation To Simplicial Embeddings

[[simplicial-embeddings]] are adjacent to normalization but not identical. Normalization controls scale; SEM imposes simplex geometry through group-wise softmax, producing bounded, sparse features. In this wiki, SEM belongs under [[representation-geometry-in-rl]] alongside [[hyperspherical-normalization]].
