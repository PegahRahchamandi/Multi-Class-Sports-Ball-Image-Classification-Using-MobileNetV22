# Multi-Class Sports Ball Image Classification Using MobileNetV2

Overview

This project implements a multi-class image classification model to identify 15 different types of sports balls using Deep Learning and Transfer Learning.

The model is built using TensorFlow and Keras, with MobileNetV2 as the pre-trained feature extraction backbone. Data augmentation techniques are applied to improve model generalization.

Project Objectives

- Classify images into 15 sports ball categories.
- Apply Transfer Learning using MobileNetV2.
- Evaluate model performance on test and external datasets.
- Analyze classification errors and model generalization.

Supported Classes

The model classifies the following 15 categories:

1. American Football
2. Baseball
3. Basketball
4. Billiard Ball
5. Bowling Ball
6. Cricket Ball
7. Football
8. Golf Ball
9. Hockey Ball
10. Hockey Puck
11. Rugby Ball
12. Shuttlecock
13. Table Tennis Ball
14. Tennis Ball
15. Volleyball

Technologies & Libraries

- Python
- TensorFlow
- Keras
- MobileNetV2
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn

Methodology

The project follows these steps:

1. Dataset Exploration and Visualization
2. Training, Validation, and Test Data Preparation
3. Image Resizing to 224 × 224
4. Data Augmentation (Random Flip, Rotation, Zoom, and Contrast)
5. Transfer Learning using Pre-trained MobileNetV2
6. Model Training and Validation
7. Performance Evaluation
8. Confusion Matrix and Classification Error Analysis
9. External Dataset Evaluation

Model Configuration

| Parameter | Value |
|---|---|
| Architecture | MobileNetV2 |
| Input Size | 224 × 224 |
| Batch Size | 32 |
| Epochs | 15 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Dropout | 0.2 |
| Number of Classes | 15 |

Results

The model achieved the following results:

| Evaluation Metric | Accuracy |
|---|---:|
| Training Accuracy | 87.62% |
| Validation Accuracy | 82.80% |
| Test Accuracy | 82.18% |
| External Test Accuracy | 71.11% |

The model was evaluated on 1,841 test images and an additional external dataset containing 45 images.

Classification reports, confusion matrices, training curves, and misclassified image examples were generated to analyze model performance.

Project Structure

```text
sports-ball-classification-mobilenetv2/
│
├── Multi-Class-Sports-Ball-Image-Classification-Using-MobileNetV2.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── train/
├── test/
├── External_dataset/
│
└── mobilenet_v2_weights_tf_dim_ordering_tf_kernels_1.0_224_no_top.h5
```

Note: Dataset folders and pre-trained weights are required to reproduce the results. Large datasets and model weights are not included in this repository.

Future Improvements

- Fine-tuning the MobileNetV2 backbone.
- Increasing the size and diversity of the external test dataset.
- Improving generalization on unseen images.
- Exploring alternative CNN architectures.
- Optimizing model performance and inference speed.

Author

Biomedical Engineering Graduate | AI & Computer Vision Enthusiast
