# Parkinsson_disease
Parkinsson_disease
Dataset Overview
The dataset contains biomedical voice measurements from individuals with and without Parkinson’s disease. The target variable status indicates whether a person is healthy (0) or has Parkinson’s (1).
Exploratory Findings
- No missing values were found.
- Features like MDVP:Fo(Hz), Jitter(%), Shimmer, and HNR show clear distribution differences between healthy and Parkinson’s patients.
- Correlation heatmap shows strong relationships among several vocal frequency and amplitude features.
- The dataset is imbalanced, with more Parkinson’s cases than healthy ones.
Modeling Approach
- Applied SMOTE to balance the classes.
- Scaled features using MinMaxScaler.
- Performed RFE with Logistic Regression to select top 10 features.
- Trained a Random Forest Classifier with balanced class weights
Evaluation Metrics
- Confusion matrix indicates good separation between Parkinson’s and healthy individuals.

