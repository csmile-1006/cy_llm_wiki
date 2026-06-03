---
      title: "Noise Repetition"
      type: concept
      sources:
        - raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
      related:
        - "[[off-policy-rl]]"
- "[[fast-robot-rl]]"
- "[[soft-actor-critic]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Noise Repetition


      Noise repetition is FlashSAC's lightweight exploration mechanism for temporally correlated action noise in massively parallel simulation.

      ## Why It Exists

      Pink noise or Ornstein-Uhlenbeck processes add overhead when each parallel environment needs its own correlated process. FlashSAC instead samples a noise vector and repeats it for a random interval, creating temporal correlation with minimal state.

