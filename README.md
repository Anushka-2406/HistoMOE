# HistoMOE Pre-Requisite Task

A reproducible pipeline for predicting spatially-resolved gene expression directly from histology (H&E) images, built on the [HEST-1k dataset](https://huggingface.co/datasets/MahmoodLab/hest) and evaluated across multiple tissue types using pathology foundation models.

---

## Overview

This project implements and benchmarks the gene expression prediction task from the [HEST paper](https://arxiv.org/abs/2406.16192). Given a Whole Slide Image (WSI) and paired spatial transcriptomics data, we:

1. Extract 224×224 image patches centered on each spatial spot
2. Encode patches into dense embeddings using pretrained vision models
3. Predict the top-50 highly variable genes (HVGs) from those embeddings
4. Evaluate predictions using mean Pearson R (the paper's primary metric)

Two models are compared — **Phikon** (a pathology foundation model) vs **ResNet50** (ImageNet baseline) — to quantify the value of domain-specific pretraining for computational pathology.

---

## Dataset

Samples are pulled from the **HEST-1k** dataset hosted on Hugging Face:

| Sample ID | Organ    | Cancer Type | Technology |
|-----------|----------|-------------|------------|
| TENX95    | Breast   | IDC         | Xenium     |
| MEND139   | Prostate | PRAD        | Visium     |
| TENX111   | Colon    | COAD        | Visium     |

Each sample contains a high-resolution WSI (`.tiff`) and a matched gene expression file (`.h5ad`) with spatial coordinates.

---

## Pipeline

```
WSI + .h5ad
     │
     ▼
[Notebook 1] Patch Extraction
  - Align spots to pixel coordinates
  - Crop 224×224 patches per spot
  - Save patches → .h5 + expression → .pkl
     │
     ▼
[Notebook 2] Embedding (Phikon)        [ResNet50 Notebook] Embedding (Baseline)
  - Load owkin/phikon (ViT, 768-dim)     - Load ResNet50 (ImageNet, 2048-dim)
  - Batch inference on GPU               - Batch inference on GPU
  - Save embeddings → .npy               - Save embeddings → .npy
     │                                        │
     └──────────────────┬─────────────────────┘
                        ▼
               [Notebook 3] Benchmark
                 - PCA (256) + Ridge Regression
                 - XGBoost (5-fold CV)
                 - Metric: Mean Pearson R
                 - Results table + bar chart
```

---

## Google Drive Link 

[Google Drive Link](https://drive.google.com/drive/folders/1fCn8MjLwBXGjgHdJLhbol9dAWV9GjVJf?usp=sharing)

---

## Notebooks

| Notebook | Description |
|----------|-------------|
| `HEST_Notebook1_Setup_and_Data.ipynb` | Environment setup, HuggingFace authentication, patch extraction, expression alignment, Drive storage |
| `HEST_Notebook2_Embeddings.ipynb` | Load Phikon (ViT-B), batch embed all patches, alignment verification |
| `HEST_Notebook3_Benchmark.ipynb` | Train PCA+Ridge and XGBoost regressors, evaluate with 5-fold CV, plot results |
| `HEST_Notebook_RESNET50.ipynb` | Load ResNet50 (ImageNet), extract 2048-dim embeddings as a baseline and train on both the regressors and compare with Phikon results. |

All notebooks are designed for **Google Colab** with T4 GPU and persistent **Google Drive** storage.

---

## Models

### Phikon — `owkin/phikon`
- Architecture: ViT-B/16, loaded via HuggingFace Transformers
- Pretrained on a large corpus of pathology H&E slides
- Output: 768-dimensional CLS token embedding
- Domain-specific: understands cellular morphology

### ResNet50 — ImageNet baseline
- Architecture: ResNet50, loaded via `torchvision`
- Pretrained on ImageNet-1k (natural images, no pathology)
- Output: 2048-dimensional feature vector (final FC replaced with Identity)
- Included to quantify the value of domain-specific pretraining

---

## Results

### Benchmark Chart
[Gene Expression Prediction  — ResNet50 vs Phikon]

<img width="2385" height="923" alt="model_comparison" src="https://github.com/user-attachments/assets/ad8194dd-9361-47f0-83db-ed300b05a520" />



### Detailed Results (Mean Pearson R, 5-fold CV)

| Tissue | Cancer | Model | PCA + Ridge | XGBoost |
|--------|--------|-------|-------------|---------|
| Breast | IDC | ResNet50 | 0.469 ± 0.004 | 0.462 ± 0.003 |
| Breast | IDC | **Phikon** | **0.494 ± 0.003** | 0.484 ± 0.004 |
| Prostate | PRAD | ResNet50 | 0.104 ± 0.002 | 0.107 ± 0.005 |
| Prostate | PRAD | **Phikon** | **0.134 ± 0.004** | 0.133 ± 0.003 |
| Colon | COAD | ResNet50 | 0.389 ± 0.005 | 0.380 ± 0.007 |
| Colon | COAD | **Phikon** | **0.435 ± 0.009** | 0.430 ± 0.008 |

### Phikon vs ResNet50 — Improvement Summary

| Tissue | Cancer | Phikon Improvement |
|--------|--------|--------------------|
| Breast | IDC | +5.2% |
| Prostate | PRAD | +28.9% |
| Colon | COAD | +11.7% |
| **Average** | | **+15.3%** |

Phikon consistently outperforms ResNet50 across all three tissue types and both regression methods, confirming the value of domain-specific pathology pretraining. The largest gain is observed in Prostate (PRAD) at +28.9%, suggesting that histological features in prostate tissue particularly benefit from pathology-aware representations.

### Comparison with HEST Paper Reference Scores (Phikon, PCA+Ridge)

| Tissue | Cancer | Ours | Paper Reference |
|--------|--------|------|-----------------|
| Breast | IDC | 0.494 ± 0.003 | ~0.53 ± 0.09 |
| Prostate | PRAD | 0.134 ± 0.004 | ~0.34 ± 0.07 |
| Colon | COAD | 0.435 ± 0.009 | ~0.26 ± 0.005 |

> **Note:** Our Prostate (PRAD) scores are substantially lower than the paper's reference (~0.134 vs ~0.34). This may reflect differences in the specific sample used (MEND139 vs the paper's sample), preprocessing choices, or the number of spots available in that biopsy. Breast and Colon results are in the expected range. Colon even performed better.

---

## Evaluation

**Metric:** Mean Pearson R across 50 highly variable genes, computed per-gene across all spots and then averaged.

**Protocol:** 5-fold cross-validation with `random_state=42` for reproducibility.

**Regression methods:**

- **PCA + Ridge** — PCA reduces embedding to 256 dims; Ridge alpha = `100 / (M × C)` (exact paper formula)
- **XGBoost** — `n_estimators=100`, `max_depth=3`, `lr=0.1`, `subsample=0.8`, GPU-accelerated

---

## Requirements

```bash
# Python packages
pip install scanpy anndata hest
pip install openslide-python tifffile pillow
pip install timm huggingface_hub transformers
pip install xgboost scikit-learn scipy
pip install h5py tqdm shapely
pip install matplotlib seaborn

# System
apt-get install -y openslide-tools
```

**Hardware:** Google Colab T4 GPU (15 GB VRAM) is sufficient. Embedding extraction takes ~10 min per sample for Phikon and ~5 min for ResNet50.

---

## Setup

### 1. HuggingFace Token

The HEST dataset requires a HuggingFace account with access granted to `MahmoodLab/hest`. Store your token as a Colab secret named `HF_TOKEN`.

```python
from google.colab import userdata
HF_TOKEN = userdata.get('HF_TOKEN')
```

### 2. Google Drive Structure

```
MyDrive/HEST_project/
├── patches/
│   ├── patches_TENX95.h5
│   ├── patches_MEND139.h5
│   └── patches_TENX111.h5
├── expr/
│   ├── expr_TENX95.pkl
│   ├── expr_MEND139.pkl
│   └── expr_TENX111.pkl
├── embeddings/
│   ├── TENX95_phikon.npy
│   ├── TENX95_resnet50.npy
│   └── ...
├── results/
│   ├── benchmark_results.pkl
│   └── benchmark_results_resnet50.pkl
└── figures/
```

### 3. Run Order

Run notebooks strictly in order — each notebook depends on outputs from the previous one:

```
Notebook 1  →  Notebook 2   →  Notebook 3  →  ResNet50 Notebook
```

---

## File Formats

| File | Format | Contents |
|------|--------|----------|
| `patches_{sid}.h5` | HDF5 | `patches` dataset: `(N, 224, 224, 3)` uint8 array |
| `expr_{sid}.pkl` | Pickle | `{'expr': np.ndarray (N×50), 'genes': list[str]}` |
| `{sid}_{model}.npy` | NumPy | `(N, embed_dim)` float32 embeddings |
| `benchmark_results.pkl` | Pickle | Nested dict of per-sample, per-model Pearson R scores |

---

## Key Implementation Notes

**Patch–expression alignment:** Rows in `patches_*.h5` and `expr_*.pkl` are ordered identically — row `i` in both files corresponds to the same spatial spot.

**Phikon inference:**
```python
outputs = model(pixel_values=batch)
embeddings = outputs.last_hidden_state[:, 0, :]  # CLS token
```

**ResNet50 inference:**
```python
model.fc = nn.Identity()  # strip classification head
embeddings = model(batch)  # direct 2048-dim output
```

**Ridge alpha formula (from paper):**
```python
alpha = 100.0 / (embed_dim * n_genes)  # e.g., 100 / (768 * 50)
```

---

## Acknowledgements

- [HEST paper](https://arxiv.org/abs/2406.16192) 
- [MahmoodLab/hest](https://huggingface.co/datasets/MahmoodLab/hest) — dataset on HuggingFace
- [owkin/phikon](https://huggingface.co/owkin/phikon) — pathology foundation model
