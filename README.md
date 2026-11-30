# License Plate Detection AI Assistant

## Project Overview

This project presents a computer vision prototype and an interactive AI assistant developed for the ITAI 2377 Data Science Artificial Intelligence course.

The system combines data preprocessing, feature engineering, statistical analysis, YOLOv8n, and a rule-based assistant using Gradio.

## Project Objectives

- Improve dataset quality through data preprocessing.
- Reduce the risk of data leakage.
- Extract domain-specific numerical features.
- Evaluate a computer vision model.
- Develop an interactive AI assistant.
- Apply responsible AI principles.

## Technologies Used

- Python
- Google Colab
- YOLOv8n
- OpenCV
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Gradio
- ImageHash
- Principal Component Analysis (PCA)

## Dataset

The project uses a public license plate dataset available on Kaggle.

| Metric | Value |
|---|---:|
| Original images | 1,695 |
| Exact duplicates removed | 45 |
| Clean images | 1,650 |
| Data retention | 97.35% |
| Training images | 1,321 |
| Validation images | 164 |
| Testing images | 165 |

Dataset source: https://www.kaggle.com/datasets/ronakgohil/license-plate-dataset

## Feature Engineering

Four numerical features were implemented:

- Plate Area Ratio
- Brightness Score
- Image Sharpness
- Plate Aspect Ratio

PCA was used to analyze statistical feature contributions.

| Feature | PC1 Contribution |
|---|---:|
| Plate Aspect Ratio | 41.22% |
| Image Sharpness | 40.79% |
| Plate Area Ratio | 16.81% |
| Brightness Score | 1.17% |

These values represent statistical contributions to the first principal component, not predictive feature importance.

## Model Performance

The YOLOv8n model was trained using a maximum of 30 epochs.

| Metric | Target | Final Result |
|---|---:|---:|
| Precision | 80% | 99.38% |
| Recall | N/A | 99.39% |
| mAP50 | 70% | 99.95% |
| mAP50-95 | N/A | 85.09% |
| Inference Latency | ≤ 100 ms | 7.87 ms |

All three original performance targets were achieved.

These results are specific to the project's test dataset and do not guarantee equivalent real-world performance.

## Interactive AI Assistant

The Gradio interface provides interactive access to:

- Model performance
- Dataset quality
- Engineered features
- Feature statistics
- PCA contributions
- System limitations
- Responsible AI information

## Responsible AI

This project was developed for educational purposes.

The system does not perform character recognition, vehicle tracking, or personal identification.

Additional privacy and ethical evaluations would be necessary before any real-world deployment.

## Limitations and Future Work

- External dataset evaluation.
- Predictive feature importance analysis.
- Performance evaluation across feature categories.
- Improved natural language capabilities.
- End-to-end latency evaluation.

## Academic Information

**Course:** ITAI 2377 - Data Science Artificial Intelligence

**Institution:** Houston City College

**Project Type:** Individual Final Project

**Year:** 2026

