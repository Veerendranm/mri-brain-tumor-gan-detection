# 🧠 Revolutionizing MRI Brain Tumor Detection Through GAN Augmentation and Smart Algorithms

[![Paper Published](https://img.shields.io/badge/Paper-IJSREM--2024-blue.svg)](https://ijsrem.com)
[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C)](https://pytorch.org/)
[![FastAI](https://img.shields.io/badge/FastAI-ResNet34-00A88F)](https://www.fast.ai/)
[![YOLOv5](https://img.shields.io/badge/YOLOv5-Object%20Detection-00FFFF)](https://github.com/ultralytics/yolov5)

---

## 📌 Executive Summary

Medical image classification often suffers from severe data scarcity and class imbalance. This repository contains the official implementation for the paper **"Revolutionizing MRI Brain Tumor Detection Through GAN Augmentation and Smart Algorithms"**, published in *IJSREM* (Oct 2024).

We engineered a **dual-stage deep learning pipeline**:
1. **Synthetic Image Augmentation:** A progressive GAN architecture (PGGAN + MUNIT/SimGAN) generates high-fidelity synthetic brain MRI scans to solve data scarcity.
2. **Classification & Localization:** **FastAI ResNet-34** handles tumor classification, while **YOLOv5** provides real-time automated bounding-box tumor localization.

---

## 📊 Key Results & Performance

| Model Phase | Task | Key Metrics |
| :--- | :--- | :--- |
| **FastAI ResNet-34** | Tumor Classification | **95.78%** Accuracy \| **96.70%** Precision \| **96.17%** F1-Score |
| **YOLOv5** | Bounding-Box Localization | **88.30%** F1-Score \| **89.30%** mAP@0.5 |
| **PGGAN + MUNIT** | Synthetic Data Generation | Generated realistic, high-resolution MRI scans |

---

## 🏗️ System Architecture

* **Phase 1: Synthetic Data Generation**
  * Progressive Growing GANs (PGGANs) generate high-resolution image features.
  * Cross-domain image-to-image translation (MUNIT / SimGAN) enhances feature diversity.

* **Phase 2: Classification & Detection**
  * **FastAI ResNet-34:** Fine-tuned convolutional neural network predicts overall tumor presence with high precision.
  * **YOLOv5:** Identifies precise coordinate boundaries for accurate anatomical tumor localization.

---

## 🛠️ Tech Stack & Dependencies

* **Frameworks:** PyTorch, FastAI, OpenCV, YOLOv5
* **Data Processing & Analytics:** Pandas, NumPy, Matplotlib, Seaborn
* **Utilities:** Flask / Web UI, Scikit-Learn

---

## ⚙️ Quick Start & Installation

### 1. Clone the Repository
```bash
git clone [https://github.com/Veerendranm/mri-brain-tumor-gan-detection.git](https://github.com/Veerendranm/mri-brain-tumor-gan-detection.git)
cd mri-brain-tumor-gan-detection
### 2. Set Up Virtual Environment & Install Dependencies
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

### 3. Run Inference / Evaluation
python predict.py --image_path sample_mri.jpg

---

## 📄 Publication Details

* **Title:** Revolutionizing MRI Brain Tumor Detection Through GAN Augmentation and Smart Algorithms[cite: 3]
* **Journal:** International Journal of Scientific Research in Engineering and Management (IJSREM)[cite: 3]
* **Volume/Issue:** Vol. 08, Issue 10, Oct-2024[cite: 3]
* **Authors:** Mrs. Rajeshwari, Venuchandan M G, **Veerendra N M**[cite: 3]

---

## 🤝 Citation & Contact

If you find this research or code useful, feel free to star ⭐️ the repository!

* **Author:** Veerendra N M
* **Email:** vveerendranm@gmail.com
* **LinkedIn:** linkedin.com/in/veerendra-n-m-1a4b13280
