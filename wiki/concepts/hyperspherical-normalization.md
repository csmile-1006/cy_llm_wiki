---
      title: "Hyperspherical Normalization"
      type: concept
      sources:
        - raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
- raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
      related:
        - "[[normalization-in-rl]]"
- "[[critic-optimization]]"
- "[[effective-learning-rate]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Hyperspherical Normalization


      Hyperspherical normalization constrains features or weights to lie on a unit sphere, separating direction from scale.

      ## SimbaV2 Thread

      SimbaV2 applies L2 normalization to features, projects weights to the unit sphere after updates, uses learnable scalers for magnitude, and uses LERP-like residual updates on the hypersphere. This gives RL scale-up a stricter geometry than ordinary layer normalization.

