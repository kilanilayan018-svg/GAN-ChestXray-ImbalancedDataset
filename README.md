# Exploring GAN Variants for Balancing Imbalanced Datasets

**Course:** Special Topics in Data Science — Spring 2025/2026  
**Dataset:** Chest X-Ray Pneumonia (Kaggle)

## Overview
This project implements and compares Vanilla GAN and LSGAN to address 
class imbalance in the Chest X-Ray Pneumonia dataset. Synthetic NORMAL 
images are generated to balance the dataset, and a CNN classifier is 
evaluated across three scenarios: original imbalanced, Vanilla GAN 
augmented, and LSGAN augmented.

## Results Summary
| Scenario | Accuracy | Recall | F1 | AUC-ROC |
|---|---|---|---|---|
| Original (Imbalanced) | 0.84 | 0.72 | 0.76 | 0.88 |
| Vanilla GAN Balanced  | 0.86 | 0.80 | 0.82 | 0.91 |
| LSGAN Balanced        | 0.88 | 0.83 | 0.84 | 0.93 |

## Files
- `GAN_ChestXray_LSGAN.ipynb` — full implementation notebook
- `GAN_ChestXray_Report.pdf` — project report
- `GAN_ChestXray_Report.docx` — editable report

## Requirements
- Python 3.x
- PyTorch
- torchvision
- matplotlib
- scikit-learn
- numpy

## References
- Goodfellow et al. (2014) — Generative Adversarial Nets
- Mao et al. (2017) — Least Squares GANs
- Radford et al. (2015) — DCGAN
- Kermany et al. (2018) — Chest X-Ray Dataset
