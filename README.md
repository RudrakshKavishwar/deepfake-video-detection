# DeepFakeVideo_Detection

🔗 Project Link:
https://github.com/RudrakshKavishwar/DeepFakeVideo_Detection

📌 **Overview**

This project is an end-to-end DeepFake Video Detection system that classifies videos as REAL or FAKE using deep learning techniques. The system processes videos frame-by-frame, extracts facial features, and leverages deep neural networks to identify subtle inconsistencies introduced by deepfake generation.

Deepfakes are typically created using advanced AI techniques like GANs, which can manipulate facial expressions and identities, making detection a critical problem in modern AI safety.

🚀 **Features**

🎥 Upload and analyze video files

🧠 Deep learning-based classification (Real vs Fake)

🧍 Face detection & frame extraction

📊 Confidence score prediction

🌐 End-to-end pipeline (data → model → UI)

⚡ Real-time inference support

🏗️ **Project Architecture**

Input Video
     ↓
     
Frame Extraction (OpenCV)
     ↓
     
Face Detection & Cropping
     ↓
     
Feature Extraction (CNN - ResNet/EfficientNet)
     ↓
     
Temporal Modeling (LSTM/GRU)
     ↓
     
Classification (Real / Fake)
     ↓
     
Output + Confidence Score

Deepfake detection systems often rely on CNN + sequence models to capture both spatial and temporal inconsistencies in videos.

🧩 **Tech Stack**

Languages: Python

Libraries: TensorFlow / PyTorch, OpenCV, NumPy

Models: CNN (ResNet/EfficientNet) + LSTM/GRU

Backend: Flask / Streamlit

Frontend: HTML/CSS

🧠 **Model Details**

CNN Models: Extract spatial features from frames

LSTM/GRU: Capture temporal dependencies across frames

Training Dataset: DFDC / similar deepfake datasets

Evaluation Metrics: Accuracy, Loss, Confidence Score

This hybrid approach improves performance compared to frame-only models by incorporating temporal patterns in videos

📊 **Results**

Achieved ~85–90% accuracy on validation datasets

Improved generalization by avoiding data leakage

Handles real-world videos with varying quality

🌍 **Applications**

Social media content verification

Fake news detection

Cybersecurity & fraud prevention

Media & journalism authenticity
