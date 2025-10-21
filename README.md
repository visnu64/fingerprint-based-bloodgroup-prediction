# Fingerprint-Based Blood Group Prediction System

This project presents a deep learning-based approach to predict human blood groups using fingerprint images. By leveraging convolutional neural networks (CNNs), the system identifies distinct fingerprint ridge patterns correlated with blood group classifications.

---

## 🧠 Project Overview
The goal of this research project is to design a **non-invasive**, **AI-powered** blood group prediction system.  
It uses fingerprint images as input and predicts one of the eight blood group categories:
**A+, A-, B+, B-, AB+, AB-, O+, and O-.**

The system is built using **TensorFlow/Keras**, with **Flask** for deployment as a web-based interface.

---

## 📂 Dataset
- Fingerprint images for all 8 major blood groups (A+, A-, B+, B-, AB+, AB-, O+, O-).  
- Dataset size: ~6,000–10,000 images (approx. 750–1,000 per class).  
- Collected using standardized biometric scanners under controlled conditions.  
- Each image is annotated with verified blood type information from traditional serological testing.

---

## ⚙️ Preprocessing Steps
1. **Image Resizing:** All images resized to 128×128 pixels using bicubic interpolation.  
2. **Normalization:** Pixel values normalized to a 0–1 range.  
3. **Data Augmentation:** Rotation, translation, scaling, brightness & contrast adjustments to enhance diversity.

---

## 🧩 Model Architecture
- **Input Layer:** 128×128×1 grayscale images  
- **Convolutional Blocks:**  
  - Conv1: 32 filters, 3×3 kernel, ReLU, BatchNorm  
  - Conv2: 64 filters, 3×3 kernel, ReLU, BatchNorm  
  - Conv3: 128 filters, 3×3 kernel, ReLU, BatchNorm  
- **Pooling:** MaxPooling (2×2) after each block  
- **Dense Layer:** 128–256 neurons with Dropout (0.3–0.5)  
- **Output Layer:** Softmax (8 classes)

---

## 🧮 Training Configuration
- **Optimizer:** Adam (lr=0.001)  
- **Loss Function:** Categorical Crossentropy  
- **Batch Size:** 32–64  
- **Epochs:** 25–50 (Early stopping enabled)  
- **Metrics:** Accuracy, Precision, Recall, F1-score  

Dataset split:  
- 70% Training  
- 15% Validation  
- 15% Testing  

Cross-validation (k=5 or k=10) used for robust performance evaluation.

---

## 📊 Results
- Achieved up to **92% accuracy** across all blood group classes.  
- Demonstrated strong potential for non-invasive, low-cost blood group screening.  

---

## 🌐 Deployment
The trained CNN model is deployed using **Flask**, providing a simple web interface where users can upload a fingerprint image to get a predicted blood group in real time.

---

🧰 Tools and Libraries

Programming Language: Python 3.7+

Deep Learning: TensorFlow, Keras

Image Processing: OpenCV

Data Analysis: NumPy, Pandas

Visualization: Matplotlib, Seaborn

Model Evaluation: Scikit-learn

Web Framework: Flask


