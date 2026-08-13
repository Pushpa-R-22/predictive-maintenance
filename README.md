#  Predictive Maintenance Using Machine Learning

##  Project Overview
This project develops a Predictive Maintenance System using Machine Learning techniques to predict potential machine failures based on sensor readings and operational parameters.

Early prediction of machine failure helps in:
- Reducing maintenance costs  
- Preventing unexpected downtime  
- Improving operational efficiency  
- Increasing equipment lifespan  

---

## Objective
To build a machine learning model that can accurately classify whether a machine is likely to fail using real time sensor data.

---

## Dataset Description
The dataset contains **10,000 industrial machine records** with the following features:

- Air Temperature (K)
- Process Temperature (K)
- Rotational Speed (rpm)
- Torque (Nm)
- Tool Wear (min)
- Machine Type (L, M, H)
- Target (0 = No Failure, 1 = Failure)
- Failure Type (Label category)

  Dataset is highly imbalanced:
- No Failure: 9661 samples  
- Failure: 339 samples  

---

## Feature Engineering
To improve model performance, new features were created:

- **Power** = Torque × Rotational Speed  
- **Temp_diff** = Process Temperature − Air Temperature  
- **Wear_intensity** = Tool Wear / Rotational Speed  

These features help better capture machine behavior patterns.

---

##  Machine Learning Models Used

The following models were trained and evaluated:

- Logistic Regression (Baseline Model)
- Random Forest Classifier 
- XGBoost Classifier 

---

##  Model Performance


- Logistic Regression: 96.85%   
- Random Forest      : **99.10%** 
- XGBoost            : 98.90%  

  Best Model: Random Forest Classifier

---

##  Evaluation Metrics (Best Model)

- Precision: 0.95  
- Recall: 0.78  
- F1-Score: 0.85  

### Interpretation:
- High precision → Very few false alarms  
- Moderate recall → Some failures may still be missed  
- Balanced F1-score → Good overall performance  

---

##  Feature Importance

Most important features influencing machine failure:

1. Power ⚡  
2. Rotational Speed  
3. Torque  
4. Temperature Difference  
5. Wear Intensity  

---

##  Model Explainability (SHAP)

SHAP analysis was used to interpret model predictions and understand how each feature contributes to machine failure detection.

---
##  Technologies Used

- Python 
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- SHAP (Explainable AI)
- Joblib

---

##  Project Workflow

1. Data Collection
2. Data Cleaning & Preprocessing
3. Feature Engineering
4. Train-Test Split
5. Model Training
6. Model Evaluation
7. Feature Importance Analysis
8. Model Explainability using SHAP
9. Model Saving for Deployment

---

##  Conclusion

This project successfully demonstrates a machine learning-based predictive maintenance system for predicting potential machine failures using operational sensor data. After evaluating multiple machine learning algorithms, the **Random Forest Classifier** achieved the highest performance with an accuracy of **99.10%**, making it the final selected model.

The model, combined with feature engineering and SHAP explainability, provides reliable and interpretable predictions that can support proactive maintenance strategies.

### Key Benefits
- Predict machine failures before they occur
- Reduce unexpected equipment downtime
- Optimize maintenance schedules
- Improve operational efficiency
- Minimize maintenance costs

---

##  Future Improvements

- Handle class imbalance using SMOTE
- Deploy the model using Flask or FastAPI
- Develop a real-time monitoring dashboard
- Integrate IoT sensor data for live predictions
- Explore deep learning models for improved performance
- Enable automated maintenance alerts

---

##  Developed By

**Pushpa R**

Machine Learning & Data Science Enthusiast