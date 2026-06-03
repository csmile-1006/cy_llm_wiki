---
      title: "Hessian Conditioning"
      type: concept
      sources:
        - raw/papers/arxiv-2509-25174-xqc.md
- raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
      related:
        - "[[critic-optimization]]"
- "[[normalization-in-rl]]"
- "[[effective-learning-rate]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Hessian Conditioning


      Hessian conditioning describes how well-shaped an optimization landscape is for gradient-based learning. Poor condition numbers make gradient steps inefficient and unstable.

      ## XQC Thread

      XQC explicitly studies critic Hessian eigenspectra and argues that BN, weight normalization, and categorical cross-entropy Bellman loss produce dramatically better-conditioned local loss landscapes than common alternatives.

