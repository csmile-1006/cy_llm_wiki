---
      title: "Distributional Critics"
      type: concept
      sources:
        - raw/papers/arxiv-2505-22642-fasttd3.md
- raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/arxiv-2509-25174-xqc.md
- raw/papers/arxiv-2502-15280-hyperspherical-normalization.md
- raw/papers/pdfs/arxiv-2505-22642-fasttd3.pdf
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
- raw/papers/pdfs/arxiv-2509-25174-xqc.pdf
- raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf
      related:
        - "[[critic-optimization]]"
- "[[off-policy-rl]]"
- "[[normalization-in-rl]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Distributional Critics


      Distributional critics estimate a return distribution or train value prediction with distributional objectives rather than only scalar MSE.

      ## Local Evidence

      FastTD3 uses a C51-style distributional critic. FlashSAC uses a categorical critic with adaptive reward scaling. XQC uses C51 with cross-entropy Bellman loss because it improves critic conditioning and bounds gradients. SimbaV2 uses categorical value prediction with KL loss and reward scaling/bounding to stabilize gradients.

