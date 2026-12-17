# DFU GenAI Research V3
### Quality-Gated GAN Augmentation using WGAN-GP and LSTM

## Project Overview

Diabetic Foot Ulcers (DFU) are a serious complication of diabetes. Deep learning models can help analyse ulcer images, but limited medical image datasets make model training and generalisation challenging.

This research project explores the use of **Generative Adversarial Networks (GANs)** to generate synthetic diabetic foot ulcer images and investigate whether quality-based selection of synthetic images improves classification performance under limited-data conditions.

The project compares conventional data augmentation, randomly selected GAN-generated images, and quality-gated synthetic images.

## Research Objectives

- Investigate GAN-based synthetic image generation for DFU research.
- Implement WGAN-GP with and without an LSTM generator.
- Develop a quality-gating mechanism for selecting synthetic images.
- Compare real-only, classical augmentation and GAN-based approaches.
- Evaluate model performance under limited training data.
- Analyse synthetic image quality, diversity and classification reliability.
- Develop an interactive research prototype using Gradio.

## Methodology

The proposed workflow consists of the following stages:

1. **Dataset Acquisition:** Load and preprocess diabetic foot ulcer images.
2. **Data Auditing:** Identify duplicate and near-duplicate images.
3. **Data Splitting:** Create leakage-aware training, validation and testing sets.
4. **GAN Training:** Train different GAN architectures to generate synthetic images.
5. **Quality Gating:** Evaluate generated images using class agreement, similarity and diversity.
6. **Classification:** Train EfficientNet-B0 classifiers using different augmentation strategies.
7. **Evaluation:** Compare performance on real held-out test images.
8. **Visualization:** Present predictions, Grad-CAM explanations and synthetic image galleries through Gradio.

## Model Architectures

The project investigates three GAN architectures:

| Architecture | Description |
|---|---|
| cDCGAN | Conditional Deep Convolutional GAN baseline |
| WGAN-GP + CNN | Wasserstein GAN with Gradient Penalty |
| WGAN-GP + LSTM | WGAN-GP incorporating a two-layer LSTM generator |

**Classification Model:** EfficientNet-B0 with a frozen pretrained backbone and a trainable classification head.

**Optional Segmentation:** U-Net for wound-mask prediction and mask-based plausibility evaluation.

## Experimental Comparisons

The research includes five experimental approaches:

| Experiment | Approach |
|---|---|
| E1 | Real images only |
| E2 | Classical data augmentation |
| E3 | Randomly selected GAN-generated images |
| E4 | Quality-gated GAN-generated images |
| E5 | Mask-guided GAN augmentation |

The experiments investigate whether quality-based synthetic image selection provides better results than simply adding randomly generated images.

## Technologies Used

- **Programming Language:** Python
- **Deep Learning:** PyTorch, Torchvision
- **Generative AI:** GAN, WGAN-GP, LSTM
- **Classification:** EfficientNet-B0
- **Segmentation:** U-Net
- **Data Processing:** NumPy, Pandas, Pillow
- **Visualization:** Matplotlib, Seaborn
- **Evaluation:** Scikit-learn, TorchMetrics
- **Image Quality:** FID, KID, Precision and Recall
- **Interface:** Gradio
- **Environment:** Google Colab / Jupyter Notebook

## Project Structure

```text
DFU-GenAI-Research/
│
├── DFU_GenAI_V3_Research.ipynb
│
├── README.md
│
├── requirements.txt
│
└── Results/
    ├── tables/
    ├── figures/
    ├── models/
    └── logs/
```

*Note: Results folders and files are generated when the notebook is executed.*

## Installation and Execution

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd DFU-GenAI-Research
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Open the Notebook

Open `DFU_GenAI_V3_Research.ipynb` using Jupyter Notebook or Google Colab.

### 5. Configure the Experiment

The notebook provides three execution profiles:

- **Quick:** Basic execution and pipeline testing.
- **Demo:** Moderate experimental execution.
- **Research:** Multi-seed and multi-split experiments.

Start with the Quick profile before attempting longer experiments.

### 6. Execute the Notebook

Run all cells sequentially.

A GPU-enabled Google Colab environment is recommended for GAN training.

## Evaluation Metrics

The project considers the following evaluation metrics:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-Score
- AUROC
- FID (Fréchet Inception Distance)
- KID (Kernel Inception Distance)
- Expected Calibration Error (ECE)
- Brier Score

Paired bootstrap confidence intervals are also used to analyse differences between experimental approaches.

## Interactive Application

The project includes a Gradio-based research prototype with three main components:

**1. Classify + Explain**
- Upload an image.
- Obtain predicted class probabilities.
- View Grad-CAM visualization.
- View predicted wound-mask overlay when available.

**2. Synthetic Image Gallery**
- Browse accepted and rejected GAN-generated images.
- Examine quality-gating scores.

**3. Results Dashboard**
- View experimental performance metrics.

## Limitations

- The default dataset focuses on healthy skin versus diabetic foot ulcer images, not infected versus non-infected ulcers.
- Synthetic image quality does not guarantee clinical validity.
- Demographic information is unavailable for comprehensive bias analysis.
- Near-duplicate detection does not guarantee patient-level separation.
- The prototype is intended for research and educational purposes only.

**This project is not a medical diagnostic device and must not be used for clinical decision-making.**

## Reference

Vina et al. (2026). *Hybrid GAN-LSTM framework for diabetic foot ulcer image synthesis and automated diagnosis.* Frontiers in Medicine, 13, 1742345.

DOI: https://doi.org/10.3389/fmed.2026.1742345

## Project Information

**Project:** DFU GenAI Research V3  
**Domain:** Generative AI | Deep Learning | Medical Image Analysis  
**Application:** Diabetic Foot Ulcer Image Research

---

*This repository contains research code and an experimental implementation. Numerical results should be reported only after successful execution and evaluation of the experiments.*
