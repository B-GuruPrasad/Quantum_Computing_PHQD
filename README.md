# PHQD – Patch-based Hybrid Quantum Diffusion

A complete implementation of the **PHQD** method for high-quality image reconstruction using a hybrid classical-quantum pipeline on Fashion-MNIST.

---

## Project Structure

```
PHQD_MAJOR/
├── module1_autoencoder.py           # M1: Classical Conv-AE
├── module2_quantum_patch_encoding.py# M2: Quantum Patch Encoding
├── module3_stitching_cnn.py         # M3: Classical Stitching CNN
├── module4_classical_baselines.py   # M4: MLP + U-Net Baselines
├── module5_epqd.py                  # M5: EPQD Quantum Denoiser
├── run_phqd.py                      # Main pipeline runner
├── test_phqd.py                     # Smoke test (all modules)
├── requirements.txt
├── models/                          # Saved model weights (.pth)
└── outputs/
    ├── module1/   # Reconstructions, loss curves
    ├── module2/   # Quantum expectation heatmaps, patch grid
    ├── module3/   # Stitching comparison, latent maps
    ├── module4/   # Baseline comparison, MSE chart
    ├── module5/   # EPQD reconstructions, full comparison
    └── summary/   # Final MSE chart, JSON report
```

---

## Setup

```bash
pip install -r requirements.txt
```

---

## Running the Pipeline

### Full Pipeline (all 5 modules)
```bash
python run_phqd.py
```

### Single Module
```bash
python run_phqd.py --module 1   # Conv-AE only
python run_phqd.py --module 4   # Classical baselines only
python run_phqd.py --module 5   # EPQD only
```

### Quick Smoke Test (verify all imports & shapes)
```bash
python test_phqd.py
```

### Skip Quantum Modules (fast classical-only run)
```bash
python run_phqd.py --skip-quantum
```

### Custom Epochs
```bash
python run_phqd.py --epochs-ae 30 --epochs-epqd 20
```

---

## Module Overview

| # | Module | Input | Output | Key Method |
|---|--------|-------|--------|------------|
| 1 | Conv-AE | 1×28×28 image | 64×7×7 latent | Encoder/Decoder CNN |
| 2 | Quantum Patch Encoding | 64×7×7 latent | (NP, N_qubits) | PQC w/ angle encoding |
| 3 | Stitching CNN | (NP, 4) patches | 64×7×7 refined latent | Overlap-add + refinement |
| 4 | Classical Baselines | noisy patches | clean patches | MLP, U-Net |
| 5 | EPQD | noisy patches | clean patches | PQC + pre/post MLP |

---

## EPQD Configurations

| Config | Qubits | Layers | Ansatz / Readout |
|--------|--------|--------|--------|
| EPQD-S | 4 | 1 | Basic (CNOT ring + Rot, Z readout) |
| EPQD-M | 4 | 2 | Basic (Z readout) |
| EPQD-L | 4 | 3 | Basic (Z readout) |
| EPQD-IQP | 4 | 2 | IQP (ZZ interactions, Z readout) |
| **EPQD-6Q-V2** | **6** | **3** | **Data Re-uploading + X/Y/Z Multi-Basis + Joint StitchingCNN** |

---

## Measured Results (Fashion-MNIST `28×28`)

### 64-Sample Reconstruction & Denoising Benchmark (`σ = 0.3`)
| Model | Latent MSE ↓ | Image MSE ↓ | RMSE ↓ | MAE ↓ | PSNR (dB) ↑ | SSIM ↑ | Cosine Sim ↑ | Total Params |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Noisy (`σ=0.3`) | `0.090703` | `0.004220` | `0.06496` | `0.03638` | `23.75` | `0.8861` | `0.9848` | — |
| U-Net (Classical) | `0.023822` | `0.003619` | `0.06016` | `0.03199` | `24.41` | `0.9091` | `0.9855` | `1,904,640` |
| MLP (Classical) | `0.022450` | **`0.002466`** | **`0.04966`** | **`0.02842`** | **`26.08`** | `0.9235` | **`0.9905`** | `593,920` |
| EPQD-L (4q V1) | `0.027462` | `0.002918` | `0.05402` | `0.03089` | `25.35` | `0.9138` | `0.9890` | **`199,208`** |
| **EPQD-6Q-V2 (Ours)** | **`0.021487`** | `0.002524` | `0.05024` | `0.02860` | `25.98` | **`0.9284`** | `0.9903` | `235,196` |

