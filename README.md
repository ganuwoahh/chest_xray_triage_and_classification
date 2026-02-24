Chest X-Ray Triage & Multi Label Classification

This project implements a two-stage computer vision pipeline for chest X-ray analysis using the NIH Chest X-ray dataset.

Instead of training a single multi-label model on all images, the pipeline mirrors a more realistic clinical flow:

Stage 1: Detect whether a chest X-ray is normal or abnormal

Stage 2: If abnormal, predict which pathologies are present (multi-label)

The focus is on model design, efficiency, and interpretability, not just accuracy.

Stage 1 — Binary Abnormality Classifier

Model: ResNet-18 (ImageNet pretrained)

Task: Normal vs Abnormal

Loss: Binary Cross-Entropy

Output: Probability of abnormality

Explainability: Grad-CAM used to verify spatial focus

All images are run through this model once, and the abnormality scores are cached to avoid repeated inference.

Stage 2 — Multi-Label Disease Classification

Training data: Only images flagged as abnormal by Stage 1

Model: ResNet-18 / ResNet-34 / EfficientNet-B0 (ImageNet pretrained)

Task: Multi-label prediction of 14 thoracic diseases

Loss: BCEWithLogitsLoss (independent labels, not mutually exclusive)

Metrics: Per-class AUROC

Optimisations:

Mixed precision (AMP)

Learning rate scheduling

Checkpointing

Explainability (Grad-CAM)

Class-specific Grad-CAM is generated for Stage-2 predictions

Some diseases show strong anatomical alignment (e.g. cardiomegaly, effusion)

Others exhibit weaker or spurious activations due to:

Class imbalance

Subtle radiographic signals

Limited spatial resolution

These limitations are discussed explicitly as part of the analysis.

Key Design Decisions

Two-stage hierarchy reduces noise from normal images

Binary gating improves multi-label learning signal

Lightweight backbones keep the project GPU-friendly and reproducible

Explainability is treated as a first-class component, not an afterthought

Outcome

The final system achieves reasonable per-class AUROC scores while remaining:

Interpretable

Computationally efficient

Aligned with real clinical decision flows

This project was built for portfolio and postgraduate (MSc AI / Data Science) applications, prioritizing clarity of reasoning over benchmark chasing.
