# Heart Disease Prediction

This repository contains a machine learning project to predict the likelihood of a patient having heart disease based on a set of medical attributes. The analysis includes data cleaning, exploratory data analysis (EDA), and a comparison of three different classification models.

## 🎯 Project Objective

The main goal of this project is to build and evaluate several machine learning models (Decision Tree, K-Nearest Neighbors, and SVM) to accurately classify whether a patient has heart disease (target `1`) or not (target `0`).

## 📊 Dataset

The dataset used is `heart (2).csv`, which contains 918 rows and 12 columns.

**Features:**

  * `Age`: Age of the patient.
  * `Sex`: Sex of the patient (M, F).
  * `ChestPainType`: Type of chest pain (ATA, NAP, ASY, TA).
  * `RestingBP`: Resting blood pressure (in mm Hg).
  * `Cholesterol`: Serum cholesterol (in mg/dl).
  * `FastingBS`: Fasting blood sugar (\> 120 mg/dl) (1 = true; 0 = false).
  * `RestingECG`: Resting electrocardiogram results (Normal, ST, LVH).
  * `MaxHR`: Maximum heart rate achieved.
  * `ExerciseAngina`: Exercise-induced angina (Y, N).
  * `Oldpeak`: ST depression induced by exercise relative to rest.
  * `ST_Slope`: The slope of the peak exercise ST segment (Up, Flat, Down).

**Target Variable:**

  * `HeartDisease`: Output class (1 = heart disease, 0 = Normal).

## ⚙️ Project Workflow

The notebook follows these key steps:

1.  **Data Loading:** Imports the `heart (2).csv` dataset using Pandas.
2.  **Data Cleaning:** Checks for missing values (`isnull()`) and duplicates (`duplicated()`). The dataset was found to be clean.
3.  **Exploratory Data Analysis (EDA):**
      * Visualized the distribution of patient `Age`.
      * Created a pie chart to show the class distribution of the `HeartDisease` target variable (55.3% Heart Disease, 44.7% Normal).
4.  **Data Preparation (Preprocessing):**
      * **Encoding:** Mapped categorical string values (e.g., `Sex`, `ChestPainType`) to numerical values.
      * **Feature Scaling:** Standardized the features (X) using `StandardScaler` from Scikit-learn.
      * **Train-Test Split:** Split the data into training (70%) and testing (30%) sets.
5.  **Modeling & Evaluation:**
      * Three different classification models were trained and evaluated.
      * The models' performance was compared based on Accuracy, Precision, Recall, and F1-Score.
6.  **Testing:**
      * A new, unseen data sample was created.
      * The sample was preprocessed (encoded and scaled) in the same way as the training data.
      * All three trained models were used to predict the outcome for this new sample.

## 📈 Models & Evaluation

The following models were compared. Based on the evaluation, **K-Nearest Neighbors (KNN)** provided the highest accuracy on the test set.

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :--- | :--- | :--- | :--- |
| K-Nearest Neighbors | 0.884058 | 0.883812 | 0.884058 | 0.883887 |
| Support Vector Machine | 0.858696 | 0.860165 | 0.858696 | 0.859145 |
| Decision Tree | 0.782609 | 0.792793 | 0.782609 | 0.784382 |

## 🛠️ Technologies Used

  * **Python 3**
  * **Google Colab**
  * **Pandas:** For data manipulation and analysis.
  * **Numpy:** For numerical operations.
  * **Matplotlib & Seaborn:** For data visualization.
  * **Scikit-learn:** For machine learning modeling, preprocessing (`StandardScaler`), and evaluation (`accuracy_score`, `classification_report`).
