# Predicting Student Performance Using Machine Learning

A machine learning approach to analyze, predict, and gain actionable insights into student academic performance based on demographic, socioeconomic, and educational background factors.

---

##  Project Overview

Educational institutions often seek ways to identify students who may need additional support early in their academic journey. This project leverages machine learning regression techniques to predict student performance in core subjects (**Math**, **Reading**, and **Writing**) based on several non-academic attributes.

By systematically evaluating multiple regression algorithms, this project aims to identify the most accurate modeling approach while providing clear insights into which demographic and socioeconomic factors most strongly influence student achievement.

---

##  Dataset Overview

The model is built on the **Students Performance in Exams** dataset (`StudentsPerformance.csv`), consisting of **1,000 records** and **8 attributes**:

### Features
* **Categorical Features (5)**:
  * `gender`: Female / Male
  * `race/ethnicity`: Group A, B, C, D, E
  * `parental level of education`: Some High School, High School, Some College, Associate's Degree, Bachelor's Degree, Master's Degree
  * `lunch`: Standard / Free or Reduced
  * `test preparation course`: None / Completed
* **Numerical / Target Variables (3)**:
  * `math score`: Student score in Mathematics (0–100)
  * `reading score`: Student score in Reading (17–100)
  * `writing score`: Student score in Writing (10–100)

---

##  Technologies & Tools

* **Programming Language**: Python 3.x
* **Data Processing & Analysis**: `pandas`, `numpy`
* **Data Visualization**: `matplotlib`, `seaborn`
* **Machine Learning & Pipeline**: `scikit-learn`, `XGBoost`

---

##  Project Architecture & Pipeline
