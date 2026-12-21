# EduPredict AI

Predicting students' math scores with machine learning, and finding which factors go with higher results.

## Results

Three regression models were trained on 80% of the data and tested on the other 20%.

| Model | R² | MAE (scaled) | RMSE (scaled) |
|---|---|---|---|
| **XGBoost** | **0.863** | **0.223** | **0.288** |
| Decision Tree | 0.843 | 0.250 | 0.309 |
| Random Forest | 0.830 | 0.253 | 0.322 |

XGBoost performed best and explained about 86% of the variation in math scores.

The models use reading and writing scores as inputs. These are closely related to math scores, so they account for much of the accuracy.

## What the data shows

- Students who completed the test preparation course had a higher median math score.
- Median math scores were higher for students whose parents had a bachelor's or master's degree.
- Math, reading and writing scores are strongly correlated with each other.

## Data

The Students Performance in Exams dataset: 1,000 students and 8 columns, with no missing values. It covers gender, race/ethnicity group, parental education, lunch type, test preparation, and math, reading and writing scores.

## Method

1. Explored the data with charts of score distributions and group differences
2. Converted text columns to numbers with one-hot encoding
3. Scaled the numeric columns with RobustScaler, which is less affected by outliers
4. Trained and compared the three models on R², MAE and RMSE

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, Matplotlib, Seaborn

## Files

- `project.ipynb`: the full notebook with code, charts and results

To run it, place `StudentsPerformance.csv` in the same folder. The dataset is not included in this repository.
