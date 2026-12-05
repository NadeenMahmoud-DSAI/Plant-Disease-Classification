<div align="center">

# 🌿 Plant Disease Classification

**Explainable AI for Precision Agriculture**

Multimedia Analytics · DSAI 413 · Zewail City

![SVM](https://img.shields.io/badge/SVM-83.11%25-87986A)
![ResNet18](https://img.shields.io/badge/ResNet--18-98.46%25-294C3D)
![Dataset](https://img.shields.io/badge/PlantVillage-38%20classes-B8C9B3)

</div>

## Overview

This project compares a classical SVM using handcrafted color and texture features with a pretrained ResNet-18 for multiclass classification of healthy and diseased crop leaves. Grad-CAM visualizations help inspect regions that influence the deep learning model’s predictions.

## Dataset

- **Source:** [PlantVillage dataset](https://huggingface.co/datasets/mohanty/PlantVillage) ([original repository](https://github.com/spMohanty/PlantVillage-Dataset)).
- **License:** CC BY-SA 3.0 as recorded from the author’s dataset card in the executed notebook; consult the source for applicable terms.
- **Citation:** Mohanty, Hughes and Salathé (2016), [Using Deep Learning for Image-Based Plant Disease Detection](https://doi.org/10.3389/fpls.2016.01419).
- **Cleaned dataset:** 54,155 color images, 38 classes.
- **Splits:** 37,888 training, 8,143 validation, and 8,124 test images.

The notebook checks image quality, exact duplicates and perceptual near-duplicates. Detected related images are grouped before splitting, and augmentation is restricted to training data.

## Methodology

```mermaid
flowchart TD
    A[PlantVillage images] --> B[Quality and duplicate checks]
    B --> C[Group-aware train / validation / test split]
    C --> D[Color histograms and LBP]
    C --> E[ImageNet normalization and training augmentation]
    D --> F[Scaled features and Linear SVM]
    E --> G[ResNet-18 transfer learning]
    F --> H[Held-out test evaluation]
    G --> H
    G --> I[Grad-CAM explanations]
```

## Experimental results

Results below are from the supplied executed notebook, not a new experiment.

| Test metric | SVM | ResNet-18 |
|---|---:|---:|
| Accuracy | 83.11% | **98.46%** |
| Macro precision | 81.76% | **98.00%** |
| Macro recall | 78.94% | **98.48%** |
| Macro F1 | 79.95% | **98.19%** |
| Weighted F1 | 82.74% | **98.47%** |
| Macro OvR ROC-AUC | 0.980358 | **0.999938** |

![Model performance comparison](results/figures/metric_comparison.png)

![ResNet training curves](results/figures/training_curves.png)

## Explainability

Grad-CAM examples were extracted from the executed notebook without changing their appearance. See all six correct/incorrect prediction examples in [results/figures](results/figures).

![Grad-CAM correct prediction example](results/figures/gradcam_correct_1.png)

![Grad-CAM incorrect prediction example](results/figures/gradcam_incorrect_1.png)

## How to run

**Google Colab (recommended):** upload [the notebook](notebooks/Plant_Disease_Classification.ipynb), enable a GPU via Runtime → Change runtime type, then Run all. The notebook downloads the dataset and trains the models. Internet access is required for dataset downloads and pretrained weights unless the necessary files are already available locally.

**Kaggle:** import the notebook, enable GPU and Internet (if available), and run all cells. For local images, set `PLANTVILLAGE_COLOR_DIR` to the directory containing class folders and `PLANTVILLAGE_LEAF_MAP` to the local leaf metadata file when available.

**Local environment:** install dependencies using `pip install -r requirements.txt` and launch Jupyter. Select a compatible PyTorch/Torchvision build for your system and GPU. The supplied notebook records PyTorch 2.14.1+cu130; complete package versions were not recorded, so requirements are unpinned.

## Repository structure

```text
Plant-Disease-Classification/
├── notebooks/
│   └── Plant_Disease_Classification.ipynb
├── results/
│   └── figures/                  # Original PNG outputs from notebook
├── README.md
├── requirements.txt
└── .gitignore
```

Running the notebook generates `plant_outputs/` with model weights, feature caches, split manifest, evaluation tables and figures. These generated files are not bundled here; the trained weights were not supplied separately. Add the report and presentation when finalized. The supplied notebook is preserved byte-for-byte, including its markdown and executed outputs.

## Limitations

- PlantVillage is primarily a controlled-image dataset; field-image performance was not established.
- Duplicate detection reduces, but cannot eliminate, the risk of unidentified related leaves crossing partitions.
- SVM inference was timed with cached features while ResNet inference included image loading and preprocessing; the timing values are not directly comparable.
- Grad-CAM indicates influential image regions, not verified disease localization.

---

DSAI 413 · Fall 2026 · Academic project
