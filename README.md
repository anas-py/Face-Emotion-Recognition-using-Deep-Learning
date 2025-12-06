# Face Emotion Recognition Using Deep Learning

An Academic Project  
Department of Computer Science  
Jamia Millia Islamia (Central University), New Delhi, India  

---

## 📌 Project Details

- **Student Name:** Mohd Anas  
- **Department:** Computer Science  
- **Program:** M.Sc. Artificial Intelligence & Machine Learning  
- **Supervisor:** Prof. Jahiruddin  
- **University:** Jamia Millia Islamia, New Delhi  

---

## 🧾 Abstract

This project implements a deep learning–based facial emotion recognition system using Convolutional Neural Networks (CNN) and EfficientNet transfer learning.  
The model classifies seven primary human emotions: **Angry, Disgust, Fear, Happy, Sad, Surprise, Neutral**.

A Streamlit web application enables real-time emotion detection on images, uploaded videos, and webcam input.  
The project includes **data preprocessing, model training, evaluation, and deployment**.

---

## 🎯 Objectives

1. Study facial emotion recognition and its applications.  
2. Preprocess facial images using Haar Cascade detection.  
3. Develop CNN and EfficientNet models for classification.  
4. Evaluate accuracy and confusion matrices.  
5. Deploy a real-time Streamlit web application.  

---

## 🏗️ System Overview

The system consists of:

- Data preprocessing  
- CNN + EfficientNet model development  
- Model evaluation  
- Streamlit application deployment  

**Workflow:**  
`Raw Images → Preprocessing → Model Training → Evaluation → Streamlit Deployment`

---

## 📂 Dataset Description

The dataset contains seven emotion classes:

- Angry  
- Disgust  
- Fear  
- Happy  
- Sad  
- Surprise  
- Neutral  

Folders used:

- **original_images/** — Raw dataset  
- **preprocessed_images/** — Cropped + cleaned images  
- **no_face_images.csv** — Images where face detection failed  

---

## ⚙️ Methodology

### **1. Data Preprocessing**
- Haar Cascade face detection  
- Grayscale conversion  
- Resize to 48×48  
- Normalize pixel values  

### **2. Models Trained**
- `cnn_custom_first_model.keras`  
- `cnn_custom_second_model.keras`  
- `cnn_custom_third_model.keras`  
- `best_emotion_model.keras`  
- `Transfer_learning_efficientnet_model.keras`  

### **3. CNN Architecture Overview**
- Convolution layers with ReLU  
- MaxPooling  
- Dropout  
- Fully connected dense layers  
- Softmax classifier (7 classes)  

**EfficientNet** achieved the best accuracy.

---

## 🖥️ Streamlit Application

### **Image Mode**
Upload an image → Detect face → Predict emotion → Show annotated output.

### **Video Mode**
Upload video → Frame-by-frame prediction → Export processed output.

### **Webcam Mode**
Real-time detection using **streamlit-webrtc**.

---

## 📁 Project Structure

```text
Face-Emotion-Recognition-using-Deep-Learning/
│
├── app.py
├── model_testing.ipynb
├── best_emotion_model.keras
├── cnn_custom_first_model.keras
├── cnn_custom_second_model.keras
├── cnn_custom_third_model.keras
├── Transfer_learning_efficientnet_model.keras
│
├── original_images/
├── preprocessed_images/
├── no_face_images.csv
│
├── result.pdf
├── Streamlit.pdf
├── Face Emotion Recognition Using Deep Learning.pdf
│
├── requirements.txt
└── README.md

---

## 📊 Results and Discussion

```text

CNN models performed effectively for facial emotion classification.

EfficientNet transfer learning achieved the highest accuracy.

Accuracy/loss graphs and confusion matrices confirm stable model learning.

Full evaluation provided in:

result.pdf

Face Emotion Recognition Using Deep Learning.pdf

---

## 📥 Installation and Usage

```text

1. Clone the Repository
bash
Copy code
git clone https://github.com/anas-py/Face-Emotion-Recognition-using-Deep-Learning
cd Face-Emotion-Recognition-using-Deep-Learning
2. Install Dependencies
bash
Copy code
pip install -r requirements.txt
3. Run the Streamlit App
bash
Copy code
streamlit run app.py

---

## ✔️ Conclusion

```text

This project demonstrates the successful implementation of deep learning models for facial emotion recognition and real-time deployment with Streamlit.

The system has applications in:

Human–computer interaction

Educational technologies

Behavior and sentiment analysis

Intelligent surveillance systems

---

## 🚀 Future Scope

```text

Implement Vision Transformers (ViT)

Build multimodal systems (face + voice)

Deploy on cloud (AWS, GCP, Streamlit Cloud)

Mobile optimization using TensorFlow Lite

Improve accuracy under different lighting and pose variations

---

## 📚 References

```text

Goodfellow, Bengio & Courville — Deep Learning, MIT Press

TensorFlow — https://tensorflow.org

OpenCV — https://opencv.org

Streamlit — https://docs.streamlit.io

Tan & Le — EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks, ICML 2019
