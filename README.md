# Predictive Modeling Using Machine Learning

## Project Overview

This project demonstrates a complete machine learning workflow using Python and Scikit-learn. The objective is to predict the **Rating text** from the given dataset by training and evaluating two supervised learning models: **Decision Tree** and **Random Forest**.

The project covers data preprocessing, feature encoding, model training, evaluation, and visualization of results.

---

## Objectives

* Load and preprocess the dataset.
* Handle missing values.
* Encode categorical variables.
* Split the data into training and testing sets.
* Train Decision Tree and Random Forest classifiers.
* Evaluate model performance using multiple metrics.
* Visualize the Confusion Matrix.
* Generate ROC Curve for binary classification datasets.

---

## Technologies Used

* Python 3.x
* Pandas
* Matplotlib
* Scikit-learn

---

## Libraries Required

Install the required libraries before running the project:

```bash
pip install pandas matplotlib scikit-learn
```

---

## Dataset

The dataset is loaded from a CSV file:

```text
dataset1.csv
```

Update the dataset path in the code according to your system if necessary.

---

## Workflow

### 1. Data Loading

* Reads the dataset using Pandas.
* Displays dataset shape and column names.

### 2. Data Preprocessing

* Missing numerical values are replaced with the median.
* Missing categorical values are replaced with the mode.
* Removes rows with missing target values.

### 3. Feature Engineering

* Separates features (X) and target (y).
* Encodes categorical variables using LabelEncoder.
* Encodes the target labels.

### 4. Data Splitting

* Splits the dataset into:

  * 80% Training Data
  * 20% Testing Data

### 5. Model Training

Two machine learning models are trained:

* Decision Tree Classifier
* Random Forest Classifier

### 6. Model Evaluation

The following evaluation metrics are used:

* Accuracy Score
* Classification Report
* Confusion Matrix
* ROC Curve (only for binary classification)

---

## Output

The program displays:

* Dataset information
* Decision Tree Accuracy
* Random Forest Accuracy
* Classification Report
* Confusion Matrix
* ROC Curve (if applicable)

---

## Expected Outcome

After executing the project, users will be able to:

* Understand the complete machine learning pipeline.
* Compare Decision Tree and Random Forest performance.
* Interpret classification metrics.
* Visualize prediction performance using confusion matrices and ROC curves.

---

## Project Structure

```
Project Folder/
│
├── dataset1.csv
├── predictive_model.py
├── README.md
```

---

## Future Enhancements

* Hyperparameter tuning using GridSearchCV.
* Cross-validation for better model evaluation.
* Feature importance visualization.
* Support for additional machine learning algorithms.
* Model saving and loading using Joblib or Pickle.

---

## Conclusion

This project provides a practical implementation of supervised machine learning for classification tasks. It demonstrates data preprocessing, feature encoding, model building, evaluation, and visualization using Scikit-learn, making it suitable for beginners and intermediate learners interested in predictive analytics.

---

**Author:** Shaik Malin
