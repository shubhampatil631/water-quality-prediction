# Water Quality Prediction and Analysis

**VOIS AICTE Batch 2 (2026–2027) — Major Project**  
**Author:** Shubham Uttam Patil  

## Overview
This project builds a machine learning classification pipeline to predict whether a water sample is **potable (`1`)** or **non-potable (`0`)** from 9 chemical and physical measurements (`ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`, `Conductivity`, `Organic_carbon`, `Trihalomethanes`, and `Turbidity`).

## Repository Contents
- `Water_Quality_Prediction.ipynb` — Complete, executed Jupyter Notebook with EDA, visualizations, leakage-free `scikit-learn` pipelines, model evaluation, feature importance, and sample inference.
- `water_potability.csv` — Water quality dataset (`3,276` samples, `10` columns).
- `water_potability_model.joblib` — Saved `Random Forest (Balanced)` pipeline.
- `requirements.txt` — Python dependencies.

## Key Results (Test Set: 656 Samples)

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Random Forest (Balanced)** | 0.6418 | 0.5544 | 0.4180 | **0.4766** | **0.6549** |
| **Logistic Regression** | 0.5244 | 0.4146 | **0.5312** | 0.4658 | 0.5474 |
| **Random Forest** | **0.6677** | **0.6484** | 0.3242 | 0.4323 | 0.6526 |
| **Decision Tree** | 0.6250 | 0.5342 | 0.3047 | 0.3881 | 0.5955 |

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Water_Quality_Prediction.ipynb
```

## Disclaimer
This model is intended for educational and early screening analysis only. It does **not** replace certified laboratory water quality testing.
