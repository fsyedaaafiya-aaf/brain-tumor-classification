# Robust and Explainable Brain Tumor Classification

University team research project investigating four-class brain MRI classification, cross-plane generalization and prediction reliability using the BRISC 2025 dataset.

## Overview

The study distinguishes glioma, meningioma, pituitary tumor and no tumor. It compares custom residual CNNs with transfer learning, investigates performance on unseen MRI orientations, and evaluates preprocessing and prediction reliability. Dataset auditing retained 5,857 images.

## Reported results

| Experiment | Accuracy |
|---|---:|
| Custom CNN V4, official test | 91.76% |
| ResNet50, official test | 91.06% |
| ResNet50, unseen sagittal | 82.15% |
| ResNet50, unseen coronal | 83.72% |
| ResNet50, unseen axial | 56.17% |
| Unseen axial, foreground normalization | 63.73% |

The team research also investigated Grad-CAM and metadata-assisted prediction selection. The latter improved accepted-prediction accuracy from 96.86% to 99.00% at 70.45% coverage. These are reported research results, not a new independent evaluation. The supplied V4 CSV exports are summarized separately in `results/`; they may represent different experiment runs from the final paper.

## Notebooks

| Notebook | Purpose |
|---|---|
| `custom_residual_cnn_v4.ipynb` | Multi-scale residual CNN with group normalization |
| `resnet50_fold_a.ipynb` | Cross-plane transfer learning |
| `resnet50_fold_c_robustness.ipynb` | Cross-plane robustness experiments |
| `cnn_v4_clahe.ipynb` | CLAHE contrast experiment |
| `cnn_v4_histogram_equalization.ipynb` | Histogram equalization experiment |

## Setup

The original notebooks target Google Colab with Google Drive and a GPU runtime. Open a notebook in Colab, select a GPU runtime, and install missing dependencies using `requirements.txt` (versions are not pinned because the complete original environment was not supplied). Mount your own Drive. The default project directory is `/content/drive/MyDrive/BRISC_Project`; change it in the setup cell or set `BRISC_PROJECT_DIR`.

Place the original BRISC archive and audited manifests in that directory:

```text
BRISC_Project/
  archive.zip
  train_split.csv
  val_split.csv
  test_audited.csv
```

Obtain the dataset from its original provider and respect its usage terms. The audited manifests were not supplied for this repository; they are required to reproduce the original split. Some later evaluation cells require previously trained models or prediction files. Review notebook paths before execution. The notebooks have not been rerun as part of packaging.

## Repository contents

- `notebooks/`: original experiment code, with saved outputs removed and project path made configurable.
- `results/`: supplied V4 training log and aggregate prediction summaries.
- `models/`: checkpoint handling notes; weights are not included.

## Contributions

Syeda Aafiya Fathima — team contributor. This repository documents collaborative academic research completed at Abu Dhabi University (AIRE410, 2026). Individual ownership of specific experiments should be confirmed with the team before public release.

## Limitations

Academic research only; not a clinically validated diagnostic system. The raw dataset, audited manifests, full paper, literature review and model checkpoints are not distributed here. Obtain co-author permission before public release of collaborative code and results.
