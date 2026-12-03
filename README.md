
# PneumoniaMNIST: Chest X-Ray Classification

## Project Overview
This project uses a Convolutional Neural Network (CNN) to classify chest X-ray images as either normal or pneumonia using the PneumoniaMNIST dataset from MedMNIST.

## Dataset
The dataset contains 5,856 grayscale chest X-ray images divided into three official subsets:

- Training: 4,708 images
- Validation: 524 images
- Testing: 624 images

## Methodology
- Framework: PyTorch
- Model: Convolutional Neural Network (CNN)
- Hardware: Google Colab T4 GPU
- Optimizer: Adam
- Loss Function: Binary Cross-Entropy with Logits
- Training Epochs: 10

## Test Results

| Metric | Score |
|---|---:|
| Accuracy | 83.81% |
| Precision | 79.67% |
| Recall | 99.49% |
| F1-score | 88.48% |

## Model Architecture
The CNN uses three convolutional blocks with ReLU activation and max pooling, followed by fully connected layers and dropout.

## Repository Contents
- `RBIF_125_Assignment5.ipynb`: Completed Google Colab notebook.
- `README.md`: Project documentation.
