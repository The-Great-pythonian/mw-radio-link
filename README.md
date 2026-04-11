-# Microwave Transmission Fault Detection System (RSL-Based ML)

## Overview

This project is a machine learning system that predicts microwave transmission faults using **Received Signal Level (RSL)** values from local and remote sites.

It helps telecom engineers and NOC teams quickly identify likely failure causes and reduce **Mean Time to Repair (MTTR)**.

---

## Problem

Microwave network faults are difficult to diagnose manually due to overlapping failure causes such as:

- Interference
- Antenna misalignment
- Power failure
- ODU/IDU hardware issues

This leads to delayed troubleshooting and increased downtime.

---

## Solution

A **multiclass Logistic Regression model** trained on real RSL data is used to classify network states and fault types.

The system provides:
- Site health prediction (Up/Down)
- Fault classification (0–6 categories)
- Fast decision support for engineers

---

## Tech Stack

- Python
- Pandas / NumPy
- Scikit-learn (Logistic Regression)
- Streamlit (Web App)
- Pickle (Model serialization)

---

## Dataset

- RSL values (Site A & Site B)
- 120+ real operational samples
- Labeled fault outcomes (0–6 classes)

---

## Model

- Algorithm: Logistic Regression (Multiclass)
- Solver: newton-cg
- Output: Fault category prediction

---

## Running the Project

### Install dependencies
```bash
pip install -r requirements.txt

#Run Streamlit app
streamlit run app.py


#Prediction Output
Site is down: Fault detected
Possible causes:
- Interference
- Misalignment
- ODU failure

#Limitations
Small dataset
Basic ML model (Logistic Regression)
No real-time network integration

#Future Improvements
Larger dataset
Advanced models (Random Forest / XGBoost)
Real-time monitoring integration
Deployment as NOC dashboard

Author

Telecom & Machine Learning Engineer specializing in telecom fault analytics.

Check out the configuration reference at https://huggingface.co/docs/hub/spaces-config-reference
