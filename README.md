# PSDT: Prior-Guided Semantic Distillation and Dual-Space Transformation for Few-Shot Object Detection in Remote Sensing Imagery

[![Status](https://img.shields.io/badge/Status-Under%20Review-blue)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Inference Overhead](https://img.shields.io/badge/Inference%20Overhead-Zero%20Extra%20Params-brightgreen)](#)

Official repository for **"PSDT: Prior-Guided Semantic Distillation and Dual-Space Transformation for Few-Shot Object Detection in Remote Sensing Imagery"**.

---

## Framework Overview

<p align="center">
  <img src="assets/framework.png" alt="PSDT Framework Overview" width="100%"/>
</p>

Few-shot object detection in remote sensing imagery (RS-FSOD) is challenging when scarce $K$-shot support examples cover only a small portion of the object scales encountered at test time, reducing upstream RPN proposal recall while restricting downstream 1024-D RoI embeddings to narrow neighborhoods. **PSDT** addresses both issues purely during training using offline scale-identifiability priors estimated by a frozen remote sensing VLM (**GeoRSCLIP**, pretrained on RS5M):

1. **Prior-Guided Semantic Distillation (`SD`)**: Estimates a monotone scale-identifiability envelope $\tilde{R}_c(s)$ offline to weight region-level semantic distillation from GeoRSCLIP during base training (Stage 0), suppressing noisy supervision on small, low-resolution targets while keeping the projection branch frozen during fine-tuning (Stage 1).
2. **Prior-Guided Input-Space Transformation (`I-Trans`)**: Guided by the same offline envelope $\tilde{R}_c(s)$, samples target scales down to an empirical dataset scale bound $\rho$ and composites novel support targets onto base-class training scenes using a closed-form contextual crop aperture $\ell^*(u)$ adapted to the sampled scale and compositing budget.
3. **Intra-Class Feature-Space Transformation (`F-Trans`)**: Once `I-Trans` expands multi-scale novel proposal coverage, performs intra-class linear interpolation over positive 1024-D novel RoI embeddings in the decoupled classifier head to improve classification consistency.
4. **Training-Only Design**: All auxiliary branches and transformation operators are used only during training, so inference retains the original detector architecture and parameter count (62.30M parameters for SAE-FSDet).

---

## Main Benchmark Results

### 1. DIOR (4 Splits × 4 Shots, 11,738 Test Images, VOC-07 11-point Novel mAP50, %)

| Method | 3-shot | 5-shot | 10-shot | 20-shot | **Avg.** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| SAE-FSDet (Host Baseline) | 19.22 | 21.35 | 24.71 | 29.28 | 23.64 |
| **PSDT (Ours)** | **29.41** | **33.39** | **37.29** | **40.87** | **35.24** (`+11.60`) |

### 2. NWPU VHR-10.v2 (2 Splits × 4 Shots, 293 Test Images, VOC-07 11-point Novel mAP50, %, Mean over 3 Runs)

| Split / Setting | 3-shot | 5-shot | 10-shot | 20-shot |
| :--- | :---: | :---: | :---: | :---: |
| Split 1 (Baseline → **PSDT**) | 61.82 → **71.95** | 66.86 → **70.06** | 75.49 → **81.30** | 77.14 → **83.42** |
| Split 2 (Baseline → **PSDT**) | 59.19 → **66.01** | 66.12 → **73.63** | 71.44 → **74.89** | 76.38 → **82.43** |
| **Two-Split Avg. (Baseline → PSDT)** | 60.51 → **68.98** | 66.49 → **71.85** | 73.47 → **78.10** | 76.76 → **82.93** |

### 3. Cross-Detector Generalization (DIOR Split 2, Novel mAP50, %)

| Host Detector | 3-shot | 5-shot | 10-shot | 20-shot | **Avg. (Gain)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| TFA w/cos → **+ PSDT** | 6.18 → **16.70** | 9.77 → **18.42** | 11.65 → **19.18** | 12.32 → **21.33** | 9.98 → **18.91** (`+8.93`) |
| FSCE → **+ PSDT** | 13.85 → **26.66** | 15.28 → **27.75** | 16.87 → **30.43** | 20.30 → **33.37** | 16.58 → **29.55** (`+12.97`) |
| SAE-FSDet → **+ PSDT** | 14.68 → **25.53** | 15.23 → **29.42** | 16.29 → **32.76** | 22.86 → **33.82** | 17.27 → **30.38** (`+13.11`) |

---

## Release Roadmap

- [x] Initialize project repository and framework overview
- [ ] Release full implementation of `SD`, `I-Trans`, and `F-Trans` (upon acceptance)
- [ ] Release training/evaluation configs for `SAE-FSDet`, `FSCE`, and `TFA` backbones
- [ ] Release Stage-0 / Stage-1 pretrained weights and evaluation scripts

---

## Citation

If you find this work helpful in your research, please consider starring this repository. The formal BibTeX entry will be updated upon publication:

```bibtex
@article{psdt2026,
  title   = {PSDT: Prior-Guided Semantic Distillation and Dual-Space Transformation for Few-Shot Object Detection in Remote Sensing Imagery},
  year    = {2026},
  note    = {Under Review}
}
```

## Acknowledgements

This codebase builds upon [MMFewShot](https://github.com/open-mmlab/mmfewshot), [SAE-FSDet](https://github.com/RSer-XDU/SAE-FSDet), [G-FSDet](https://github.com/RSer-XDU/G-FSDet), and [GeoRSCLIP](https://github.com/OmAI-Lab/RS5M). We sincerely thank the authors for their open-source contributions.
