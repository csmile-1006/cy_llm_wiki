---
    title: "FlashSAC: Fast and Stable Off-Policy Reinforcement Learning for High-Dimensional Robot Control"
    authors: "Donghu Kim, Youngdo Lee, Minho Park, Kinam Kim, I Made Aswin Nahendra, Takuma Seno, Sehee Min, Daniel Palenicek, Florian Vogt, Danica Kragic, Jan Peters, Jaegul Choo, Hojoon Lee"
    arxiv_id: "2604.04539"
    submitted: 2026-04-06
revised: 2026-05-15
    captured: 2026-06-03
    url: "https://arxiv.org/abs/2604.04539"
    doi: "https://doi.org/10.48550/arXiv.2604.04539"
    pdf: "raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf"
    subjects: "Machine Learning; Robotics"
    type: arxiv-paper
    ---

    # FlashSAC: Fast and Stable Off-Policy Reinforcement Learning for High-Dimensional Robot Control

    arXiv: [2604.04539](https://arxiv.org/abs/2604.04539)  
    DOI: [https://doi.org/10.48550/arXiv.2604.04539](https://doi.org/10.48550/arXiv.2604.04539)  
    Local PDF: `raw/papers/pdfs/arxiv-2604-04539-flashsac.pdf`

    This raw source record stores metadata and body-reading notes for the arXiv paper. The full PDF is stored separately in `raw/papers/pdfs/`.

    ## Body-Reading Notes

    - Method: uses 1024 parallel simulation environments, a large replay buffer, a 2.5M-parameter six-layer actor/critic, batch size 2048, very low update-to-data ratio, JIT compilation, and mixed precision.
- Stability: stacks inverted residual blocks with batch normalization and RMSNorm; uses cross-batch value prediction so current and target Q computations share BN statistics; adds a distributional critic with adaptive reward scaling and weight normalization.
- Exploration: parameterizes entropy target by a fixed action standard deviation across action dimensions and adds noise repetition for cheap temporally correlated exploration in parallel simulators.
- Experiments: covers state-based GPU simulator tasks, CPU single-environment tasks, vision-based DMControl tasks, and sim-to-real Unitree G1 locomotion.
- Results/ablations: high-dimensional tasks show the largest advantage; architectural components progressively bound weight/feature/gradient norms and reduce critic condition number; noise repetition improves convergence.
- Sim-to-real: reports stable flat-terrain locomotion after roughly minutes-scale training and stair climbing after several hours, substantially reducing PPO wall-clock training under the same sim-to-real pipeline.
