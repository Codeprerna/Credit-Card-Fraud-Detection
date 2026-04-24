<h1 align="center">💳 Credit Card Fraud Detection</h1>

<p align="center">
  Machine Learning project to detect fraudulent transactions using anomaly detection techniques
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Machine%20Learning-Project-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Dataset-Kaggle-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Accuracy-99.74%25-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
</p>

---

## 📌 Overview
This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. Due to the highly imbalanced dataset, the problem is approached using **anomaly detection algorithms**.

Multiple models are implemented and compared to identify the most effective approach for detecting fraud while minimizing false positives.

---

## 🎯 Objectives
- Detect fraudulent transactions from real-world financial data  
- Handle highly imbalanced datasets effectively  
- Compare multiple ML algorithms  
- Identify the best-performing anomaly detection model  

---

## 📊 Dataset
- **Source:** Kaggle Credit Card Fraud Detection Dataset  
- **Total Transactions:** 284,807  
- **Fraud Cases:** 492 (~0.172%)  

### Features:
- `V1–V28` → PCA-transformed features  
- `Time` → Transaction time  
- `Amount` → Transaction value  
- `Class` → Target (0 = Legit, 1 = Fraud)  

---

## ⚙️ Data Preprocessing
- Train-Test Split (80:20)  
- Log transformation on `Amount`  
- Feature engineering on `Time`  
- Min-Max scaling  
- Handling class imbalance using **undersampling**  
- Correlation analysis for feature selection  

---

## 🤖 Models Implemented

| Model | Type | Description |
|------|------|-------------|
| Logistic Regression | Supervised | Baseline classification model |
| SVM | Supervised | Works well with high-dimensional data |
| LOF | Unsupervised | Detects local anomalies |
| ⭐ Isolation Forest | Unsupervised | Best model for anomaly detection |

---

## 📈 Results

| Algorithm | Accuracy |
|----------|----------|
| Logistic Regression | ~90% |
| SVM | ~70% |
| LOF | ~99.65% |
| ⭐ Isolation Forest | **~99.74%** |

### 🔍 Key Insights
- Isolation Forest achieved the best performance  
- LOF performed well but slightly less efficient  
- SVM struggled due to class imbalance  
- Logistic Regression served as a strong baseline  

---

## 📊 Visualizations
- 📌 Correlation Heatmap  
- 📌 Fraud vs Non-Fraud Distribution  
- 📌 Transaction Time vs Amount Analysis  

---

## 🚀 How to Run

1. Open the notebook:
2. Install dependencies:
```bash
pip install numpy pandas scikit-learn matplotlib seaborn

