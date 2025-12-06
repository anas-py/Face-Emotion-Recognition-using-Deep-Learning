# Face Emotion Recognition Using Deep Learning

An Academic Project  
Department of Computer Science  
Jamia Millia Islamia (Central University), New Delhi, India  

---

## Project Details

- Student Name: Mohd Anas  
- Department: Computer Science  
- Program: M.Sc. Artificial Intelligence & Machine Learning  
- Supervisor: Prof. Jahiruddin  
- University: Jamia Millia Islamia (Central University), New Delhi  

---

## Abstract

This project presents a deep learning–based facial emotion recognition system using Convolutional Neural Networks (CNN) and EfficientNet transfer learning. The system identifies seven basic human emotions: Angry, Disgust, Fear, Happy, Sad, Surprise, and Neutral.

The project also includes a fully functional Streamlit application that supports emotion recognition from images, videos, and webcam in real time. The workflow covers dataset preprocessing, model training, evaluation, and deployment.

---

## Objectives

1. Study facial emotion recognition techniques.
2. Preprocess dataset using face detection and normalization.
3. Train CNN and transfer learning models.
4. Evaluate performance with accuracy and confusion matrices.
5. Develop a Streamlit web application for real-time emotion detection.

---

## System Overview

The system consists of:

- Data preprocessing (face detection, resizing, normalization)
- CNN model training
- EfficientNet transfer learning
- Streamlit-based emotion recognition application

---

## Dataset Description

Seven emotion classes used:

- Angry  
- Disgust  
- Fear  
- Happy  
- Sad  
- Surprise  
- Neutral  

Dataset folders:

- original_images/ — Raw images  
- preprocessed_images/ — Face-cropped, cleaned images  
- no_face_images.csv — Images without face detection  

---

## Methodology

### Data Preprocessing
- Face detection using Haar Cascade  
- Resize to 48×48  
- Convert to grayscale  
- Normalize image pixel values  

### Models Trained
- cnn_custom_first_model.keras  
- cnn_custom_second_model.keras  
- cnn_custom_third_model.keras  
- best_emotion_model.keras  
- Transfer_learning_efficientnet_model.keras  

### CNN Architecture Overview
- Convolution → ReLU  
- MaxPooling  
- Dropout  
- Dense layers  
- Softmax (7 emotion classes)  

---

## Streamlit Application

The Streamlit app contains three modes:

### Image Mode  
Upload image → detect face → predict emotion.

### Video Mode  
Upload video → frame-by-frame prediction → output annotated video.

### Webcam Mode  
Real-time emotion recognition using streamlit-webrtc.

---

## Project Structure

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

## Results and Discussion

- CNN models performed effectively.
- EfficientNet transfer learning achieved the highest accuracy.
- Model performance evaluated using confusion matrix and accuracy curves.
- Detailed results available in the PDF reports.

---

## Conclusion

The project successfully demonstrates deep learning–based facial emotion recognition and its deployment through a Streamlit interface. This system is relevant for applications in security, human–computer interaction, smart systems, and emotion-aware technology.

---

## Future Scope

1. Use Vision Transformers (ViT).  
2. Build multimodal systems combining voice + face.  
3. Deploy app on cloud platforms.  
4. Convert model for mobile devices using TensorFlow Lite.  
5. Improve robustness against lighting and pose variation.

---

## Installation and Usage

### 1. Clone the Repository
```bash
git clone https://github.com/anas-py/Face-Emotion-Recognition-using-Deep-Learning
cd Face-Emotion-Recognition-using-Deep-Learning

2. Install Dependencies
pip install -r requirements.txt

3. Run Streamlit App
streamlit run app.py

References

Goodfellow, Bengio & Courville — Deep Learning (MIT Press)

TensorFlow Documentation — https://tensorflow.org

OpenCV Documentation — https://opencv.org

Streamlit Documentation — https://docs.streamlit.io

EfficientNet Paper — Tan & Le (ICML 2019)
