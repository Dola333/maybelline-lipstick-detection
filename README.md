# maybelline-lipstick-detection
# Maybelline Lipstick Detection (YOLO11)

Object detection model that detects Maybelline lipstick products in photos.

## Overview
- Dataset: 48 self-collected photos, labeled in Roboflow (4 classes)
- Model: YOLO11n (Ultralytics), trained in Google Colab (T4 GPU), 80 epochs
- Results: mAP50 about 0.51 on a small validation set

## Results
![results](/content/runs/detect/train/results.png)
![confusion matrix](/content/runs/detect/train/confusion_matrix.png)
![prediction](/content/runs/detect/predict/test1.jpg)

## What I learned
- Small datasets give noisy metrics
- Class imbalance made lipgloss and teddy tint hard to detect
- Next step: add more photos per class and retrain

## The Steps I followed-

1)Collected data: took about 48 photos of Maybelline products.
2)Roboflow project: created an Object Detection project and annotated every product with bounding boxes (4 classes).
3)Dataset and version: added the annotated images to the dataset, with a train/valid/test split.
4)Preprocessing and augmentation: Auto-Orient, resize to 640x640, then flip, ±15° rotation, blur and brightness. Roboflow created a version with 3x more training images.
5)Export: downloaded the dataset as a zip in YOLOv11 format.
6)Colab setup: created a notebook and turned on the T4 GPU in the runtime.
7)Training: installed ultralytics, unzipped the dataset, fixed data.yaml, loaded the pretrained YOLO11n model, and trained for 80 epochs (batch 8, image size 640).
8)Testing: evaluated with the results plot and confusion matrix, then ran the model on a new image, and it detected the lipsticks.
