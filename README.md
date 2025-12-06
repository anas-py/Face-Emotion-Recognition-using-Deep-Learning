📘 Face Emotion Recognition Using Deep Learning
An Academic Project Report

Department of Computer Science
Jamia Millia Islamia (Central University)
New Delhi, India

Submitted By

Mohd Anas
M.Sc. AI & ML
Department of Computer Science

Supervised By

Prof. Jahiruddin
Department of Computer Science
Jamia Millia Islamia

🔗 GitHub Repository

📎 https://github.com/anas-py/Face-Emotion-Recognition-using-Deep-Learning

📝 Abstract

Face emotion recognition is a rapidly growing AI application with significant impact in domains such as human–computer interaction, security, healthcare monitoring, and intelligent systems. This project implements a deep learning–based model using Convolutional Neural Networks (CNN) for identifying human facial emotions from images and videos. The system is further integrated into a Streamlit web application, enabling real-time emotion recognition through images, uploaded videos, and webcam input.

The model achieves robust performance across seven primary human emotions—Angry, Disgust, Fear, Happy, Sad, Surprise, and Neutral—using both custom CNN architectures and transfer learning approaches. The project demonstrates the entire pipeline from data preprocessing to model inference and deployment.

🎯 Objectives

To study and analyze facial emotion datasets and build a preprocessing pipeline.

To develop deep learning models (CNN and transfer learning) for emotion classification.

To evaluate model performance using accuracy, confusion matrix, and visual metrics.

To build a Streamlit-based interface for real-time emotion recognition.

To demonstrate the practical use of AI in human–computer interaction.

🗂️ Table of Contents

Abstract

Introduction

System Architecture

Dataset Description

Methodology

Model Development

Streamlit Application

Results & Discussion

Conclusion

Installation & Usage

Future Scope

References

📖 1. Introduction

Facial expressions form a fundamental component of non-verbal communication. Automatic recognition of emotional states enables intelligent systems to behave more interactively and responsively. With advancements in deep learning, CNNs have become highly effective for extracting spatial features from facial images.

This project explores a complete end-to-end solution for facial emotion recognition involving dataset analysis, preprocessing, model training, evaluation, and real-time deployment through a web interface.

🏛️ 2. System Architecture
Raw Images → Preprocessing → CNN / Transfer Learning Model 
→ Emotion Prediction → Streamlit Deployment


Components:

Haar Cascade → Face detection

Preprocessing → Resize, grayscale, normalization

CNN Models → Trained from scratch

EfficientNet → Transfer learning model

Streamlit App → Image, Video, and Webcam detection

🧪 3. Dataset Description

The project uses a facial expression dataset categorized into:

Angry

Disgust

Fear

Happy

Sad

Surprise

Neutral

Dataset preparation includes:

Removal of invalid images

Detection of images with no faces (no_face_images.csv)

Storage of cleaned images in:

original_images/

preprocessed_images/

🔧 4. Methodology
4.1 Data Preprocessing

Convert to grayscale

Resize to (48×48)

Normalize pixel values

Apply face detection

Augment images (optional)

4.2 Model Development

Models implemented:

Custom CNN Model 1

Custom CNN Model 2

Custom CNN Model 3

Best Emotion Model (.keras)

EfficientNet Transfer Learning Model

Each model consists of:

Convolution layers

MaxPooling layers

Dropout

Fully connected dense layers

Softmax classification

💻 5. Streamlit Application

The Streamlit interface (app.py) provides three modes:

✔️ Image-Based Emotion Recognition

Upload an image → face detection → prediction → labeled output.

✔️ Video-Based Emotion Recognition

Upload a video → frame-wise analysis → processed downloadable video.

✔️ Webcam Live Detection

Real-time face emotion recognition using streamlit-webrtc.

📊 6. Results & Discussion

Evaluation included:

Training & validation accuracy curves

Loss curves

Confusion matrix

Class-wise performance metrics

Comparison between CNN and EfficientNet models

The EfficientNet model performed best due to strong feature extraction capabilities.

Detailed results are documented in:

result.pdf

Face Emotion Recognition Using Deep Learning.pdf

🏁 7. Conclusion

This project successfully demonstrates the implementation of deep learning techniques to classify human facial emotions. The integrated Streamlit application highlights the real-world usability of AI systems for emotion analysis. The project lays groundwork for advanced applications such as sentiment-aware chatbots, behavior analysis, and intelligent surveillance.

🚀 8. Future Scope

Implement facial landmarks for improved accuracy

Use 3D CNNs or Vision Transformers (ViT)

Build multimodal systems combining voice + facial emotions

Deploy the application using cloud platforms

Develop mobile-supported real-time emotion recognition

💾 9. Installation & Usage
Clone the Repository
git clone https://github.com/anas-py/Face-Emotion-Recognition-using-Deep-Learning
cd Face-Emotion-Recognition-using-Deep-Learning

Install Dependencies
pip install -r requirements.txt

Run Streamlit App
streamlit run app.py

📚 References

Goodfellow, I., Bengio, Y., & Courville, A. Deep Learning. MIT Press.

OpenCV Documentation – https://opencv.org

TensorFlow Documentation – https://tensorflow.org

EfficientNet Paper – Tan & Le, 2019
