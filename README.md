# Rice Image Classification using CNN

## Phase 1: Data Understanding & CNN Modeling

## Project Overview

This project focuses on building a Convolutional Neural Network (CNN) model from scratch to classify different varieties of rice grains using image data.

The objective is to understand image data preprocessing, augmentation techniques, CNN architecture design, model training, and performance evaluation.

---

## Dataset

**Dataset Name:** Rice Image Dataset

The dataset contains images of 5 different rice varieties:

- Arborio
- Basmati
- Ipsala
- Jasmine
- Karacadag

### Dataset Details

- Total Images: 75,000
- Number of Classes: 5
- Images per Class: 15,000
- Task Type: Multi-Class Image Classification

---

## Problem Statement

Manual identification of rice varieties can be time-consuming and prone to errors.

The goal of this project is to develop a CNN-based deep learning model that automatically classifies rice grain images into their correct categories.

### Expected Output

Given a rice grain image, the model predicts one of the following classes:

Arborio | Basmati | Ipsala | Jasmine | Karacadag

---

# Project Workflow

## 1. Dataset Analysis

Performed exploratory analysis:

- Checked number of classes
- Counted images per class
- Verified image dimensions
- Checked class distribution
- Visualized sample images

---

## 2. Data Preprocessing

Preprocessing techniques used:

- Image resizing (224 × 224)
- Pixel normalization
- Train-validation split

---

## 3. Data Augmentation

Applied augmentation techniques:

- Random Rotation
- Horizontal Flipping
- Zoom
- Width/Height Shift
- Contrast Adjustment

### Why Augmentation?

Data augmentation increases data variety and helps reduce overfitting by improving model generalization.

---

# CNN Model Architecture

A custom CNN model was developed from scratch.

Architecture:

Input Image (224×224×3)

↓

Convolution Layer + ReLU

↓

Max Pooling

↓

Convolution Layer + ReLU

↓

Max Pooling

↓

Convolution Layer + ReLU

↓

Max Pooling

↓

Flatten

↓

Dense Layer

↓

Dropout

↓

Softmax Output Layer


---

## Model Training

Configuration:

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Evaluation Metric: Accuracy
- Epochs: 10

---

# Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Accuracy alone was not considered sufficient because it does not show class-wise performance.

---

# Results

The CNN model successfully learned rice image patterns.

Tracked:

- Training Accuracy
- Validation Accuracy
- Training Loss
- Validation Loss

Loss and accuracy curves were used to analyze overfitting and underfitting behavior.

---

# Experimentation

Multiple CNN variations were tested by modifying:

- Number of convolution layers
- Number of filters
- Dropout regularization
- Batch Normalization

Models were compared based on:

- Performance
- Generalization ability
- Overfitting behavior

---

# Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

---

# Future Work

Phase 2:

Transfer Learning implementation using:

- MobileNetV2
- ResNet
- EfficientNet
- VGG

Comparison between custom CNN and pretrained models.

---

# Author

Shivaji

Deep Learning - Image Classification Project
