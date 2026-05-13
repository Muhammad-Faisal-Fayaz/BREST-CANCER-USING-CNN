 Breast Cancer IDC Classification using CNN
Binary classification of histopathological image patches into Benign (IDC-Negative) and Malignant (IDC-Positive) using a custom Convolutional Neural Network — trained on 277,524 patches, 89% test accuracy.
Overview
Breast cancer is the most frequently diagnosed malignancy among women globally. Histopathological examination is the gold standard for diagnosis, but manual analysis is time-consuming and subject to inter-observer variability. This project automates the detection of Invasive Ductal Carcinoma (IDC) — which accounts for ~80% of all diagnosed cases — using a lightweight custom CNN, achieving competitive accuracy without transfer learning.
Total image patches
277,524
Test accuracy
89%
Training epochs
5
AUC-ROC
~0.91

Dataset
Breast Histopathology Images from Kaggle (Cruz-Roa et al., 2014). Patches extracted from 162 whole-mount slide images scanned at 40× magnification.
Benign patches (71.6%)  198,738
Malignant patches (28.4%)  78,786
Input size (px)  128×128
Train/test split  80/20
Preprocessing: pixel normalization (÷255), resize 50→128px, augmentation on train only (rotation ±20°, zoom 0.2, horizontal flip).

Model architecture
Input 128×128×3 → Conv2D 32f ReLU → MaxPool 2×2 → Conv2D 64f ReLU → MaxPool 2×2 → Flatten + Dropout 0.5 → Dense 128 ReLU → Sigmoid output
