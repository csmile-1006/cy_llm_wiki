---
      title: "Effective Learning Rate"
      type: concept
      sources:
        - raw/papers/arxiv-2509-25174-xqc.md
- raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
- raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
- raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
      related:
        - "[[critic-optimization]]"
- "[[normalization-in-rl]]"
- "[[hessian-conditioning]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Effective Learning Rate


      Effective learning rate is a diagnostic relating update size to parameter scale, often approximated through gradient norm over weight norm. In these papers it is a practical lens for plasticity and stability.

      ## Local Evidence

      XQC uses BN+WN+CE to keep gradient norm and effective learning rate stable. SimbaV2 reports stable norms and ELR compared with Simba, whose encoder and predictor dynamics diverge during training.

