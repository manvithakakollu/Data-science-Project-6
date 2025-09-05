📌 Introduction

Obesity is not only a common health problem but also one with deep connections to lifestyle behaviors, socioeconomics, and public policy. Our team is motivated to apply data science to this socially significant issue, aiming to uncover insights that could guide public health initiatives and preventive care.

Adult obesity prevalence in the U.S. rose from 39.8% in 2015–2016 to 42.4% in 2017–2018 (CDC, 2021). Obesity is linked to chronic illnesses such as diabetes, hypertension, cardiovascular disorders, and certain cancers, placing a heavy burden on the healthcare system.

This project allows us to:

Work with real-world health data.

Apply feature engineering, model evaluation, and ensemble learning.

Gain practical experience in data management and teamwork.

❓ Research Questions

Can we build an accurate machine learning model to classify individuals as obese or not obese using demographic, dietary, and lifestyle data?

Which lifestyle or behavioral variables (e.g., physical activity, smoking, alcohol use, diet) have the strongest predictive impact?

Which machine learning model offers the best classification performance?

📂 Data

We use the NHANES 2005–2006 dataset from the ICPSR Repository (Study ID: 25504)
.

Relevant modules selected:

DS1: Demographics

DS13: Body Measurements

DS202: Alcohol Use

DS211: Diet Behavior and Nutrition

DS231: Physical Activity

Response Variable:

Obesity classification derived from BMI cutoffs (Obese vs. Not Obese).

⚙️ Approach
1. Data Management & Preparation

Merge datasets on the SEQN participant ID.

One-hot encode categorical variables.



2. Exploratory Data Analysis (EDA)

Summary statistics for all features.

Correlation matrices for numeric relationships.

Chi-square tests (categorical vs obesity status).

ANOVA tests (continuous features across BMI classes).

Visualizations: boxplots, histograms, bar charts.

3. Machine Learning Models

We will compare multiple models:

Logistic Regression (baseline, interpretable).

Support Vector Machine (SVM).

XGBoost Classifier (strong performance, feature importance).

Evaluation metrics:

Accuracy, Precision, Recall, F1-score, ROC-AUC.

Train/test split with cross-validation.

4. Ensemble Model

To satisfy project requirements, we will build a Voting Classifier Ensemble combining:

Logistic Regression

K-Nearest Neighbors (KNN)

SVM

Decision Tree

Both hard voting and soft voting will be tested to compare performance.

5. Visualization & Reporting

Confusion matrices to evaluate classification.

ROC curves to visualize thresholds.

Feature importance (XGBoost, Decision Tree).

Documented in Jupyter Notebook with markdown + plots.

✅ Project Feasibility

Dataset is large, structured, and public.

Tools: pandas, scikit-learn, matplotlib (available in class environment).

Focus limited to ~6 predictors for scope control.

Achievable within timeline.

👩‍💻 Roles & Responsibilities

Both team members will contribute equally to:

Data preparation & merging.

EDA & cleaning.

Model building & evaluation.

Documentation & final presentation.

🎯 Conclusion

This project aims to apply machine learning to predict obesity risk using NHANES survey data. By analyzing health, lifestyle, and demographic factors, we hope to:

Identify key predictors of obesity.

Build interpretable and accurate classification models.

Contribute insights useful for public health interventions.

📚 Citation

Centers for Disease Control and Prevention. “Adult Obesity Facts.” CDC, 19 July 2023.
https://www.cdc.gov/obesity/adult-obesity-facts/index.html
