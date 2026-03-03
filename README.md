# Energy Efficiency Regression Models

## 📌 Project Overview

This project focuses on predicting building energy efficiency using supervised machine learning models.

The goal is to estimate:
- Heating Load (Y1)
- Cooling Load (Y2)

using the ENB2012 dataset, which contains architectural and structural building features.

---

## 📊 Dataset

The ENB2012 dataset includes features such as:
- Relative compactness
- Surface area
- Wall area
- Roof area
- Overall height
- Orientation
- Glazing area
- Glazing area distribution

Target variables:
- Heating Load
- Cooling Load

---

## 🧠 Implemented Models

### 1️⃣ Linear Regression
- Baseline regression model
- Performance evaluated using R² and MSE
- Demonstrates strong linear relationships in the dataset

### 2️⃣ Non-Linear Models
- K-Nearest Neighbors (KNN)
- Decision Tree Regressor
- Random Forest Regressor

These models capture non-linear relationships and improve predictive performance.

---

## 📈 Results

- Linear regression achieves high R² scores (~0.90+).
- Ensemble methods (Random Forest) further improve accuracy (~0.97+).
- Non-linear models better capture complex interactions between features.

---

## 🎯 Key Learning Outcomes

- Supervised regression pipeline
- Train/test splitting
- Model comparison
- Performance evaluation (MSE, R²)
- Understanding linear vs non-linear behavior

---

## 🛠 Requirements

- Python 3.9+
- NumPy
- Pandas
- scikit-learn
- Matplotlib

Install dependencies:

```bash
pip install numpy pandas scikit-learn matplotlib
