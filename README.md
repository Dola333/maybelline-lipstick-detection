# maybelline-lipstick-detection
# Maybelline Lipstick Detection (YOLO11)

Object detection model that detects Maybelline lipstick products in photos.

## Overview
- Dataset: 48 self-collected photos, labeled in Roboflow (4 classes)
- Model: YOLO11n (Ultralytics), trained in Google Colab (T4 GPU), 80 epochs
- Results: mAP50 about 0.51 on a small validation set

## Results
![results](results.png)
![confusion matrix](confusion_matrix.png)
![prediction](prediction.jpg)

## What I learned
- Small datasets give noisy metrics
- Class imbalance made lipgloss and teddy tint hard to detect
- Next step: add more photos per class and retrain

## How to run
Open the notebook in Google Colab, add your Roboflow API key to Colab Secrets, and run all cells.
