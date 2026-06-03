---
    title: "Learning Sim-to-Real Humanoid Locomotion in 15 Minutes"
    authors: "Younggyo Seo, Carmelo Sferrazza, Juyue Chen, Guanya Shi, Rocky Duan, Pieter Abbeel"
    arxiv_id: "2512.01996"
    submitted: 2025-12-01
    captured: 2026-06-03
    url: "https://arxiv.org/abs/2512.01996"
    doi: "https://doi.org/10.48550/arXiv.2512.01996"
    pdf: "raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf"
    subjects: "Robotics; Artificial Intelligence; Machine Learning"
    type: arxiv-paper
    ---

    # Learning Sim-to-Real Humanoid Locomotion in 15 Minutes

    arXiv: [2512.01996](https://arxiv.org/abs/2512.01996)  
    DOI: [https://doi.org/10.48550/arXiv.2512.01996](https://doi.org/10.48550/arXiv.2512.01996)  
    Local PDF: `raw/papers/pdfs/arxiv-2512-01996-sim-to-real-humanoid-locomotion-15-minutes.pdf`

    This raw source record stores metadata and body-reading notes for the arXiv paper. The full PDF is stored separately in `raw/papers/pdfs/`.

    ## Body-Reading Notes

    - Recipe: uses FastSAC and FastTD3 for full-body humanoid control, with joint-limit-aware action bounds, observation/layer normalization, adjusted critic learning choices, tuned exploration hyperparameters, and Adam settings selected for large-batch training.
- Reward design: deliberately keeps locomotion rewards compact, using essential velocity, foot-height, default-pose, foot-orientation, alive, torso, and action-rate terms plus curricula, rather than heavy humanoid reward shaping.
- Domain randomization: applies rough terrain, push perturbations, action delay, PD-gain randomization, mass/friction randomization, and center-of-mass randomization for G1.
- Experiments: trains G1 and T1 velocity tracking policies on a single RTX 4090 and whole-body tracking policies on multi-GPU L40 setups.
- Results: FastSAC/FastTD3 train G1/T1 locomotion policies in about 15 minutes under strong randomization; FastSAC often outperforms FastTD3 on longer motion tracking, plausibly because maximum-entropy exploration helps.
- Deployment: demonstrates Unitree G1 whole-body tracking policies for long motions such as dance, with deployable behavior rather than just simulation curves.
