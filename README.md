# 🎭 Real-Time Facial Emotion Recognition System

> A deep learning-powered desktop application that classifies **7 human emotions** in real-time using a custom CNN trained on FER+ and RAF-DB datasets.

![Python](https://img.shields.io/badge/Python-3.8+-blue?style=flat-square&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat-square&logo=tensorflow)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green?style=flat-square&logo=opencv)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Latest-red?style=flat-square)
![Accuracy](https://img.shields.io/badge/Validation%20Accuracy-79%25-brightgreen?style=flat-square)

---

## 📌 Overview

This system performs **real-time facial emotion recognition** directly from a webcam feed, static images, or video files. It uses a custom Convolutional Neural Network (CNN) with ~2.28 million parameters, trained on a combined FER+ and RAF-DB dataset.

Unlike many emotion recognition projects, this system includes **head pose estimation and facial orientation compensation**, making it robust to real-world lighting changes and head movement.

---

## 🎯 Detected Emotions

| Emotion | Emotion | Emotion |
|---------|---------|---------|
| 😊 Happy | 😢 Sad | 😠 Angry |
| 😨 Fear | 😮 Surprise | 🤢 Disgust |
| 😐 Neutral | | |

---

## 🏗️ Architecture

```
Input (224×224 grayscale)
        ↓
   Face Detection (MediaPipe)
        ↓
   Face Region Extraction
        ↓
   Custom CNN (~2.28M params)
   ├── Convolutional Layers
   ├── Pooling Layers
   ├── Batch Normalization
   └── Dense Layers
        ↓
   Head Pose Estimation (OpenCV)
        ↓
   Orientation Compensation
        ↓
   Emotion Classification (7 classes)
```

---

## 📊 Model Performance

| Metric | Value |
|--------|-------|
| Model Parameters | ~2.28M |
| Validation Accuracy | **~79%** |
| Training Dataset | FER+ + RAF-DB (combined) |
| Input Resolution | 224 × 224 |
| Classes | 7 emotions |

---

## 🛠️ Tech Stack

| Category | Libraries |
|----------|-----------|
| Deep Learning | TensorFlow, Keras |
| Computer Vision | OpenCV, MediaPipe |
| Data Processing | NumPy, Data Augmentation |
| GUI | CustomTkinter |
| Language | Python 3.8+ |

---

## ⚙️ Data Pipeline

1. **Dataset**: Combined FER+ and RAF-DB for broader coverage and label quality
2. **Preprocessing**:
   - Grayscale conversion
   - Face region extraction via MediaPipe
   - Resize to 224 × 224
3. **Augmentation**:
   - Class-balancing augmentation to handle FER+ imbalance
   - Horizontal flip, rotation, brightness shift
4. **Head Pose Estimation**: Detects yaw/pitch/roll angles to compensate for non-frontal faces

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install tensorflow opencv-python mediapipe numpy customtkinter
```

### Clone the Repository

```bash
git clone https://github.com/JanboutHakim/emotion-recognition-system.git
cd emotion-recognition-system
```

### Run the Application

```bash
python main.py
```

---

## 🖥️ Features

- ✅ **Live Webcam Feed** — Real-time emotion detection at inference speed
- ✅ **Image Input** — Run emotion detection on a single image
- ✅ **Video Input** — Process pre-recorded video files
- ✅ **Head Pose Compensation** — Handles tilted or angled faces
- ✅ **Desktop GUI** — Clean interface built with CustomTkinter + OpenCV

---

## 📁 Project Structure

```
emotion-recognition-system/
│
├── model/
│   ├── train.py              # CNN training script
│   ├── model_architecture.py # Custom CNN definition
│   └── emotion_model.h5      # Trained model weights
│
├── preprocessing/
│   ├── data_loader.py        # FER+ and RAF-DB loading
│   └── augmentation.py       # Data augmentation pipeline
│
├── utils/
│   ├── face_detector.py      # MediaPipe face detection
│   └── head_pose.py          # Head pose estimation (OpenCV)
│
├── gui/
│   └── app.py                # CustomTkinter GUI
│
├── main.py                   # Entry point
└── README.md
```

---

## 🔬 Key Challenges Solved

**1. Class Imbalance in FER+**
FER+ heavily over-represents "Happy" and under-represents "Disgust"/"Fear". Solved with class-balancing augmentation during preprocessing.

**2. Head Pose in Real-World Use**
Most models fail when the user's face is tilted. Built a head pose estimator using OpenCV's solvePnP to detect and compensate for yaw/pitch/roll.

**3. Lighting Variations**
Grayscale conversion + normalization significantly improves robustness to changing lighting conditions.

---

## 📚 Datasets

- **FER+** — Microsoft's improved version of the FER2013 dataset with crowd-sourced labels
- **RAF-DB** — Real-world Affective Faces Database with high-quality natural images

---

## 👤 Author

**Janbout Hakim**  
Computer Vision & ML Engineer  
📧 janbouthakim@gmail.com  
🔗 [GitHub](https://github.com/JanboutHakim) | [LinkedIn](https://www.linkedin.com/in/janbout-hakim-175479223)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*Built as a Final Year Project — University of Aleppo, Computer Engineering (2024)*
