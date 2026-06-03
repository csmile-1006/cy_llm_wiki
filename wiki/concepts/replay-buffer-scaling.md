---
      title: "Replay Buffer Scaling"
      type: concept
      sources:
        - raw/papers/arxiv-2604-04539-flashsac.md
- raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf
      related:
        - "[[off-policy-rl]]"
- "[[fast-robot-rl]]"
- "[[critic-optimization]]"
      created: 2026-06-03
      updated: 2026-06-03
      confidence: high
      ---

      # Replay Buffer Scaling


      Replay buffer scaling changes how much past experience remains available to an off-policy learner.

      ## FlashSAC Thread

      FlashSAC argues that high-dimensional tasks contain rare but important state-action regions that can be overwritten in small buffers. Its analysis finds a tradeoff: larger buffers improve stability up to a point, but overly large buffers can slow learning because fresh high-quality samples are replayed less often.

