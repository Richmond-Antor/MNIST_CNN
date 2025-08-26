# ✍️ CNN Handwriting Recognition

A **Convolutional Neural Network (CNN)** model to recognize handwritten digits from the **MNIST dataset**.  
This project demonstrates deep learning techniques for **image classification** with a well-structured CNN architecture and evaluation on test data.

---

## 🚀 Project Overview
Handwriting recognition is a classic problem in **machine learning** and **computer vision**.  
This project uses a **CNN** to automatically extract features from handwritten digit images and classify them (0–9) with **high accuracy**.

### 🔑 Key Features:
- Preprocessing of the MNIST dataset  
- CNN architecture with convolutional and pooling layers  
- Training and validation performance tracking  
- Model evaluation on test dataset  

---

## 🖼 Dataset
The model uses the **MNIST dataset**:

- **70,000** grayscale images of handwritten digits (0–9)  
- **Image size:** 28×28 pixels  
- **Training set:** 60,000 images  
- **Test set:** 10,000 images  

---

## 🏗 CNN Architecture
| Layer (Type)       | Output Shape         | Param # |
|---------------------|----------------------|---------|
| Conv2D (32 filters, 3×3, ReLU) | (None, 26, 26, 32) | 320     |
| MaxPooling2D (2×2) | (None, 13, 13, 32)   | 0       |
| Conv2D (64 filters, 3×3, ReLU) | (None, 11, 11, 64) | 18,496  |
| MaxPooling2D (2×2) | (None, 5, 5, 64)     | 0       |
| Flatten             | (None, 1600)         | 0       |
| Dense (128, ReLU)   | (None, 128)          | 204,928 |
| Dense (10, Softmax) | (None, 10)           | 1,290   |

**Total parameters:** 225,034 (~857 KB)  
**Trainable parameters:** 225,034  
**Non-trainable parameters:** 0  

---

## 📈 Training
- **Loss function:** Sparse Categorical Crossentropy  
- **Optimizer:** Adam  
- **Metric:** Accuracy  
- **Epochs:** 8 (adjustable)  
- **Batch size:** 50  

---

## 🧪 Model Evaluation
After training, the model was evaluated on the **test dataset** with the following results:

| Metric       | Value    |
|--------------|----------|
| Test Loss    | ~0.0350  |
| Test Accuracy| ~98.7%   |

⚡ The CNN achieved **~98.7% accuracy**, showing excellent performance in classifying handwritten digits.  

---

## ⚙️ Requirements
Install dependencies with:

```bash
pip install tensorflow numpy matplotlib pillow
