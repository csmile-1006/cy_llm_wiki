---
    title: "Hyperspherical Normalization for Scalable Deep Reinforcement Learning"
    authors: "Hojoon Lee, Youngdo Lee, Takuma Seno, Donghu Kim, Peter Stone, Jaegul Choo"
    arxiv_id: "2502.15280"
    submitted: 2025-02-21
revised: 2025-05-29
    captured: 2026-06-03
    url: "https://arxiv.org/abs/2502.15280"
    doi: "https://doi.org/10.48550/arXiv.2502.15280"
    pdf: "raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf"
    subjects: "Machine Learning"
    type: arxiv-paper
    ---

    # Hyperspherical Normalization for Scalable Deep Reinforcement Learning

    arXiv: [2502.15280](https://arxiv.org/abs/2502.15280)  
    DOI: [https://doi.org/10.48550/arXiv.2502.15280](https://doi.org/10.48550/arXiv.2502.15280)  
    Local PDF: `raw/papers/pdfs/arxiv-2502-15280-hyperspherical-normalization.pdf`

    This raw source record stores metadata and body-reading notes for the arXiv paper. The full PDF is stored separately in `raw/papers/pdfs/`.

    ## Body-Reading Notes

    - Architecture: replaces layer normalization with L2 normalization, decouples linear layers into unit-norm weights plus learnable scaling vectors, replaces residual connections with LERP on the hypersphere, and projects weights back to the unit sphere after updates.
- Value learning: replaces MSE Bellman loss with categorical distributional value prediction trained by KL loss, plus reward scaling and target bounding to keep gradients stable under varied reward magnitudes.
- Optimization analysis: SimbaV2 keeps feature norms, weight norms, gradient norms, and effective learning rates more stable than Simba, especially in DMC-Hard and HumanoidBench-Hard.
- Scaling: benefits from increasing critic width/depth and scales with higher UTD ratios without periodic reinitialization, while Simba tends to plateau or degrade.
- Results: reports strong online RL performance across 57 continuous-control tasks; average normalized scores rise from the prior Simba baseline and improve further at high UTD.
- Design study: input hyperspherical projection, magnitude-preserving shift, categorical loss, reward scaling/bounding, and learning-rate decay each matter; removing key projection or value-scaling pieces reduces performance.
