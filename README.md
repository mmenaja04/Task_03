# Task 03 – Train and Evaluate Baseline Models

## Project Overview
This project focuses on building and evaluating baseline machine learning models for a simulated customer churn dataset.

The objective is to compare a manually implemented Logistic Regression model with a Majority Class baseline and evaluate their performance using classification metrics.

**Note:** The dataset is synthetic and intended only for educational practice.

## Dataset Information
- Total records: 160
- Original features: 6
- Working dataset columns: 7
- Target variable: `churn`
- 0 = Customer stayed
- 1 = Customer churned

## Tools and Technologies
- Python 3.13
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib

## Project Workflow

1. Loaded the prepared customer churn dataset.
2. Separated input features and target variable.
3. Split the dataset into training and testing sets (80:20).
4. Standardized numerical features using training data statistics.
5. Converted categorical contract values using one-hot encoding.
6. Implemented Logistic Regression manually using gradient descent.
7. Created a Majority Class baseline.
8. Evaluated both models using classification metrics.
9. Performed three validation tests.
10. Saved the model metrics and validation results.

## Dataset Split

| Dataset | Records |
|---|---:|
| Training | 129 |
| Testing | 31 |
| Total | 160 |

The split preserved the churn class distribution.

## Models Evaluated

### 1. Logistic Regression
A Logistic Regression classifier was implemented manually using NumPy and gradient descent.

### 2. Majority Class Baseline
The baseline predicts the most frequent class in the training dataset for every test record.

The majority class was 0 (customer stayed).

## Model Evaluation Results

| Metric | Logistic Regression | Majority Baseline |
|---|---:|---:|
| Accuracy | 80.65% | 80.65% |
| Precision | 0.00 | 0.00 |
| Recall | 0.00 | 0.00 |
| F1-score | 0.00 | 0.00 |

### Results Interpretation
Both models achieved the same accuracy of 80.65%.

However, neither model identified any churned customers. Both models had zero precision, recall and F1-score.

This demonstrates that accuracy alone is not sufficient for evaluating classification models, especially when the dataset has an imbalanced target distribution.

## Validation Results

Three validation test cases were performed:

| Test ID | Test Case | Expected Result | Status |
|---|---|---|---|
| T01 | Normal input | Valid dataset accepted | PASS |
| T02 | Empty input | Empty dataset detected | PASS |
| T03 | Invalid churn value | Invalid value detected | PASS |

**Validation Summary:** 3 out of 3 tests passed.

## Project Files

- `Task_03_Train_Baseline_Models.ipynb` – Model training and evaluation notebook.
- `model-metrics.csv` – Model performance comparison.
- `validation-results.csv` – Validation test results.
- `working-output.csv` – Prepared working dataset.

## Assumptions and Limitations

- The dataset is synthetic and used only for educational purposes.
- The target variable is binary.
- The dataset contains relatively few records.
- The Logistic Regression implementation uses manually written gradient descent.
- Both models predicted the majority class for every test record.
- The models are not suitable for real-world customer churn decisions without further development and testing.

## Conclusion

This task provided practical experience in splitting datasets, preprocessing features, implementing Logistic Regression, establishing a baseline model and evaluating classification performance.

The comparison showed that Logistic Regression did not outperform the Majority Class baseline on
