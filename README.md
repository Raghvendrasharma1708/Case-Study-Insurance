# Medical Insurance Cost Prediction & Analysis

A data science case study focused on analyzing medical insurance claims data, exploring key factors influencing healthcare costs, and building predictive models to estimate individual medical charges.

---

## 📌 Project Overview

Understanding the primary drivers of healthcare costs is critical for both insurance providers and policyholders. This project performs exploratory data analysis (EDA) and predictive modeling on demographic and health-related factors to predict total medical charges.

### Key Objectives
* Conduct Exploratory Data Analysis (EDA) to discover correlations between demographic/health features and insurance charges.
* Preprocess numerical and categorical features (handling missing values, encoding, scaling).
* Train and evaluate machine learning regression algorithms to accurately forecast medical expenses.

---

## 📊 Dataset Description

The dataset `insurance.csv` contains individual medical cost records with the following attributes:

| Feature | Description | Type |
| :--- | :--- | :--- |
| **age** | Age of primary beneficiary | Numeric |
| **sex** | Insurance contractor gender (*female, male*) | Categorical |
| **bmi** | Body mass index ($kg / m^2$), providing an understanding of body weight relative to height | Numeric |
| **children** | Number of children covered by health insurance / Number of dependents | Numeric |
| **smoker** | Smoking status (*yes, no*) | Categorical |
| **region** | The beneficiary's residential area in the US (*northeast, southeast, southwest, northwest*) | Categorical |
| **charges** | Individual medical costs billed by health insurance (**Target Variable**) | Numeric |

---

## 🛠️ Tech Stack & Tools

* **Language:** Python
* **Libraries:**
  * Data Manipulation: `pandas`, `numpy`
  * Data Visualization: `matplotlib`, `seaborn`
  * Machine Learning: `scikit-learn`
* **Environment:** Jupyter Notebook (`.ipynb`)

---

## 📈 Methodology & Workflow

1. **Exploratory Data Analysis (EDA):**
   * Visualizing distributions of target charges across different groups (smoker vs. non-smoker, BMI categories, age brackets).
   * Correlation heatmaps to identify strong linear/non-linear relationships.
2. **Data Preprocessing:**
   * Encoding categorical variables (`sex`, `smoker`, `region`) using One-Hot Encoding / Label Encoding.
   * Feature scaling (StandardScaler/MinMaxScaler) where necessary.
   * Train-Test split.
3. **Model Development & Evaluation:**
   * Training baseline regression models (Linear Regression, Ridge/Lasso, Decision Trees, Random Forest).
   * Evaluation metrics: $R^2$ Score, Root Mean Squared Error (RMSE), Mean Absolute Error (MAE).

---

## 🚀 Getting Started

### Prerequisites
Make sure you have Python installed along with the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