### FID Evaluation (`1,000` Samples, `outputs/summary/fid_results.json`)
| Model | FID ↓ |
|---|---:|
| Conv-AE Clean | `8.96` |
| U-Net | `51.17` |
| MLP | `58.83` |
| **EPQD-6Q-V2 (6q V2)** | **`61.67`** |
| EPQD-L (4q V1) | `70.09` |
| EPQD-M (4q V1) | `70.31` |
| EPQD-S (4q V1) | `70.45` |
| EPQD-IQP (4q V1) | `70.48` |
| Noisy (`σ=0.3`) | `88.40` |

---

## Output Images

All outputs are saved at **300 DPI** (high quality):

- `outputs/module1/reconstruction.png` – Original vs AE reconstruction
- `outputs/module3/stitching_comparison.png` – Stitching CNN comparison
- `outputs/module4/baseline_comparison.png` – Classical MLP & U-Net comparison
- `outputs/module5/PHQD_full_comparison.png` – **Master comparison (All V1 + V2 6-qubit EPQD + Classical)**
- `outputs/module5/PHQD_6qubit_comparison.png` – **Upgraded 6-qubit EPQD-6Q-V2 vs Classical Baselines**
- `outputs/module5/PHQD_6qubit_MSE_comparison.png` – **6-qubit EPQD-6Q-V2 vs Classical Latent & Image MSE chart**
- `outputs/module5/PHQD_6qubit_PSNR_SSIM_comparison.png` – **6-qubit EPQD-6Q-V2 vs Classical PSNR & SSIM chart**
- `outputs/module5/PHQD_6qubit_FID_comparison.png` – **1,000-sample FID comparison chart (including EPQD-6Q-V2)**
- `outputs/module5/epqd_recon_EPQD-6Q-V2.png` – **6-qubit EPQD-6Q-V2 3-row reconstruction grid**
- `outputs/module5/epqd_6qubit_loss_curves.png` – **6-qubit EPQD-6Q-V2 3-phase training loss curves**
- `outputs/summary/PHQD_V2_summary.json` – **Complete V2 numerical metrics JSON for paper tables**
- `outputs/module5/PHQD_4qubit_MSE_comparison.png` – 4-qubit V1 MSE bar chart
- `outputs/module5/epqd_4qubit_loss_curves.png` – 4-qubit V1 training loss curves
- `outputs/module5/pqc_4qubit_circuit_diagram.png` – 4-qubit EPQD-L PQC circuit diagram
- `outputs/module5/pqc_6qubit_circuit_diagram.png` – **6-qubit EPQD-6Q-V2 PQC circuit diagram**

---

## Architecture Diagram

```
Fashion-MNIST Image (1×28×28)
         │
    ┌────▼────┐
    │ Encoder │  (Conv-AE Module 1)
    └────┬────┘
         │ Latent (64×7×7)
    ┌────▼──────────────┐
    │  Patch Extraction  │  Overlapping 2×2 patches
    └────┬──────────────┘
         │ Patches (NP × 256)
    ┌────▼──────────────┐
    │  Add Gaussian Noise │  σ = 0.3  (training signal)
    └────┬──────────────┘
         │
    ┌────▼──────────────┐     ┌──────────────┐     ┌──────────────┐
    │  EPQD (Quantum)    │  vs │  MLP Baseline │  vs │ U-Net Baseline│
    │  PQC Denoiser      │     └──────┬───────┘     └──────┬───────┘
    └────┬──────────────┘            │                     │
         │  Denoised Patches         ↓ MSE Comparison       ↓
    ┌────▼──────────────┐
    │  Stitch + Refine   │  (Module 3)
    └────┬──────────────┘
         │ Refined Latent (64×7×7)
    ┌────▼────┐
    │ Decoder │  (Conv-AE Module 1)
    └────┬────┘
         │
    High-Quality Reconstructed Image (1×28×28)
```
