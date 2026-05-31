# Drive Legal: AI-Based Driver Compliance & Road Safety Monitoring System

## Overview

Drive Legal is a Machine Learning-based solution developed to assess driver compliance and improve road safety. The system analyzes driver, vehicle, and legal document information to classify drivers as **Compliant** or **Non-Compliant**.

The project combines Classification, Feature Engineering, Clustering, and Predictive Analytics to support intelligent road safety monitoring.

---

## Problem Statement

Road safety authorities often face challenges in monitoring driver compliance due to large volumes of driver records and manual verification processes.

Drive Legal automates compliance assessment using Machine Learning techniques to identify drivers who meet legal requirements and those who may pose higher risks.

---

## Features

* Driver Compliance Prediction
* Risk Score Calculation
* Feature Engineering
* Data Preprocessing
* Multiple Classification Models
* K-Means Driver Risk Clustering
* Model Evaluation
* Model Persistence using Joblib

---

## Dataset Features

| Feature               |
| --------------------- |
| driver_age            |
| years_experience      |
| traffic_violations    |
| accident_history      |
| challan_count         |
| vehicle_age           |
| annual_km_driven      |
| driver_behavior_score |
| license_status        |
| insurance_status      |
| fitness_certificate   |
| permit_status         |
| risk_score            |
| experience_ratio      |
| compliance_status     |

---

## Machine Learning Models Used

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier
* Gradient Boosting Classifier

---

## Clustering Technique

* K-Means Clustering

Driver groups:

* Low Risk Drivers
* Medium Risk Drivers
* High Risk Drivers

---

## Technologies Used

### Programming Language

* Python 3.x

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Joblib

---

## Project Workflow

1. Data Collection
2. Data Understanding
3. Data Cleaning
4. Feature Engineering
5. Data Encoding
6. Feature Scaling
7. Model Training
8. Model Evaluation
9. Driver Clustering
10. Compliance Prediction
11. Model Saving

---

## Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1 Score
* ROC-AUC Score
* Cross Validation Score
* Confusion Matrix

---

## Project Structure

```text
Drive_Legal/
│
├── drive_legal.py
├── drive_legal_dataset.csv
├── README.md
├── Documentation.docx
├── Drive_Legal_Presentation.pptx
├── drive_legal_model.pkl
└── scaler.pkl
```

---

## Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

---

## Run Project

```bash
python drive_legal.py
```

---

## Output

The system predicts:

* Compliant
* Non-Compliant

based on driver and vehicle information.

Example:

```text
Driver Compliance Status: Compliant
```

---

## Future Enhancements

* Real-Time Traffic Monitoring
* GPS Integration
* Driver Mobile Application
* AI-Based Risk Alerts
* Smart Transportation Dashboard
* Government Database Integration

---

## Conclusion

Drive Legal demonstrates how Machine Learning can be used to automate driver compliance assessment and improve road safety. By integrating predictive analytics and risk-based clustering, the system provides an intelligent framework for identifying compliant and non-compliant drivers efficiently.

---

## Team

National Road Safety Hackathon 2026 Submission

Drive Legal – AI-Based Driver Compliance & Road Safety Monitoring System
