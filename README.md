# ICU ML Prediction System

## Random Forest-Based ICU Mortality Prediction

This project presents a supervised machine learning system for ICU mortality classification using patient information.

The project includes data preprocessing, categorical encoding, train/test splitting, model training, evaluation, model saving, and an interactive web dashboard.

## Project Objective

The objective is to develop a machine learning classification system that predicts ICU mortality classes from patient-related ICU features.

## Machine Learning

- **Learning Type:** Supervised Learning
- **Problem Type:** Binary Classification
- **Final Model:** Random Forest Classifier
- **Comparison Model:** Decision Tree Classifier
- **Training/Test Split:** 80% / 20%
- **Training Samples:** 400
- **Testing Samples:** 100
- **Number of Model Features:** 20

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Random Forest | 63.00% | 64.71% | 63.46% | 64.08% |
| Decision Tree | 50.00% | 51.92% | 51.92% | 51.92% |

Random Forest was selected as the final model because it achieved better results than the Decision Tree across the reported evaluation metrics.

## Features

The final model uses these 20 features:

1. Admission_Year
2. Age
3. Sex
4. Mechanical_Ventilation
5. Heart_Rate_bpm
6. SpO2_percent
7. Respiratory_Rate_bpm
8. Systolic_BP_mmHg
9. Temperature_C
10. Driving_Pressure_cmH2O
11. Dynamic_Compliance_mL_cmH2O
12. AVDSf
13. Ventilatory_Ratio
14. NIF_cmH2O
15. ICU_Length_of_Stay_days
16. Barotrauma
17. ICU_Acquired_Pneumonia
18. ICU_Type_General
19. ICU_Type_Medical
20. ICU_Type_Surgical

## Data Encoding

- Sex: Female = 0, Male = 1
- Mechanical Ventilation: No = 0, Yes = 1
- Barotrauma: No = 0, Yes = 1
- ICU-Acquired Pneumonia: No = 0, Yes = 1

ICU Type is represented using three one-hot columns:

- General = 1, 0, 0
- Medical = 0, 1, 0
- Surgical = 0, 0, 1

## Project Workflow

Dataset → Data Cleaning → Categorical Encoding → Train/Test Split → Random Forest Training → Decision Tree Comparison → Model Evaluation → Model Saving → Interactive Dashboard → Netlify Deployment

## Web Dashboard

The project includes an interactive ICU prediction dashboard where users can enter patient information and view an educational prediction result.

**Live Website:** https://lovely-baklava-797256.netlify.app/

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Joblib
- Google Colab
- HTML
- CSS
- JavaScript
- GitHub
- Netlify

## Suggested Repository Structure

```text
ICU-ML-Prediction-System/
├── index.html
├── README.md
├── notebook/
│   └── ICU_ML_Prediction.ipynb
├── model/
│   ├── icu_random_forest_model.pkl
│   └── icu_feature_columns.pkl
└── dataset/
    └── ICU_dataset.csv
```

## Academic Disclaimer

This project is developed for academic and educational purposes only.

The web dashboard is an educational demonstration and is not a medical diagnostic system or a clinical decision-making tool.

The original Random Forest model was trained and evaluated separately in Python.
