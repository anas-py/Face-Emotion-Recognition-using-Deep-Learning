# Face Emotion Recognition Using Deep Learning

An Academic Project  
Department of Computer Science  
Jamia Millia Islamia (Central University), New Delhi, India  

---

## 📌 Project Details

- **Student Name:** Mohd Anas  
- **Department:** Computer Science  
- **Program:** M.Sc. AI & Machine Learning  
- **Supervisor:** Prof. Jahiruddin  
- **University:** Jamia Millia Islamia (Central University), New Delhi  

---

## 🧾 Abstract

This project implements a deep learning–based facial emotion recognition system using Convolutional Neural Networks (CNN) and EfficientNet (transfer learning).  
The model identifies **seven human emotions**:

- Angry  
- Disgust  
- Fear  
- Happy  
- Sad  
- Surprise  
- Neutral  

A **Streamlit Web Application** is developed to perform real-time emotion recognition from:

- Uploaded Images  
- Uploaded Videos  
- Live Webcam Stream  

---

## 🎯 Objectives

1. Understand facial emotion recognition and its applications.  
2. Preprocess facial images using Haar Cascade and normalization.  
3. Develop CNN and EfficientNet models for emotion recognition.  
4. Evaluate models using accuracy metrics and confusion matrices.  
5. Deploy a Streamlit app for real-time inference.  

---

## 🏗️ System Overview

The complete pipeline includes:

- Data preprocessing (face detection, cropping, resizing, normalization)  
- CNN + EfficientNet model training  
- Model evaluation  
- Real-time deployment using Streamlit  

---

## 📂 Dataset Description

Dataset emotions include:

- Angry, Disgust, Fear, Happy, Sad, Surprise, Neutral  

Project dataset folders:

- `original_images/`  
- `preprocessed_images/`  
- `no_face_images.csv` (images with no detected face)  

---

## ⚙️ Methodology

### **1. Data Preprocessing**
- Haar Cascade face detection  
- Grayscale conversion  
- Resize to 48×48 pixels  
- Normalize pixel range [0, 1]  

### **2. Models Trained**
- `cnn_custom_first_model.keras`  
- `cnn_custom_second_model.keras`  
- `cnn_custom_third_model.keras`  
- `best_emotion_model.keras`  
- `Transfer_learning_efficientnet_model.keras`  

### **3. CNN Architecture**
- Convolution + ReLU  
- MaxPooling  
- Dropout  
- Dense Layers  
- Softmax (7 classes)  

EfficientNet performed best.

---

## 🖥️ Streamlit Application

The Streamlit app (`app.py`) includes:

### **Image Mode**  
Upload an image → Detect face → Predict emotion → Show annotated output  

### **Video Mode**  
Upload a video → Frame-by-frame detection → Download annotated output video  

### **Webcam Mode**  
Live emotion detection using `streamlit-webrtc`  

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

## 📊 Results and Discussion

- CNN models performed well for basic emotion classification.  
- EfficientNet transfer learning provided the highest accuracy.  
- Confusion matrix and accuracy plots confirm robust and stable learning.  

Complete evaluation is available in the following files:

- **result.pdf**  
- **Face Emotion Recognition Using Deep Learning.pdf**  

---

## 📥 Installation and Usage

### **1. Clone the Repository**
```bash
git clone https://github.com/anas-py/Face-Emotion-Recognition-using-Deep-Learning
cd Face-Emotion-Recognition-using-Deep-Learning
### **2. Install Dependencies
```bash
pip install -r requirements.txt
### **3. Run the Streamlit App
```bash
streamlit run app.py
## ✔️ Conclusion

This project demonstrates the successful implementation of deep learning models for facial emotion recognition and their real-time deployment using Streamlit.  
It has potential applications in:

- Human–computer interaction  
- Educational technologies  
- Behavior and sentiment analysis  
- Intelligent surveillance systems  

---

## 🚀 Future Scope

- Implementation of **Vision Transformers (ViT)**  
- Development of **multimodal systems** (face + voice)  
- Deployment on **cloud platforms** (AWS, GCP, Streamlit Cloud)  
- Mobile optimization using **TensorFlow Lite**  
- Improved accuracy under varying lighting and pose conditions  

---

## 📚 References

- Goodfellow, Bengio & Courville — *Deep Learning*, MIT Press  
- TensorFlow Documentation — https://tensorflow.org  
- OpenCV Documentation — https://opencv.org  
- Streamlit Documentation — https://docs.streamlit.io  
- Tan & Le — *EfficientNet: Rethinking Model Scaling for Convolutional Neural Networks*, ICML 2019

