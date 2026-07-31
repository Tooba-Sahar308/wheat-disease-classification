# 🌾 Wheat Disease Classification Using Deep Learning

## 📌 Project Overview

This project focuses on developing an AI/ML-based system for automated wheat disease classification using Deep Learning and Computer Vision.

The objective is to classify wheat leaf images into 14 different classes using a ResNet50 convolutional neural network with Transfer Learning.

The project explores how Deep Learning can be applied to agricultural image classification and automated disease detection.

---

## 🎯 Objectives

The main objectives of this project are:

- To develop a Deep Learning model for wheat disease classification.
- To classify wheat leaf images into 14 different disease and health categories.
- To apply image preprocessing and data augmentation techniques.
- To use Transfer Learning with the ResNet50 architecture.
- To evaluate model performance using multiple classification metrics.
- To analyze classification errors using a Confusion Matrix.
- To investigate challenging disease classes and potential model improvements.

---

## 📂 Dataset

The dataset contains 14 wheat disease and health classes.

The classes included in the project are:

1. Aphid
2. Black Rust
3. Blast
4. Brown Rust
5. Common Root Rot
6. Fusarium Head Blight
7. Healthy
8. Leaf Blight
9. Mildew
10. Mite
11. Septoria
12. Smut
13. Tan Spot
14. Yellow Rust

The dataset was prepared and balanced before model training.

Each class contains approximately 1,000 images after preprocessing and data preparation.

The dataset was divided into:

- Training Set: 70%
- Validation Set: 15%
- Testing Set: 15%

The test set contains 2,100 images in total, with 150 images per class.

> Note: The complete image dataset is not included in this repository due to its large size.

---

## 🛠️ Data Preprocessing

The following preprocessing and augmentation techniques were applied:

- Image resizing to 224 × 224 pixels
- Rotation
- Width and height shifting
- Zooming
- Shearing
- Horizontal flipping
- Brightness adjustment
- Image filling using nearest-neighbor mode

Data augmentation was applied to improve model generalization and increase variation in the training data.

---

## 🧠 Model Architecture

### ResNet50 with Transfer Learning

The project uses the ResNet50 architecture as the main Deep Learning model.

ResNet50 is a Convolutional Neural Network (CNN) architecture that uses residual connections to enable the training of deep neural networks.

The model was initialized using ImageNet pretrained weights and adapted for the 14-class wheat disease classification task.

### Model Configuration

| Parameter | Value |
|---|---|
| Model | ResNet50 |
| Learning Approach | Transfer Learning |
| Input Image Size | 224 × 224 × 3 |
| Number of Classes | 14 |
| Framework | TensorFlow / Keras |
| Hardware | NVIDIA Tesla T4 GPU |
| Environment | Google Colab |

---

## 📊 Model Training

The model was trained using the training dataset and evaluated using a separate validation dataset.

Training performance was monitored using:

- Training Accuracy
- Training Loss
- Validation Accuracy
- Validation Loss

Early stopping and model checkpointing were used to help prevent overfitting and retain the best-performing model weights.

---

## 📈 Results

The initial ResNet50 baseline achieved the following result on the unseen test dataset:

### Test Performance

**Test Accuracy: 84.86%**

**Test Loss: 0.5526**

The model was evaluated on 2,100 test images across 14 classes.

### Classification Metrics

The model was evaluated using:

- Precision
- Recall
- F1-score
- Support
- Overall Accuracy

The classification report showed that several classes achieved strong performance.

The best-performing classes included:

- Fusarium Head Blight — F1-score: 94%
- Yellow Rust — F1-score: 94%
- Smut — F1-score: 92%
- Healthy — F1-score: 91%
- Blast — F1-score: 90%

The more challenging classes were:

- Leaf Blight — F1-score: 65%
- Tan Spot — F1-score: 69%

---

## 🔍 Error Analysis

A Confusion Matrix was used to analyze the classification errors and identify which disease classes were frequently confused with each other.

The major confusion patterns included:

- Leaf Blight ↔ Septoria
- Leaf Blight ↔ Tan Spot
- Leaf Blight ↔ Mildew
- Tan Spot ↔ Mildew
- Black Rust → Brown Rust
- Mite ↔ Aphid

These results indicate that some visually similar disease classes are more difficult for the model to distinguish.

