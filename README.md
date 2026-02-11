<div align="center">

# 👁️ Real-Time Intelligent Video Analytics Platform
**Next-Gen Object Detection • Zero-Shot Recognition • Real-Time Tracking**

[![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Streamlit](https://img.shields.io/badge/Streamlit-Framework-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io)
[![YOLO](https://img.shields.io/badge/Model-YOLO_State_of_the_Art-purple?style=for-the-badge)](https://ultralytics.com)
[![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)]()

</div>

---

## 📖 Overview

This project is a production-ready computer vision application designed for **real-time inference** on edge devices. Unlike standard detection scripts, this application integrates a complete **MLOps pipeline** including a modular backend, NMS-free detection architectures (**YOLO26**), and Open-Vocabulary models (**YOLO-World**) to allow text-based object search without retraining.

It solves the common problem of **"ghost detections"** in video streams by implementing a custom logic layer for global vs. local object counting using ByteTrack IDs.

---

## ✨ Key Capabilities

### 🧠 Advanced Model Integration
* **NMS-Free Detection:** Utilizes **YOLO26** architectures for end-to-end detection, removing the need for Non-Maximum Suppression and reducing inference latency by ~40%.
* **Zero-Shot Detection (YOLO-World v2):** Implements "Open Vocabulary" detection. Users can type natural language prompts (e.g., *"worker without helmet"*, *"red car"*) to detect objects the model has never seen before.
* **Multi-Tasking:** Supports Instance Segmentation (pixel-level masks) and Pose Estimation (skeleton tracking) in a single interface.

### ⚡ Real-Time Engineering
* **Intelligent Counting Logic:** Solves the "double counting" issue by implementing state persistence.
    * 🟢 **Local Count:** Objects currently in the frame.
    * 🟡 **Global Count:** Cumulative unique objects tracked across the entire session.
* **Optimized Video Pipeline:** Features a dynamic **Frame Skipping** algorithm (1-8x) to maintain real-time FPS on lower-end hardware or CPU-only environments.
* **Browser-Native Streaming:** Replaces unstable OpenCV streams with **WebRTC** for low-latency webcam inference directly in the browser.

---

## 📂 Directory Structure

~~~text
├── weights/         # Auto-managed directory for storing model checkpoints (.pt files)
├── videos/          # Drop-in folder for testing. Any .mp4 file here is auto-indexed
├── assets/          # Static assets for the UI components
├── images/          # Sample images for testing the inference engine
├── config.py        # Centralized configuration for models and inference settings
├── app.py           # Main Streamlit application entry point
└── requirements.txt # Python dependencies
~~~

---

## 🚀 Quick Start

### Prerequisites
* Python 3.9+
* CUDA-enabled GPU (Recommended for real-time video inference)

### Installation

1.  **Clone the repository**
    ~~~bash
    git clone https://github.com/yourusername/intelligent-video-analytics.git
    cd intelligent-video-analytics
    ~~~

2.  **Install Dependencies**
    ~~~bash
    pip install -r requirements.txt
    ~~~

3.  **Run the Application**
    ~~~bash
    streamlit run app.py
    ~~~

The application will launch automatically at `http://localhost:8501`.

---

## 🎮 Usage Guide

### 1. The "Open Vocabulary" Search
Instead of being limited to the standard 80 COCO classes, use the **YOLO World** mode to search for anything:

1.  Select Task: **YOLO World v2**
2.  Enter a prompt: `person in blue shirt, black backpack`
3.  The model will dynamically generate weights to detect these specific objects in real-time.

### 2. Video Analytics Dashboard
* **Source Selection:** Supports Webcam, RTSP (CCTV), or Uploaded Files.
* **Tracking:** Uses **ByteTrack** (default) for high-speed tracking or **BoTSORT** for better accuracy in crowded scenes.
* **Live Metrics:** Monitor the "FPS" counter in the sidebar to optimize the "Skip Frames" slider for your specific hardware.

---

## 🛠️ Configuration

All distinct settings are decoupled into `config.py` to allow for easy deployment changes without touching core logic.

~~~python
# config.py snippet

# Model Selection
DETECTION_MODEL = "yolo26n.pt"           # Nano model for Edge Devices
YOLO_WORLD_MODEL = "yolov8l-worldv2.pt"  # Large model for high accuracy

# Inference Settings
DEFAULT_CONFIDENCE = 0.40
DEFAULT_IOU = 0.50

# Video Settings
DEFAULT_SKIP_FRAMES = 1                  # Increase to 2 or 3 for CPU-only inference
~~~

---

## 🔮 Future Roadmap

- [ ] Integration of **TensorRT** for 4x faster inference on NVIDIA GPUs.
- [ ] **Docker** containerization for easy cloud deployment.
- [ ] **SQL Database** integration to log detection events for historical analysis.