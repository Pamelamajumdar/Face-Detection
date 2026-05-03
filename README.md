# Face Detection & Recognition System using CNN and OpenCV

##  Project Overview
This project is a **real-time face detection and recognition system** built using OpenCV and a custom Convolutional Neural Network (LeNet-style) implemented with Keras (TensorFlow backend).

The system detects human faces from a live video stream using a **Haar Cascade Classifier**, preprocesses the detected faces, and recognizes the person using a trained CNN model.

---

##  Key Features
- Real-time face detection from live camera feed  
- Face detection using **Haar Cascade Classifier (OpenCV)**  
- Image preprocessing: grayscale conversion, resizing, histogram equalization  
- Custom CNN for **multi-person face recognition**  
- Live face recognition with **name display**

---

##  Tech Stack
- **Programming Language:** Python  
- **Computer Vision:** OpenCV  
- **Deep Learning:** Keras (TensorFlow backend)  
- **Numerical Computing:** NumPy  

---

##  Project Workflow

### 1️ Face Data Collection
- Capture face images from a live camera  
- Detect faces using Haar Cascade  
- Store face images for each person  

### 2️ Data Preprocessing & Consolidation
- Resize images to fixed dimensions  
- Convert images to grayscale  
- Apply histogram equalization  
- Convert images and labels into NumPy arrays  

### 3️ Model Training
- Train a custom LeNet-style CNN  
- Perform multi-class face classification  
- Save the trained model  

### 4️ Real-Time Recognition
- Detect faces from live video  
- Predict identity using trained CNN  
- Display predicted name on screen  

---
##  Important Notes
- The dataset and trained model file (`.h5`) are **not included** in this repository due to privacy and size constraints.  
- Users need to **collect their own face data** and train the model locally.

##  Author
**Pamela Majumdar**  
B.Tech in Computer Science and Engineering  
Dr. B. C. Roy Engineering College
