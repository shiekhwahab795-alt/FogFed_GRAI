[README.md](https://github.com/user-attachments/files/35509981/README.md)
# FogFed-GRAI

**Organization-Aware Hierarchical Federated Graph Learning for Privacy-Preserving and Poisoning-Resilient Intrusion Detection across Heterogeneous IoT Networks**

Official code for the paper submitted to *CMES (Computer Modeling in Engineering & Sciences)*.

> Sheikh Abdul Wahab†, Ayesha Saadia\*, Noshina Tariq†, Muhammad Rizwan Rashid Rana†
> † Equal contribution · \* Corresponding author: ayeshasaadia23@gmail.com

---

## Overview

Most federated IoT intrusion-detection studies split **one** benchmark among simulated clients. Real organizations differ far more: different testbeds, tools and feature distributions. FogFed-GRAI is an **edge → fog → cloud** framework where every organization owns a fog node:

- **Edge clients** train a 2-layer **GraphSAGE** encoder on a local k-NN flow graph.
- **Fog node (per organization)**
  - keeps **Batch-Norm statistics private** (Fog-BN)
  - runs a **Prototype-Consistency Filter (PCF)** against poisoned client updates
  - applies **pairwise-mask secure aggregation**
  - forwards a **top-k sparsified, error-feedback** delta to the cloud
- **Hierarchical Prototype Alignment (HPA)** loss aligns class geometry across organizations.
- **Label-free prototype test-time adaptation** for organizations never seen in training.

## Key Results (4 organizations, 5 seeds, Holm-corrected tests)

| Metric | FogFed-GRAI | Reference |
|---|---|---|
| Macro-F1 | **0.839** | FedAvg 0.674 (+0.165); on par with FedBN |
| Cloud traffic | **4.2 MB** | 61.1 MB (flat FL) |
| Cloud traffic, 8 → 200 clients | **constant** | grows linearly |
| 40% fog dropout per round | −0.024 macro-F1 | — |
| 10% model-poisoning clients | **0.822** | 0.478 without defense |
| Zero-day AUROC (prototype distance) | **0.700** | FedAvg 0.581 |
| Membership-inference AUC | 0.521 (≈ chance) | — |

**Open problem:** detection on a completely unseen organization stays low for all methods (macro-F1 ≤ 0.29).

## Datasets

Four NetFlow-v2 benchmarks (shared 43-feature schema), each treated as one organization:

| Organization | Dataset |
|---|---|
| Org 1 | NF-BoT-IoT-v2 |
| Org 2 | NF-ToN-IoT-v2 |
| Org 3 | NF-UNSW-NB15-v2 |
| Org 4 | NF-CSE-CIC-IDS2018-v2 |

Datasets are downloaded automatically via `kagglehub` (fallback: manual Drive folder → Kaggle search → merged NF-UQ-NIDS-v2). Duplicates and label conflicts are removed **before** splitting; a stratified sampled cache is saved to Google Drive.

## Repository Structure

```
├── FogFed_GRAI_v2_Complete.ipynb     # Full pipeline (v2)
├── FogFed_GRAI_v2_1_Complete.ipynb   # v2.1: + XGBoost subsampling (seed variance),
│                                     #        Central-MLP leave-one-domain-out, results gallery
├── paper/FogFed_GRAI_CMES.docx       # Manuscript
└── README.md
```

## Quick Start (Google Colab)

1. Open `FogFed_GRAI_v2_1_Complete.ipynb` in Colab.
2. `Runtime → Change runtime type → GPU` (T4 / L4 / A100).
3. Edit **Cell 1 (Configuration)** if needed: profile and which experiments to run.
4. `Runtime → Run all` and allow Google Drive access.
5. If Kaggle asks for login, enter your username and API key when prompted (asked only once).

Runs are **resumable**: each finished run is saved as a JSON file on Drive, so a disconnected session continues where it stopped.

## Notebook Pipeline

| Cell | Content |
|---|---|
| 1 | Configuration |
| 2 | Packages, Drive mount, output folders |
| 3 | Automatic dataset download |
| 4 | Label harmonisation, sampling, de-duplication, splits |
| 5 | Dataset tables & figures (T01–T07, F01–F05) |
| 6 | Flow graphs, GraphSAGE, metrics, test-time adaptation |
| 7 | Federated engine: FedAvg, FedProx, FedBN, MOON, HierFAVG, **FogFed-GRAI** |
| 8 | Methods, resumable runner, smoke test |
| 9 | Experiments A–K |
| 10 | Exp H: explainability, embedding alignment, efficiency, MIA privacy audit |
| 11 | Results: 40 tables + 42 figures + statistics |
| 12 | Excel workbook, index, zip archive |

## Experiments (seeds 42–46)

| ID | Experiment |
|---|---|
| A | Centralised / classical baselines + cross-domain transfer |
| B | Main comparison |
| C | Unseen organization (leave-one-domain-out) |
| D / D2 | Ablation |
| E | Hyper-parameter sensitivity |
| F | Scalability (8 → 200 clients, 4 → 20 fogs) |
| G | Fog-failure robustness |
| H | Explainability, alignment, efficiency, membership inference |
| I | Secure aggregation |
| J | Zero-day (unseen attack family) |
| K | Poisoning + PCF defense |

## Outputs

Saved to Google Drive: tables as **CSV / LaTeX / Excel**, figures as **PNG (300 dpi) / PDF**, a combined Excel workbook, results index and a zip archive.

## Requirements

Python 3.10+, PyTorch, PyTorch Geometric, scikit-learn, XGBoost, pandas, numpy, matplotlib, kagglehub. All packages are installed automatically in Cell 2.

## Citation

```bibtex
@article{wahab2026fogfedgrai,
  title   = {Organization-Aware Hierarchical Federated Graph Learning for Privacy-Preserving
             and Poisoning-Resilient Intrusion Detection across Heterogeneous Internet of Things Networks},
  author  = {Wahab, Sheikh Abdul and Saadia, Ayesha and Tariq, Noshina and Rana, Muhammad Rizwan Rashid},
  journal = {Computer Modeling in Engineering \& Sciences},
  year    = {2026},
  doi     = {10.32604/cmes.2026.000000}
}
```

