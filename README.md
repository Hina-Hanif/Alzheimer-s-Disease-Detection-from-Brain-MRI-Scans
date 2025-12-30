
# Alzheimer’s Disease Detection from Brain MRI using CNN

**An explainable deep learning approach for binary Alzheimer’s screening using brain MRI scans**

---

## Overview

Alzheimer’s disease is a progressive neurodegenerative condition that leads to cognitive decline and memory loss. Early detection is essential for timely intervention, yet manual analysis of brain MRI scans is time-consuming and highly dependent on expert interpretation.

This project presents an **end-to-end Convolutional Neural Network (CNN)** pipeline that automatically analyzes brain MRI scans and classifies them as **Healthy** or **Alzheimer’s**. The system emphasizes not only performance but also **interpretability, robustness, and responsible evaluation**, making it suitable as a medical decision-support prototype.

---

## Problem Statement

Given a brain MRI scan, automatically determine whether the scan shows signs consistent with Alzheimer’s disease.

### Classification Task

* **Healthy**
* **Alzheimer’s (any disease stage)**

To align with real-world clinical screening scenarios, the original multi-class diagnostic labels were reformulated into a **binary classification problem**, focusing on disease presence rather than stage prediction.

---

## Dataset

* Brain MRI scans stored in **Parquet format**
* Separate training and test splits
* Original labels:

  * `0` → Healthy
  * `1, 2, 3` → Alzheimer’s disease stages

### Label Reformulation

* Healthy → `0`
* Alzheimer’s → `1` (merged stages)

This formulation reflects realistic early-screening workflows used in clinical practice.

---

## Preprocessing Pipeline

Each MRI scan undergoes the following preprocessing steps:

1. Decoding from raw byte format
2. Conversion to grayscale
3. Resizing to **128 × 128**
4. Pixel normalization to **[0, 1]**
5. Class imbalance handling using **class weights**

These steps ensure consistency across samples and stabilize CNN training.

---

## Model Architecture

A **custom CNN** architecture was designed with an emphasis on efficiency and generalization:

* Convolutional layers for hierarchical feature extraction
* Max-pooling layers for spatial reduction
* Fully connected layers for classification
* Dropout regularization to mitigate overfitting

The architecture is intentionally lightweight to support fast training and inference while maintaining strong performance.

---

## Training Strategy

* **Loss Function:** Binary Cross-Entropy
* **Optimizer:** Adam
* **Regularization:** Dropout
* **Callbacks:**

  * EarlyStopping
  * ReduceLROnPlateau

Due to stochastic training behavior, performance consistency across runs was prioritized over single-run peak accuracy.

---

## Evaluation

### Quantitative Metrics

* Test accuracy (up to ~96% across runs)
* Confusion matrix
* Precision and recall
* Prediction confidence scores

### Visual Testing

To ensure realistic behavior, individual MRI scans were visually inspected alongside predictions:

* Correctly classified examples
* Incorrectly classified examples
* Confidence-aware prediction analysis

This step helps verify that the model generalizes beyond memorization.

---

## Model Explainability (Grad-CAM)

To improve transparency, **Gradient-weighted Class Activation Mapping (Grad-CAM)** was applied to visualize regions of the MRI that most influenced the model’s predictions.

Grad-CAM heatmaps help confirm that the CNN focuses on **meaningful anatomical regions**, reducing the risk of spurious decision-making and improving trust in medical AI applications.

---

## Practical Applications

* Automated MRI screening assistance
* Case prioritization for clinical review
* Research foundation for Alzheimer’s imaging studies

The system is designed as a **decision-support tool**, not a replacement for clinical diagnosis.

---

## Ethical Considerations

* This model is **not a diagnostic system**
* Predictions must be interpreted by qualified medical professionals
* External clinical validation is required before real-world deployment

---

## Technology Stack

* Python
* TensorFlow / Keras
* NumPy
* Matplotlib
* OpenCV

---

## Repository Structure

```
├── MRICNNfinal.ipynb   # Main training & evaluation notebook
├── README.md          # Project documentation
└── dataset/           # MRI data (not included)
```

---

## Disclaimer

This project is intended for **educational and research purposes only** and should not be used for medical diagnosis without proper validation and regulatory approval.

---

## Summary

This project demonstrates how convolutional neural networks can be responsibly applied to brain MRI analysis for Alzheimer’s screening. By combining robust preprocessing, efficient modeling, visual evaluation, and explainable AI techniques, the system provides a transparent and practical foundation for medical imaging research.

---


