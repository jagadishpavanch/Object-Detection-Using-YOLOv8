# 🚗 Car Model Detection Using YOLOv8

A deep learning-based computer vision project that automatically detects and classifies car models from images using the YOLOv8 object detection framework. The project includes custom dataset creation through manual image annotation, model training, evaluation, and inference for real-world vehicle recognition tasks.

## ✨ Key Highlights

* Created a custom car model detection dataset through manual annotation in Roboflow.
* Annotated vehicle images with precise bounding boxes and class labels.
* Trained a YOLOv8s object detection model for car localization and classification.
* Achieved reliable detection performance on unseen images.
* Built a complete end-to-end computer vision pipeline from data collection to deployment-ready inference.

## 🎯 Problem Statement

Vehicle recognition is an important task in intelligent transportation systems, traffic monitoring, parking management, and automotive analytics. Manual identification of vehicle models is inefficient and difficult to scale.

This project addresses the problem by automatically detecting and classifying car models using deep learning-based object detection techniques.

## 📊 Dataset Creation

A custom dataset was developed using Roboflow.

### Data Preparation Process

* Collected car images from multiple sources.
* Manually annotated each image using Roboflow.
* Drew bounding boxes around vehicles.
* Assigned corresponding car model labels.
* Performed dataset preprocessing and export in YOLOv8 format.

The manual annotation process ensured high-quality labels and improved model learning performance.

## 🧠 Model Architecture

### YOLOv8s Object Detector

The project utilizes the YOLOv8s (Small) architecture due to its balance between detection accuracy and computational efficiency.

**Training Configuration**

| Parameter  | Value            |
| ---------- | ---------------- |
| Model      | YOLOv8s          |
| Task       | Object Detection |
| Epochs     | 100              |
| Image Size | 800 × 800        |
| Framework  | Ultralytics YOLO |

## 🚀 Results

### Model Capabilities

✅ Accurate vehicle localization using bounding boxes.

✅ Successful classification of annotated car model categories.

✅ Strong generalization on validation images.

✅ Fast inference suitable for real-time applications.

### Output

For a given input image, the model:

1. Detects vehicles present in the image.
2. Generates bounding boxes around detected cars.
3. Predicts the corresponding car model class.
4. Produces a visualized detection output.

## 🔄 Project Workflow

```text
Image Collection
       ↓
Manual Annotation (Roboflow)
       ↓
Dataset Preparation
       ↓
YOLOv8 Training
       ↓
Model Validation
       ↓
Best Model Selection
       ↓
Inference on New Images
       ↓
Car Detection & Classification
```

## 🛠️ Technologies Used

* Python
* YOLOv8
* Ultralytics
* Roboflow
* OpenCV
* Google Colab
* Deep Learning
* Computer Vision

## 📌 Applications

* Smart Traffic Monitoring
* Vehicle Analytics
* Parking Management Systems
* Automotive Inventory Management
* Intelligent Transportation Systems

## 👨‍💻 My Contributions

* Collected and curated the vehicle image dataset.
* Performed manual annotation using Roboflow.
* Created bounding box labels for object detection.
* Trained and optimized the YOLOv8s model.
* Evaluated model performance and generated predictions.
* Developed the complete end-to-end detection pipeline.
