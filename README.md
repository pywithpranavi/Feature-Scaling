# Feature-Scaling
Machine learning preprocessing technique: Feature Scaling using StandardScaler and MinMaxScaler.
## Project Overview
Feature Scaling is a data preprocessing technique used in machine learning to normalize the range of independent variables. It helps improve the performance and accuracy of machine learning algorithms.

## Objective
The objective of this project is to demonstrate how feature scaling works and how it prepares data for machine learning models.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab

## Feature Scaling Techniques
The following scaling techniques are implemented:

1. StandardScaler
2. MinMaxScaler

## Why Feature Scaling is Important
Feature scaling is important because many machine learning algorithms work better when features are on a similar scale. It prevents features with larger values from dominating the model.

## Example Code

from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()

X_scaled = scaler.fit_transform(X)

## Dataset
The dataset used in this project is the Social Network Ads dataset.

## Output
The dataset is transformed into a scaled format so that all features are within a similar range.

## Conclusion
Feature scaling is an essential preprocessing step in machine learning that helps improve model performance and training efficiency.
