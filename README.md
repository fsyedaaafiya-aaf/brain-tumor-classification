# Robust and Explainable Brain Tumor Classification

An academic deep learning research project investigating MRI-based brain tumor classification, cross-plane generalization, and prediction reliability.

## Project Overview

This project evaluates convolutional neural networks for classifying brain MRI images into four categories:

- Glioma
- Meningioma
- Pituitary tumor
- No tumor

The study focuses on classification accuracy, model robustness, explainability, and performance under distribution shifts.

## Technologies Used

- Python
- TensorFlow / Keras
- ResNet50
- EfficientNetV2B0
- Custom Convolutional Neural Networks
- NumPy
- Matplotlib
- Grad-CAM

## Dataset

BRISC 2025 Brain Tumor MRI Dataset

- 5,857 MRI images retained after duplicate auditing
- Four classification categories
- Axial, coronal, and sagittal imaging planes
- Leakage-aware dataset preparation

## Methodology

1. Dataset preparation and duplicate auditing
2. Image preprocessing and normalization
3. CNN architecture development and evaluation
4. Transfer learning
5. Leave-one-plane-out generalization experiments
6. Grad-CAM explainability analysis
7. Metadata-based prediction reliability analysis

## Experimental Results

| Experiment | Accuracy |
|---|---:|
| Custom CNN V4 - Official Test Set | 91.76% |
| ResNet50 - Official Test Set | 91.06% |
| ResNet50 - Unseen Sagittal Images | 82.15% |
| ResNet50 - Unseen Coronal Images | 83.72% |
| ResNet50 - Unseen Axial Images | 56.17% |
| Unseen Axial - Foreground Normalization | 63.73% |

These results demonstrate the importance of evaluating model reliability beyond overall classification accuracy.

## Key Findings

- High overall accuracy does not necessarily indicate strong generalization.
- MRI orientation significantly affects classification performance.
- Foreground intensity normalization improved unseen axial classification.
- Metadata-assisted prediction selection improved accepted-prediction accuracy from 96.86% to 99.00% at the same 70.45% coverage.

## Project Contributions

My contributions included cross-plane model evaluation, performance analysis, and investigation of model generalization using ResNet50.

The overall research and experimental results were developed collaboratively as part of a university team project.

## Academic Information

- Abu Dhabi University
- College of Engineering
- Deep Learning - AIRE410
- 2026

## Project Status

Academic research completed. Repository documentation and implementation files are being organized.

## Disclaimer

This project is intended for academic and research purposes only. It is not a clinically validated diagnostic system.
