# PSDT: Prior-Guided Semantic Distillation and Dual-Space Transformation for Few-Shot Object Detection in Remote Sensing Imagery

[![Status](https://img.shields.io/badge/Status-Under%20Review-blue)](#)
[![Venue](https://img.shields.io/badge/Venue-IEEE%20TGRS-informational)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Inference Overhead](https://img.shields.io/badge/Test--Time%20VLM%20Overhead-0.00%20ms-brightgreen)](#)

Official repository for **"PSDT: Prior-Guided Semantic Distillation and Dual-Space Transformation for Few-Shot Object Detection in Remote Sensing Imagery"**.

> **Release Notice:** This manuscript is currently under review. To maintain reproducibility and transparency while protecting review integrity, the complete training/evaluation codebase, pretrained checkpoints, and corrected DIOR Split 2 benchmark annotations will be released in full upon paper acceptance.

---

## Framework Overview

<p align="center">
  <img src="assets/framework.png" alt="PSDT Framework Overview" width="100%"/>
</p>

Few-shot object detection in remote sensing imagery (RS-FSOD) suffers from a coupled **dual-space sampling gap**: scarce $K$-shot support exemplars leave wide scale and context coverage gaps in the input space (causing upstream RPN misses) while clustering into isolated pockets in the 1024-D RoI feature space (causing downstream classifier overfitting). **PSDT** bridges both gaps using a single offline remote sensing VLM prior (**GeoRSCLIP**, benchmark-disjoint) purely during training:

1. **Prior-Guided Cross-Stage Semantic Distillation (`SD`)**: Estimates a monotone zero-shot scale-identifiability envelope $\tilde{R}_c(s)$ offline to filter low-resolution VLM blur noise during base pre-training (Stage 0) and anchors shared FPN representations against drift during few-shot fine-tuning (Stage 1) with a frozen projection branch.
2. **Continuous Contextual Aperture Transformation (`I-Trans`)**: Parameterized by the same offline envelope, instantiates novel targets across continuous identifiable scales onto novel-free base scenes. Both the domain scale floor $\rho$ and contextual viewing aperture $\ell^*(u)$ are derived in closed form from training statistics, automatically reconciling full-scene context preservation on wide-span multi-altitude archives (DIOR) with local windows on single-altitude surveys (NWPU VHR-10.v2).
3. **Semantically Anchored Manifold Interpolation (`F-Trans`)**: Once `I-Trans` restores multi-scale proposal recall, performs intra-class convex interpolation over unnormalized 1024-D novel positive RoI embeddings in the low-drift decoupled head.
4. **Zero Inference Overhead (`0.00 ms`)**: All auxiliary branches and transformation operators are active exclusively during training; at test time, the deployed detector is architecturally identical to the host detector.

---

## Main Benchmark Results

### 1. DIOR (4 Splits × 4 Shots, 11,738 Test Images, VOC-07 11-point Novel mAP50, %)

| Method | 3-shot | 5-shot | 10-shot | 20-shot | **16-Setting Avg.** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| SAE-FSDet (Host Baseline) | 19.22 | 21.35 | 24.71 | 29.28 | 23.64 |
| **PSDT (Ours)** | **29.41** | **33.39** | **37.29** | **40.87** | **35.24** (`+11.60`) |

### 2. NWPU VHR-10.v2 (2 Splits × 4 Shots × 3 Seeds, Novel mAP50, %)

| Split | Metric | 3-shot | 5-shot | 10-shot | 20-shot | **Avg.** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Split 1 | VOC-07 | 71.95 ± 1.50 | 70.06 ± 1.70 | 81.30 ± 0.96 | 83.42 ± 1.28 | **76.68** |
| Split 2 | VOC-07 | 66.01 ± 3.37 | 73.63 ± 1.15 | 74.89 ± 0.51 | 82.43 ± 0.48 | **74.24** |
| **Overall (24 runs)** | **VOC-07 / VOC-12** | **68.98 / 70.59** | **71.85 / 73.48** | **78.10 / 80.45** | **82.93 / 85.79** | **75.46 / 77.58** |

### 3. Cross-Detector Generalization (DIOR Split 2, Novel mAP50, %)

| Host Detector | 3-shot | 5-shot | 10-shot | 20-shot | **Avg. Gain** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| TFA w/cos → **+ PSDT** | 6.18 → **16.70** | 9.77 → **18.42** | 11.65 → **19.18** | 12.32 → **21.33** | **`+8.93`** |
| FSCE → **+ PSDT** | 13.85 → **26.66** | 15.28 → **27.75** | 16.87 → **30.43** | 20.30 → **33.37** | **`+12.98`** |
| SAE-FSDet → **+ PSDT** | 14.68 → **25.53** | 15.23 → **29.42** | 16.29 → **32.76** | 22.86 → **33.82** | **`+13.12`** |

---

## Release Roadmap

- [x] Initialize project repository and framework overview
- [ ] Release full implementation of `SD`, `I-Trans`, and `F-Trans` (upon acceptance)
- [ ] Release training/evaluation configs for `SAE-FSDet`, `FSCE`, and `TFA` backbones
- [ ] Release Stage-0 / Stage-1 pretrained weights and corrected DIOR Split 2 benchmark scripts

---

## Citation

If you find this work helpful in your research, please consider starring this repository. The formal BibTeX entry will be updated upon publication:

```bibtex
@article{psdt2026tgrs,
  title   = {PSDT: Prior-Guided Semantic Distillation and Dual-Space Transformation for Few-Shot Object Detection in Remote Sensing Imagery},
  journal = {IEEE Transactions on Geoscience and Remote Sensing},
  year    = {2026},
  note    = {Under Review}
}
```

## Acknowledgements

This codebase builds upon [MMFewShot](https://github.com/open-mmlab/mmfewshot), [SAE-FSDet](https://github.com/RSer-XDU/SAE-FSDet), [G-FSDet](https://github.com/RSer-XDU/G-FSDet), and [GeoRSCLIP](https://github.com/OmAI-Lab/RS5M). We sincerely thank the authors for their open-source contributions.
