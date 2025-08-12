# **Random Forest Model for User Behavior Prediction 🌲**
## **Project Overview**

This project focuses on developing a robust machine learning model to predict user behavior from a complex, imbalanced dataset. The goal was to build a model that not only achieves a high prediction score but also provides actionable insights into the key factors driving user behavior. A Random Forest Classifier was selected for its superior performance and ability to handle imbalanced data, ultimately outperforming a baseline Decision Tree model.

## **Dataset**

Size: 4,612 records with 15 features.

Class Distribution: Highly imbalanced, with 70% of the data belonging to class 0 and 30% to class 1. This imbalance required careful handling and the use of specific performance metrics.

## **Methodology**
**Exploratory Data Analysis (EDA):** Initial analysis was performed to understand the dataset's structure, identify data types, and check for missing values.

**Model Selection:** A Decision Tree Classifier was initially used as a baseline model. Its limitations with imbalanced data and tendency to overfit prompted the use of a more powerful Random Forest Classifier.

**Hyperparameter Tuning:** A systematic two-step tuning process was implemented:

**Randomized Search:** Used a wide search space to efficiently find the optimal region for hyperparameters.

**Grid Search:** Performed a focused, fine-grained search around the best parameters identified by the randomized search to pinpoint the optimal model configuration.

**Class Imbalance Handling:** The class_weight parameter was used to address the class imbalance, ensuring the model did not ignore the minority class. The F1-score was chosen as the primary evaluation metric because it provides a more accurate measure of performance on imbalanced data than simple accuracy.

**Model Evaluation:** The final model's performance was evaluated on a held-out test set to ensure its predictions generalize to new, unseen data.

## **Key Results**
The final, tuned Random Forest model successfully predicted user behavior with a strong performance on the imbalanced dataset.

**Final F1-score:** 0.757 on the test set.

**Overfitting Prevention:** The model demonstrated strong generalization with a minimal gap between its training and test F1-scores.

## **Feature Importances**
The analysis of feature importances provided valuable insights into the most influential factors:

1. time spent on website

2. first interaction type

3. profile completion Medium

These insights can be used to guide business decisions and focus efforts on the most impactful aspects of the user journey.

## **Technologies Used**
Python

Pandas

NumPy

Scikit-learn

Matplotlib
