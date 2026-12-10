# Smart Agritech System
### IoT-Based Soil Monitoring and Machine Learning-Based Crop Health Detection

## 1. Project Overview

Smart Agritech is an agricultural monitoring project that combines Internet of Things (IoT) and Machine Learning (ML) to support crop health monitoring and better farming decisions.

The project focuses on two major capabilities:

1. **IoT-Based Soil Monitoring:** Uses sensors connected to an ESP32 to monitor soil moisture, temperature, humidity and rainfall.
2. **ML-Based Crop Disease Detection:** Uses machine learning techniques to analyse leaf images and predict plant type and disease or nutrient-deficiency status.

The overall objective is to bring environmental monitoring and image-based crop analysis together into one smart agricultural platform.

## 2. Problem Statement

Farmers often depend on manual observation to identify crop diseases and determine irrigation requirements. Delayed disease identification, changing environmental conditions and inefficient water usage can negatively affect crop productivity.

This project explores how IoT sensors and machine learning can support agricultural monitoring by providing environmental information and automated leaf-image analysis.

## 3. Project Objectives

- Monitor soil and environmental conditions using IoT sensors.
- Collect leaf images for crop health analysis.
- Develop ML models for plant identification and disease-status classification.
- Explore edge computing for agricultural applications.
- Design an integrated platform for environmental monitoring and crop-health decision support.
- Support efficient irrigation and early identification of possible crop problems.

## 4. System Architecture

The project consists of two technical modules.

### Module 1: IoT-Based Soil Monitoring

The IoT subsystem uses an ESP32-based sensor arrangement to collect environmental readings.

**Hardware components:**

| Component | Function |
|---|---|
| ESP32 | Sensor data acquisition and communication |
| Capacitive Soil Moisture Sensor | Measures soil moisture |
| DHT11 | Measures temperature and humidity |
| LM393 Rain Sensor | Detects rainfall |
| ESP32-CAM (OV2640) | Intended leaf image capture |
| Raspberry Pi 4 | Proposed edge-processing device |

The sensor subsystem monitors environmental conditions and supports irrigation decisions. The IoT report describes a threshold-based approach in which low soil moisture and absence of recent rainfall can trigger irrigation.

### Module 2: Machine Learning-Based Crop Disease Detection

The ML subsystem analyses leaf images to predict:

- Plant type.
- Disease or nutrient-deficiency status.

The project explores image preprocessing, feature extraction, dimensionality reduction and multiple machine learning classifiers.

The ML pipeline was developed separately from the IoT hardware subsystem.

## 5. Machine Learning Methodology

### Dataset Collection

The Open Leaf Image Dataset (OLID-I) was the primary dataset used in the ML project. Additional datasets were collected for other crop types to improve class representation.

The datasets contain leaf images representing different plant types, healthy conditions, diseases and nutrient deficiencies.

### Data Processing

The ML workflow involved:

1. Image collection and organization.
2. Exploratory Data Analysis (EDA).
3. Image preprocessing and background masking.
4. Feature extraction.
5. Feature normalization.
6. Principal Component Analysis (PCA).
7. Synthetic Minority Over-sampling Technique (SMOTE) for class balancing.

### Models Explored

- K-Nearest Neighbors (KNN)
- Logistic Regression
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)
- AdaBoost
- Convolutional Autoencoder

The Autoencoder was used to learn compact image representations. Its encoder generated 128-dimensional features, which were subsequently used with a Random Forest classifier.

### Model Evaluation

The models were evaluated using accuracy, precision, recall and macro F1-score, with particular attention to performance across minority classes.

The experiments showed that plant-type classification was generally stronger than disease-status classification.

The Autoencoder + Random Forest experiment achieved approximately:

| Prediction task | Test accuracy |
|---|---:|
| Plant-type classification | 93% |
| Disease-status classification | 62% |

Real-world testing was also conducted using 11 external leaf images. The results highlighted difficulties in distinguishing visually similar diseases and nutrient deficiencies.

## 6. IoT and ML Integration Approach

The proposed integrated architecture uses the Raspberry Pi 4 as the central edge-processing device.

The intended workflow is:

**Environmental monitoring:**

ESP32 → Sensors → Sensor readings → Raspberry Pi → Monitoring and irrigation decisions.

**Image-based crop analysis:**

ESP32-CAM → Leaf image capture → Raspberry Pi → Image preprocessing → Trained ML pipeline → Plant and disease predictions.

The existing ML preprocessing and classification components would need to be exported and deployed on the Raspberry Pi. This requires preserving the same preprocessing steps and feature transformations used during training.

The camera-to-ML deployment has not yet been completed.

## 7. Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Machine Learning | Scikit-learn |
| Deep Learning | TensorFlow / Keras |
| Image Processing | OpenCV |
| Data Analysis | NumPy, Pandas, Matplotlib |
| Dimensionality Reduction | PCA |
| Class Balancing | SMOTE |
| Microcontroller | ESP32 |
| Sensors | Soil Moisture Sensor, DHT11, Rain Sensor |
| Camera | ESP32-CAM, OV2640 |
| Edge Device | Raspberry Pi 4 |
| Proposed Communication | MQTT / Serial |
| Proposed Database | SQLite |

## 8. Repository Structure

```text
Smart-Agritech-System/
│
├── README.md
├── ML_Project_Report.pdf
├── IoT_Project_Report.pdf
│
├── ML/
│   ├── eda-notebook.ipynb
│   ├── Stage_1_Models.ipynb
│   ├── Combining_Data_Stage_2_Models.ipynb
│   └── auto-encoder.ipynb
│
├── .gitignore
└── LICENSE
```

## 9. Current Project Status

| Component | Status |
|---|---|
| ML dataset exploration | Completed |
| ML preprocessing and experiments | Completed |
| ML model evaluation | Completed |
| IoT sensor monitoring | Working |
| IoT hardware documentation | Available |
| Camera-to-ML integration | Pending |
| Raspberry Pi deployment of the trained ML pipeline | Pending |
| Complete integrated platform | Future development |

## 10. Challenges Identified

- Class imbalance in the image datasets.
- Overfitting in certain ML classifiers.
- Difficulty distinguishing visually similar disease and nutrient-deficiency conditions.
- Generalization to images captured under real-world conditions.
- Deploying the existing ML pipeline on resource-constrained edge hardware.
- Connecting camera image acquisition with the trained preprocessing and classification pipeline.

## 11. Future Improvements

- Improve disease classification using CNN-based architectures.
- Collect more field images for model training and validation.
- Improve image segmentation and preprocessing.
- Deploy the existing ML pipeline on Raspberry Pi.
- Connect ESP32-CAM image capture to the deployed ML model.
- Integrate sensor readings and crop-health predictions into one dashboard.
- Develop mobile notifications and farmer-friendly recommendations.
- Expand the platform to additional crops.

## 12. Contributors

- Nishith R
- Galimuthy Elia Anusha
- Keerthana H
- Muhammad Uwais
- Tiya Rose
- Vaidhav Adit

**Institution:** Vidyashilp University, Bengaluru, India.

## 13. Conclusion

Smart Agritech explores the combination of IoT-based environmental monitoring and ML-based crop-health analysis.

The project includes sensor-based soil and environmental monitoring, along with ML experiments for plant identification and disease-status classification.

The proposed integration of camera-based image capture and edge ML inference provides a pathway towards a unified agricultural monitoring platform. Further development and hardware validation are required to complete this integration.
