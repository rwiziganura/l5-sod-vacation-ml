# Student Academic Performance Prediction System

## 1. Introduction
This project uses machine learning to predict students' final academic grades based on their study time, school absences and previous examination results.

## 2. Dataset
- Dataset: UCI Student Performance Dataset
- File: student-mat.csv
- Total records: 395
- Total columns: 33
- Input features: studytime, absences, G1, G2
- Target variable: G3

## 3. Data Preparation
The dataset was loaded using Pandas. Four input features were selected, and G3 was used as the target variable. The data was divided into 80% training data and 20% testing data.

## 4. Machine Learning Algorithm
Linear Regression was used to train the prediction model.

## 5. Model Evaluation

| Metric | Result |
|---|---:|
| MAE | 1.31 |
| MSE | 4.18 |
| RMSE | 2.04 |
| R² Score | 0.80 |

## 6. Results
The model achieved an R² score of 0.80, meaning it explains approximately 80% of the variation in final grades in the test dataset. The mean absolute error was 1.31 grade points.

## 7. Conclusion
The project demonstrates how machine learning can use historical student academic information to predict final examination grades. The model achieved promising results on the test dataset.

## 8. Technologies Used
- Python
- Pandas
- Scikit-learn
- NumPy
- Matplotlib
- Google Colab
