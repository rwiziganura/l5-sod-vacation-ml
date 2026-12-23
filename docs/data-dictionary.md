# Data Dictionary

## Dataset Description

The dataset contains academic information used to predict whether a student passes or fails.

| Column | Data Type | Description | Role |
|---|---|---|---|
| studytime | Integer | Weekly study time category | Input |
| absences | Integer | Number of school absences | Input |
| G1 | Integer | First-period grade | Input |
| G2 | Integer | Second-period grade | Input |
| result | Text | Student's final result: Pass or Fail | Target |

## Target Creation

The `result` column was created from the original final mathematics grade (`G3`).

- Pass: G3 is greater than or equal to 10.
- Fail: G3 is below 10.

The original `G3` column is not included as an input feature to prevent target leakage.

## Dataset Cleaning

- Original selected records: 150
- Duplicate records removed: 7
- Final records: 143
- Missing values: 0

## Machine Learning Task

This dataset is used for binary classification. The model predicts either Pass or Fail.
