# GuardNet: Shoplifting Detection with LLM Summarizer

GuardNet is an end-to-end surveillance system that detects shoplifting using video classification, object and pose analysis, and LLM-based summarization. The system identifies suspicious actions, analyzes hand–item–pocket interactions, and generates concise incident summaries.

## Features
- Motion-guided clip extraction for behavior-rich sampling
- MobileNetV2 + BiLSTM classification with Multiple Instance Learning
- YOLOv8 + YOLOv8-Pose for object detection and pose estimation
- Rule-based event extraction (item pickup, concealment, entry/exit)
- LLM summarizer for interpretable incident reports

## Performance
- Accuracy: 92.19%
- Recall: 96.92%
- ROC-AUC: 96.48%
- Outperforms baseline CNN–LSTM by over 30%

## Dataset
Combined from:
- UCF Crime (shoplifting category)
- Shop Dataset (curated theft clips)
- MERL Shopping Dataset
- Public CCTV footage

## Pipeline Overview
1. Motion-based frame selection (K=3 clips, T=64 frames)
2. Video classification using MobileNetV2 and BiLSTM
3. Object and pose detection using YOLOv8
4. Rule-based event logging
5. LLM-based summarization of detected events

## Technologies Used
TensorFlow, PyTorch, YOLOv8, OpenCV, Albumentations, Mistral LLM

## Future Work
- Early-intent prediction
- Larger and more diverse datasets
- Real-time streaming deployment
- Model optimization for edge devices
