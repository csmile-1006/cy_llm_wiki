---
title: "Simplicial Embeddings Improve Sample Efficiency in Actor-Critic Agents"
authors: "Johan Obando-Ceron, Walter Mayor, Samuel Lavoie, Scott Fujimoto, Aaron Courville, Pablo Samuel Castro"
arxiv_id: "2510.13704v1"
submitted: 2025-10-15
captured: 2026-06-03
url: "https://arxiv.org/abs/2510.13704v1"
doi: "https://doi.org/10.48550/arXiv.2510.13704"
pdf: "raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf"
subjects: "Machine Learning; Artificial Intelligence; Robotics"
type: arxiv-paper
---

# Simplicial Embeddings Improve Sample Efficiency in Actor-Critic Agents

arXiv: [2510.13704v1](https://arxiv.org/abs/2510.13704v1)  
DOI: [https://doi.org/10.48550/arXiv.2510.13704](https://doi.org/10.48550/arXiv.2510.13704)  
Local PDF: `raw/papers/pdfs/arxiv-2510-13704v1-simplicial-embeddings.pdf`

This raw source record stores metadata and body-reading notes for the arXiv paper. The full PDF is stored separately in `raw/papers/pdfs/`.

## Body-Reading Notes

- Problem: fast actor-critic methods can be wall-clock efficient through parallel simulation but still sample-inefficient, which matters for robotics, expensive simulators, sustainability, and real-world transfer.
- Main idea: add simplicial embeddings (SEM), a differentiable group-wise softmax layer that constrains hidden features to products of simplices, yielding sparse, bounded, structured representations without auxiliary losses.
- Mechanism claim: non-stationary targets exacerbate representation collapse; SEM preserves effective rank, reduces dormant neurons, bounds feature norms, and stabilizes critic bootstrapping.
- Integration: SEM can be inserted into actor, critic, or both; the authors find actor-side SEM, especially at the penultimate actor layer, gives the strongest gains, while critic-only SEM is more moderate.
- FastTD3 ablations: SEM remains helpful across variations in number of environments, replay-buffer size, batch size, CDQ, C51 distributional critics, and exploration noise scale.
- Broader evaluation: SEM improves FastTD3, FastTD3-SimBaV2, FastSAC, PPO on Atari/IsaacGym, FastTD3 on Booster T1, MTBench, and FQL offline-to-online transitions.
- Limitations: SEM is not a universal fix; extreme distribution shift or sparse rewards may still cause drift, and SEM adds L, V, and temperature hyperparameters that need light tuning.
