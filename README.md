# 🏃‍♂️ Human Activity Recognition Using Smartphones Data

**Author:** El Mandili Aymane  
**Project ID:** F1225040108  

This project focuses on building and comparing several machine learning models to classify human physical activities using smartphone sensor data.

---

## 📌 Project Overview

The goal is to classify six types of human activities using accelerometer and gyroscope signals collected from smartphones:

- STANDING  
- SITTING  
- LAYING  
- WALKING  
- WALKING_DOWNSTAIRS  
- WALKING_UPSTAIRS  

---

## 📊 Dataset Characteristics

- The dataset contains more than 500 features derived from time- and frequency-domain signals.
- The class distribution is fairly balanced.

### Class Distribution
![Labels Distribution](figures/labels%20value%20count.png)

### Global Data Distribution
![Data Distribution](figures/data%20distribution.png)

---

## 🔍 Feature Analysis

### Feature Importance
![Feature Importance](figures/features%20importance.png)

### Top Features Distribution
![Important Features Distribution](figures/important%20features%20data%20distribution.png)

### Correlation Matrix of Important Features
![Correlation Matrix](figures/important%20feature%20correlation%20matrix.png)

---

## 🤖 Model Evaluation

### Random Forest Confusion Matrix
![Random Forest CM](figures/random%20forest%20confusion%20matrix.png)

### KNN Confusion Matrix
![KNN CM](figures/knn%20confusion%20matrix.png)

### AdaBoost Confusion Matrix
![AdaBoost CM](figures/ada%20boost%20confusion%20matrix.png)

### Neural Network Confusion Matrix
![NN CM](figures/nn%20confusion%20matrix.png)

---

## 🧠 Key Insights

- Neural networks achieved the highest accuracy (~98%).
- Random Forest achieved near-perfect performance with lower complexity.
- Feature correlation is significant and must be considered when using linear models.

---

## 📂 Repository Structure

```text
├── train.ipynb
├── Human Activity Recognition.pptx
├── README.md
└── figures

