# Diabetes Risk Prediction Using Machine Learning

## Project Overview

This project predicts whether a patient is likely to have diabetes based on medical parameters using Machine Learning algorithms. The project involves data preprocessing, exploratory data analysis, model training, evaluation, and deployment through a Streamlit web application.

The objective is to assist in the early identification of diabetes risk using patient health information.

---

## Problem Statement

Diabetes is one of the most common chronic diseases worldwide. Early detection can help individuals take preventive measures and improve health outcomes. This project aims to build a machine learning model that predicts diabetes risk using medical attributes.

---

## Dataset

**Dataset:** Pima Indians Diabetes Dataset

### Features

* Pregnancies
* Glucose
* Blood Pressure
* Skin Thickness
* Insulin
* BMI
* Diabetes Pedigree Function
* Age

### Target Variable

* Outcome

  * 0 = Non-Diabetic
  * 1 = Diabetic

---

## Project Workflow

### 1. Data Collection

* Loaded dataset using Pandas.

### 2. Data Cleaning

* Identified medically unrealistic zero values.
* Replaced invalid values with missing values.
* Performed median imputation.

### 3. Exploratory Data Analysis (EDA)

* Histograms
* Boxplots
* Correlation Heatmap
* Diabetes Distribution Analysis

### 4. Outlier Detection

* Applied Interquartile Range (IQR) method.

### 5. Feature Engineering

* Feature scaling using StandardScaler.

### 6. Model Training

Implemented and compared multiple machine learning models:

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)

### 7. Model Evaluation

Models were evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

### 8. Feature Importance Analysis

* Identified influential features affecting diabetes prediction.

### 9. Model Saving

* Saved trained model using Joblib.
* Saved scaler for future predictions.

### 10. Deployment

* Developed an interactive Streamlit web application for real-time prediction.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Joblib
* Streamlit

---

## Project Structure

```text
Diabetes-Risk-Prediction/
│
├── diabetes.csv
├── Diabetes-Prediction.ipynb
├── app.py
├── diabetes_model.pkl
├── scaler.pkl
├── requirements.txt
├── README.md
│
└── screenshots/
    ├── home_page.png
    ├── diabetic_prediction.png
    └── non_diabetic_prediction.png
```

---

## Screenshots

### Home Page

![Home Page](screenshots/home_page.png)

### Diabetes Prediction

![Diabetic Prediction](screenshots/diabetic_prediction.png)

### Non-Diabetic Prediction

![Non-Diabetic Prediction](screenshots/non_diabetic_prediction.png)

---

## How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/merinmary166/Diabetes-Risk-Prediction.git
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Run the Streamlit Application

```bash
streamlit run app.py
```

### Step 4: Open Browser

The application will automatically open in your browser.

---

## Sample Test Values

### Example 1: Likely Non-Diabetic

| Feature                    | Value |
| -------------------------- | ----- |
| Pregnancies                | 1     |
| Glucose                    | 85    |
| Blood Pressure             | 70    |
| Skin Thickness             | 20    |
| Insulin                    | 80    |
| BMI                        | 24.5  |
| Diabetes Pedigree Function | 0.2   |
| Age                        | 25    |

### Example 2: Likely Diabetic

| Feature                    | Value |
| -------------------------- | ----- |
| Pregnancies                | 8     |
| Glucose                    | 200   |
| Blood Pressure             | 100    |
| Skin Thickness             | 40    |
| Insulin                    | 300   |
| BMI                        | 45.0  |
| Diabetes Pedigree Function | 2.0   |
| Age                        | 60    |

---

## Model Performance

The following machine learning models were evaluated:

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)

Random Forest achieved the highest accuracy and was selected as the final model for deployment.

---

## Results

* Successfully built an end-to-end machine learning pipeline.
* Compared multiple classification algorithms.
* Random Forest achieved the best performance among the evaluated models.
* Developed a Streamlit-based web application for real-time prediction.

---

## Future Enhancements

* ROC-AUC Analysis
* Hyperparameter Tuning
* Cloud Deployment
* Patient Risk Scoring
* Real-Time Healthcare Integration

---

## Author

**Merin Mary Sabu**
