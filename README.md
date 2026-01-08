# froud-detection
Title: End-to-End Fraud Detection System with 99.8% Accuracy & High Recall

Project Overview: In this project, I developed a machine learning pipeline to detect fraudulent credit card transactions. The primary challenge was the extreme class imbalance (only 0.173% fraud cases).

How I Achieved These Results:

Data Balancing: Leveraged SMOTE to generate synthetic training examples, preventing the model from being biased toward legitimate transactions.

Feature Engineering: Scaled the 'Amount' feature using StandardScaler to ensure the Random Forest model treats all variables equally.

Model Performance: Achieved an outstanding F1-Score of 0.99 for both classes.

Result Analysis: As shown in the Confusion Matrix, the model successfully captured 55,818 fraud cases with minimal false negatives.

Tech Stack: Python, Scikit-learn, Imbalanced-learn, Pandas, Seaborn.
