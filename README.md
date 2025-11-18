# Elevate_Labs_Task_4
This project focuses on building a binary classification model using Logistic Regression.
The goal is to understand the workflow of ML classification: data preprocessing, model training, evaluation, and interpretation.

📂 Dataset

Breast Cancer Wisconsin (Diagnostic) Dataset
Source: UCI Machine Learning Repository

Target:

M = Malignant (1)

B = Benign (0)

Total Samples: 569

Features: 30 numeric features

🧹 Data Preprocessing

✔ Dropped unnecessary columns (id, Unnamed: 32)
✔ Converted diagnosis labels into numeric (M → 1, B → 0)
✔ Standardized dataset using StandardScaler
✔ Train-Test split: 80% Training, 20% Testing

🧠 Model Used
Logistic Regression

Suitable for binary classification

Uses sigmoid function to map values between 0 and 1

Decision threshold default is 0.5, but can be tuned

🛠️ Tech Stack

Python

NumPy

Pandas

Scikit-learn

Matplotlib

Seaborn

📊 Model Evaluation Metrics
✔ 1. Confusion Matrix

Shows True Positive, True Negative, False Positive, False Negative.

✔ 2. Precision, Recall & F1-Score

Precision – Out of predicted positives, how many are actually positive

Recall – Out of actual positives, how many were detected

F1-score – Harmonic mean of precision & recall

✔ 3. ROC Curve & AUC

ROC plots TPR vs FPR

AUC measures overall performance (higher = better)

📈 Visualizations Included

Correlation Heatmap

Confusion Matrix

ROC Curve

Sigmoid Function Curve

🔍 Sigmoid Function Explanation

The logistic regression model uses the sigmoid function:

𝜎
(
𝑧
)
=
1
1
+
𝑒
−
𝑧
σ(z)=
1+e
−z
1
	​


This function converts any value into a probability between 0 and 1, which is used to classify the output.
