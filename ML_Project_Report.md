# Student Academic Performance Prediction System

## 1. Project Overview

This project uses Machine Learning to predict whether a student is likely to Pass or Fail based on academic information.

It is a **classification problem** because the model predicts two categories: Pass and Fail.

## 2. Dataset Information

- **Dataset:** UCI Student Performance Dataset
- **Original dataset:** 395 records
- **Selected records:** 150
- **Records after cleaning:** 143
- **Target column:** `result`

The target was created using the final mathematics grade (`G3`):
- Pass: G3 greater than or equal to 10.
- Fail: G3 below 10.

The `G3` column was not used as an input feature.

Dataset source: https://archive.ics.uci.edu/dataset/320/student+performance

## 3. Input Features

| Feature | Description |
|---|---|
| studytime | Weekly study time category |
| absences | Number of school absences |
| G1 | First-period grade |
| G2 | Second-period grade |

## 4. Data Preprocessing

The dataset was loaded and inspected using Pandas.

The following checks were performed:
- Checked the dataset shape and data types.
- Checked for missing values.
- Checked for duplicate records.
- Removed 7 duplicate records.
- Confirmed that the cleaned dataset contained 143 records.

Preprocessing helps improve data quality and prepares the dataset for Machine Learning.

## 5. Data Analysis and Visualization

Three visualizations were created:

1. **Pass/Fail distribution:** 95 students passed and 48 failed. This shows that the dataset contains more students who passed.
2. **G2 grade distribution:** A histogram was used to examine how second-period grades are distributed.
3. **Average G2 by result:** Students who passed had an average G2 grade of approximately 12.81, while students who failed had an average of approximately 6.83.

Numerical summary statistics were also examined using Pandas `describe()`.

## 6. Machine Learning Model

The project uses a **Decision Tree Classifier**.

This algorithm was selected because it is suitable for classification and its decisions can be interpreted.

Model settings:
- Algorithm: Decision Tree Classifier
- Maximum depth: 3
- Class weight: Balanced
- Random state: 42
- Training/testing split: 80% / 20%

The dataset was divided into:
- Training records: 114
- Testing records: 29

## 7. Model Evaluation

The model achieved the following results:

| Metric | Result |
|---|---:|
| Accuracy | 89.66% |
| Fail precision | 81.82% |
| Fail recall | 90.00% |
| Fail F1-score | 86% |

### Confusion Matrix

| Actual / Predicted | Fail | Pass |
|---|---:|---:|
| Fail | 9 | 1 |
| Pass | 2 | 17 |

The model correctly identified 9 out of 10 students who actually failed and 17 out of 19 students who actually passed.

The Fail recall of 90% means the model identified 90% of the students who actually failed in the test set.

## 8. Limitations

1. The dataset contains only 143 records after cleaning, so it may not represent all students.
2. The model uses only four input features and does not consider every factor affecting academic performance.
3. The model may perform differently when used with students from other schools.
4. Predictions can be incorrect.

Schools should not use this model as the only basis for important decisions about students. Teachers should also consider individual circumstances and actual academic progress.

## 9. Conclusion

The project demonstrates how Machine Learning can be used to predict student academic results through classification.

The Decision Tree Classifier achieved 89.66% accuracy on the test dataset. The model can support early identification of students who may need additional academic support, but its predictions should not replace teachers' professional judgment.

## 10. AI Assistance Disclosure

AI tools were used for guidance, explanations, debugging, and reviewing parts of the project. The project was tested and reviewed by the student.
