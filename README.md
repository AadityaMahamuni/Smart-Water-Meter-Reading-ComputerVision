# 💧 Smart Water Meter Reading using Raspberry Pi & Computer Vision

![Python](https://img.shields.io/badge/Python-3.x-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![TensorFlow](https://img.shields.io/badge/TensorFlow-CNN-orange)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-Embedded-red)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN-success)
![Kaggle](https://img.shields.io/badge/Kaggle-Model%20Training-blue)
![Inventor](https://img.shields.io/badge/Autodesk-Inventor-lightgrey)

---

# 📖 Project Overview

This project presents an **AI-powered Automatic Water Meter Reading System** that captures the value displayed on a conventional domestic water meter using **Computer Vision** and **Deep Learning**.

Instead of manually recording meter readings, the system automatically captures images using a **Raspberry Pi Camera Module 3**, recognizes the digits using a trained **Convolutional Neural Network (CNN)**, and displays the reading on a **web dashboard** for real-time monitoring. Also generates warning notifications for abnormal usage.

The project also includes a **custom-designed 3D-printed Housing** developed in Autodesk Inventor to ensure fixed camera positioning and reliable image acquisition.

---

# Problem Statement

Traditional domestic water meters require manual inspection and recording by utility personnel.

This process is

- Time-consuming
- Labor-intensive
- Error-prone
- Not suitable for remote monitoring
- Unable to provide real-time consumption analysis

This project automates the entire process using Computer Vision and Embedded AI.

---

# Objectives

- Capture water meter images using Raspberry Pi Camera Module 3
- Process images using Computer Vision
- Create and label a custom dataset
- Train a CNN model on Kaggle
- Deploy the trained model on Raspberry Pi
- Display real-time readings on a web dashboard
- Monitor water consumption
- Generate warning notifications for abnormal usage

---

# System Workflow

```
Raspberry Pi Camera Module 3
          │
          ▼
Extract ROI (Region of Interest)
          │
          ▼
Capture Water Meter Images
          │
          ▼
Store Images on Raspberry Pi
          │
          ▼
Upload Images to Kaggle
          │
          ▼
Automated Digit Segmentation
(8 Individual Images per Meter Image)
          │
          ▼
Transfer Segmented Images
  Back to Raspberry Pi
          │
          ▼
Manual Digit Classification
(Organize into Folders 0–9)
          │
          ▼
Upload Labelled Dataset to Kaggle
          │
          ▼
CNN Model Training
          │
          ▼
Export Trained Model (.pkl)
          │
          ▼
Deploy Model on Raspberry Pi
          │
          ▼
Real Time Image Acquisition
and Water Meter Reading Prediction
          │
          ▼
   Web Dashboard
          │
          ▼
Consumption Monitoring
(and Alert Notification)
```

---

# Technologies Used

## Hardware

- Raspberry Pi 3
- Raspberry Pi Camera Module 3
- Domestic Water Meter
- Micro SD Card
- Custom 3D Printed Housing

## Software

- Python
- OpenCV
- TensorFlow / Keras
- NumPy
- Raspberry Pi OS
- Kaggle Notebook
- Linux

## CAD Software

- Autodesk Inventor

---

# Mechanical Design

A custom enclosure was designed using **Autodesk Inventor** and manufactured using **3D Printing**.

The design consists of

- Main Cylindrical Housing
- Raspberry Pi Mount
- Camera Mount
- Complete Assembly

The enclosure ensures

- Stable camera positioning
- Fixed camera-to-meter distance
- Improved recognition accuracy
- Easy installation

---

# Complete Pipeline

## 1. Image Acquisition

Water meter images are captured using Raspberry Pi Camera Module 3 and are stored in a dedicated folder on Raspberry Pi.

↓

## 2. ROI Extraction

The Region of Interest (ROI) containing the meter digits is extracted.

↓

## 3. Automated Digit Segmentation

- Transferred the folder containing captured images from Raspberry Pi to Kaggle
- Used Kaggle for automated digit segmentation.
- On Kaggle, each 8-digit water meter image was segmented into 8 individual digit images and combined into a single main folder.

↓

## 4. Dataset Preparation

- Transferred the folder containing all segmented digit images back to Raspberry Pi.
- Manually classified the individual digit images into 10 separate folders (0–9).
- Each folder contained images belonging to its respective digit class.

**Final Dataset Structure:**

```text
Dataset/
│
├── 0/    # Images of digit 0
├── 1/    # Images of digit 1
├── 2/    # Images of digit 2
├── 3/    # Images of digit 3
├── 4/    # Images of digit 4
├── 5/    # Images of digit 5
├── 6/    # Images of digit 6
├── 7/    # Images of digit 7
├── 8/    # Images of digit 8
└── 9/    # Images of digit 9
```

↓

## 5. CNN Model Training

- Uploaded the main folder containing manually labelled (classified) dataset containing all 10 digit classes to Kaggle.
- Developed and trained a Convolutional Neural Network (CNN) model using GPU acceleration.
- Exported the trained model as a `.pkl` file.

↓

## 6. Model Deployment

- Downloaded the trained `.pkl` model from Kaggle and deployed it on Raspberry Pi.
- Integrated the trained model into the Raspberry Pi application for real-time inference.

↓

## 7. Real-Time Water Meter Reading

- Captured live water meter images using the Raspberry Pi camera.
- Used the deployed CNN model to classify each digit (0–9).
- Combined the predicted digits to generate the complete water meter reading.
- Displayed the readings on the web dashboard for water consumption monitoring.

---

# Features

- Automatic Water Meter Reading
- Computer Vision Based Recognition
- CNN Digit Classification
- Real-Time Prediction
- Embedded AI on Raspberry Pi
- Custom 3D Printed Enclosure
- Water Consumption Monitoring
- Historical Reading Storage
- Warning Notification System
- Web Dashboard Visualization

---

# Results

✅ Successful image acquisition

✅ ROI extraction

✅ Custom dataset creation

✅ CNN model trained on Kaggle

✅ Model deployed on Raspberry Pi

✅ Approximately **95% prediction confidence**

✅ Real-time digit recognition

✅ Live dashboard monitoring

---

# Challenges

- ROI alignment
- Camera focusing
- Rotating decimal digits
- Dataset preparation
- Limited Raspberry Pi computational power
- Misclassification during initial training

---

# Future Improvements

- Multi-user Support
- Mobile Application
- Cloud Integration
- Automatic Database Backup
- Improved CNN Accuracy
- OCR + CNN Hybrid Model
- IoT Integration
- MQTT Communication
- Remote Monitoring

---

# Repository Structure

```
├── Scientic Project Report.pdf
├── Scientic Project Presentation.pptx
├── CNN_Model/
├── CAD_Design/
├── Images/
└── README.md
```

---

# Learning Outcomes

This project provided practical experience in

- Embedded Systems
- Raspberry Pi Programming
- Computer Vision
- OpenCV
- CNN Model Development
- TensorFlow
- Kaggle Model Training
- Image Processing
- Dataset Preparation
- Deep Learning Deployment
- Mechanical Design
- Autodesk Inventor
- 3D Printing
- Web Dashboard Development

---

## 👨‍💻 Author

**ADITYA AMRENDRA MAHAMUNI**

Master's Student in Mechatronics  
Interested in Data Science • Machine Learning •  Computer Vision • Robotics • Embedded Systems 

---

## 📞 Contact & Questions

For questions about this project:
- 📧 Email: adityamahamuni108@gmail.com
- 🔗 LinkedIn: [Aditya Mahamuni](https://www.linkedin.com/in/aaditya-mahamuni/)
- 🐙 GitHub: [@AadityaMahamuni](https://github.com/AadityaMahamuni)

---

⭐ If you found this project useful, please consider giving it a STAR..!! ⭐
