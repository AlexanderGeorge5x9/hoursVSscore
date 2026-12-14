# 📈 Student Exam Score Prediction — Linear Regression

> Predicting student exam performance from daily study hours using Ordinary Least Squares regression.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![Scikit-Learn](https://img.shields.io/badge/scikit--learn-OLS_Regression-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![R2](https://img.shields.io/badge/R²-0.953-22C55E?style=flat-square)

![📈 Student Exam Score Prediction — Linear Regression](assets/hero_visual.png)

## 📌 Overview
A clean introductory supervised machine learning project modeling the linear relationship between daily study hours and student exam scores using Scikit-Learn's `LinearRegression`.

## 📊 Key Metrics & Findings
| Metric | Value |
| :--- | :--- |
| **Dataset Size** | 25 observations |
| **Model Fit ($R^2$)** | 0.953 (strong linear relationship) |
| **Target Prediction (9.25 hrs/day)** | **92.91%** predicted exam score |

## 🏗️ Workflow Architecture
```mermaid
flowchart LR
    A[task1/data.csv<br/>25 Students] --> B[80/20 Train-Test Split]
    B --> C[LinearRegression Fit]
    C --> D[Evaluate MAE & R²]
    D --> E[Predict 9.25 hrs/day<br/>→ 93.69% Score]
```

## 🔧 Code Quality & Fixes Applied
- Created full visual README (previously missing) and added `.gitignore`.
- Verified end-to-end execution cleanly under Scikit-Learn 1.x.

## 📂 Repository Structure
```text
hoursVSscore/
├── assets/hero_visual.png
├── task1/
│   ├── data.csv
│   └── student grades by study hour.ipynb
└── README.md
```

## 🚀 Quick Start
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook "task1/student grades by study hour.ipynb"
```
