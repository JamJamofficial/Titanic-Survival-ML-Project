# Titanic Survival Prediction

Based on a YouTube tutorial: [Watch Here](youtube.com/watch?v=SW0YGA9d8y8)

This project uses the Titanic dataset (from Kaggle) to predict passenger survival using a K-Nearest Neighbors (KNN) classifier. It includes data preprocessing, feature engineering, hyperparameter tuning, and evaluation with a confusion matrix.

## Requirements

- Python 3.8 or higher
- pandas
- scikit-learn
- seaborn
- matplotlib

## Features

- Cleans and preprocesses the Titanic dataset:

- Drops irrelevant columns (PassengerId, Name, Ticket, Cabin)

- Handles missing values (fills Embarked, imputes Age by class median)

- Encodes Sex numerically

- Creates new features (FamilySize, IsAlone, FareBin, AgeBin)

- Splits data into training and testing sets

## Example Output

Accuracy: 83.15%
Confusion Matrix:
[[118  15]]

## Confusion Matrix Heatmap

Rows → True values

## Notes

You can adjust train/test split and hyperparameter ranges in the main script (e.g., `titanic_knn.py`).

Replace "titanic.csv" with any Titanic dataset variant (must include columns like Pclass, Sex, Age, Fare, Embarked, SibSp, Parch).

Replace "titanic.csv" with any Titanic dataset variant. 
Minimum required columns for compatibility: Pclass, Sex, Age, Fare, Embarked, SibSp, Parch, Survived.

### 🔗 Let's talk 

📸 <a href="https://www.linktr.ee/jamjam_official">Socials</a>
📧 jamjamofficial@email.com