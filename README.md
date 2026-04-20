# Eye Gaze Tracking and Speech Pattern Classification System

##  Overview
This project is a real-time computer vision and deep learning system for eye gaze tracking and speech pattern classification. It analyzes facial landmarks to estimate gaze direction and combines it with a trained neural network model to classify speech behavior as *Scripted* or *Natural*.

The system includes an interactive GUI built with PyQt5 for real-time video processing, visualization, and analysis.

---

##  Features
- Real-time face and eye detection using dlib (68 facial landmarks)
- Eye gaze estimation using Eye Aspect Ratio (EAR) and landmark geometry
- Head movement tracking and normalization
- Speech pattern classification using a trained deep learning model (Keras)
- Dynamic calibration for personalized eye tracking
- Interactive GUI built with PyQt5
- Real-time video streaming and processing
- Visualization of gaze and head movement using Matplotlib

---

##  Technologies Used
- Python
- OpenCV
- dlib
- NumPy
- TensorFlow / Keras
- PyQt5
- Matplotlib

---

##  System Pipeline
1. Video input (file upload)
2. Face detection (dlib)
3. Facial landmark extraction (68 points)
4. Eye gaze estimation (EAR-based analysis)
5. Head position tracking
6. Deep learning classification (Scripted vs Natural speech)
7. Real-time visualization in GUI

---
## Models

Download the required models:

### 1. Facial landmarks model (dlib)
http://dlib.net/files/shape_predictor_68_face_landmarks.dat.bz2

### 2. Speech classification model
https://huggingface.co/Yazan1997/eye-gaze-models/resolve/main/speech_type_classifier.h5

Place both files inside the `models/` directory before running the project.
