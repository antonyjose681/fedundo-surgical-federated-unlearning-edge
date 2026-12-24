# FedUndo: Surgical Backdoor Localization, Selective Unlearning & Restoration

**Author:** Antony Jose ([github.com/antonyjose681](https://github.com/antonyjose681) · [Portfolio](https://antonyjose681.github.io))  
**Target Platform:** 3× NVIDIA Jetson Orin Nano (CUDA 12.6) + 2× Vicharak AXON RK3588 (ARM NEON)  
**Presentation Theme:** Precision Deep Plum & Bronze Gold *(12-Slide Technical Architecture & Evaluation Case Study)*

> Zero-edge-overhead federated unlearning built and tested on a physical 5-node Jetson Orin Nano + Vicharak AXON cluster—cutting backdoor ASR from 99.98% to 0.048% in 13.4s with 0.00 MB edge bandwidth.

---

## View Technical Presentation (12 Slides)

- **[Open 12-Slide Technical Case Study Directly in Browser (PDF)](https://github.com/antonyjose681/fedundo-surgical-federated-unlearning-edge/blob/main/ANTONY_FedUndo_Surgical_Federated_Unlearning_Portfolio.pdf)** *(Recommended for instant recruiter & interviewer review)*
- **[Download Editable PowerPoint Presentation (PPTX)](https://github.com/antonyjose681/fedundo-surgical-federated-unlearning-edge/raw/main/ANTONY_FedUndo_Surgical_Federated_Unlearning_Portfolio.pptx)** *(Includes timed speaking notes & technical interview Q&A on every slide)*

*Note: This repository publishes the technical case-study presentation deck only (no source code or raw datasets are hosted here).*

---

## Key Verified Project Highlights

| Metric / Outcome | Verified Technical Scope |
|---|---|
| **99.98% → 0.048%** | Backdoor ASR Eradicated (99.95% Cut) |
| **82.26% Clean** | Utility Saved (-0.06% Drop; R50 → 82.70%) |
| **27.6× Faster** | 13.4 s Repair vs 370.6 s Full Retrain |
| **0 MB / 0 FLOPs** | Zero Edge Re-Computation During Repair |

### Architectural Decision Summary
> Key Architectural Decision: FedUndo is the ONLY method achieving BOTH <0.05% backdoor ASR AND higher Clean Accuracy (82.26%) than Full Scratch Retraining (81.42%), executing 27.6× faster with 0.00 MB edge bandwidth.

---

## Hardware & Software Components

### Hardware & Edge Compute
- **Coordinator & GPU Nodes:** 3× NVIDIA Jetson Orin Nano (6-core A78AE, 1024 CUDA / 32 Tensor Cores, 8 GB LPDDR5).
- **CPU Edge Clients:** 2× Vicharak AXON V0.2 (Rockchip RK3588 Quad A76 + Quad A55, 8 GB RAM).
- **Cluster Fabric:** Wired LAN + OpenSSH 8.9 (`4096-bit RSA`) + `rsync -avz` zlib (`<0.8 s/round`).
- **Resource Telemetry:** `293–311 MB` peak client RAM; `107.6 KB` serialized `.pt` model payload.

### Software Frameworks, SDKs & Protocols
- **Deep Learning Runtimes:** **PyTorch 2.5 (CUDA 12.6 / cuDNN 9.3)** on Jetson + **PyTorch 2.11 (OpenMP NEON)** on AXON.
- **Unlearning Core:** Modular Python packages (`detection`, `localization`, `unlearning`, `restoration`, `validation/release_gate.py`).
- **Enterprise & Visualization:** **NVIDIA FLARE 2.7** adapter, `config.yaml`, `pytest` unit/pipeline suite, HTML/JS Web UI.
- **Datasets & Rigor:** UCI N-BaIoT (`115` features, 11 classes), Edge-IIoTset reference, 3-seed hardware repeatability.

---

## ATS Technical Skills & Keywords

`Federated Unlearning` · `AI Security / Backdoor Defense` · `Adversarial Machine Learning` · `PyTorch (CUDA 12.6)` · `NVIDIA FLARE 2.7` · `Taylor Sensitivity Masking` · `Subspace Projection` · `Threat Attribution` · `MLSecOps Release Gating` · `NVIDIA Jetson Orin Nano` · `Rockchip RK3588 / ARM NEON` · `UCI N-BaIoT / NIDS` · `Distributed Edge Systems` · `Multi-Seed Validation` · `Pytest / CI Quality` · `Interactive Web Telemetry`

---

### Presentation Contents (12 Slides)
1. Executive Project Overview & Key Metrics
2. Problem Statement & Engineering Motivation
3. Project Objectives, Outputs & Industry Applications
4. Dataset Architecture & Preprocessing Pipeline
5. Proposed End-to-End System Architecture & Data Flow
6. Model Architecture & Algorithmic Working Principle
7. Explainable Architectural & Baseline Comparison Matrix
8. Hardware Components, Software Stack & ATS Skills Matrix
9. Implementation, Hyperparameters & Deployment Methodology
10. Experimental Results & Empirical Performance Evaluation
11. Engineering Challenges, Solutions & Antony's Individual Contributions
12. Conclusion, Production Roadmap & Q&A
