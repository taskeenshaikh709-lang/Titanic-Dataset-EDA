Titanic Dataset Analysis – Data Science Internship

Author: Taskeen Shaikh
Internship: SkillMe – Data Science
Tools: Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

Project Overview

This project focuses on analysing the Titanic passenger dataset using Python. It is part of my Data Science internship at SkillMe, where I explore datasets, perform data cleaning, engineer features, and prepare data for machine learning.

Week 1 – Exploratory Data Analysis (EDA)

Objective: Explore the Titanic dataset and identify meaningful patterns.

Tasks Completed

- Loaded and explored the dataset using Pandas.
- Analysed missing values and data distributions.
- Studied survival rates by gender and passenger class.
- Created visualisations to understand passenger characteristics.
- Identified important trends in the dataset.

Key Findings

- Total passengers: 891
- Overall survival rate: 38.38%
- Female survival rate: 74.20%
- Male survival rate: 18.89%
- First-class survival rate: 62.96%

Week 2 – Data Cleaning and Feature Engineering

Objective: Prepare the dataset for further analysis and machine learning.

Tasks Completed

- Handled missing Age values using median imputation.
- Filled missing Embarked values using mode imputation.
- Dropped Cabin due to a high percentage of missing values.
- Created "family_size" using SibSp, Parch, and the passenger.
- Created "is_alone" to identify passengers travelling alone.
- Applied one-hot encoding to Sex and Embarked using Pandas.
- Used a boxplot and IQR method to identify Fare outliers.
- Retained Fare outliers because they may represent valid passenger fares.
- Exported the cleaned dataset as a CSV file.

Cleaning Results

- Original dataset: 891 rows × 12 columns
- Cleaned dataset: 891 rows × 16 columns
- Missing values after cleaning: 0

Project Files

- "Titanic_EDA.ipynb" – Week 1 EDA notebook
- "Titanic_Week2_Data_Cleaning.ipynb" – Week 2 cleaning and feature engineering notebook
- "titanic_clean.csv" – Cleaned dataset
- "08_fare_outliers.png" – Fare outlier visualisation

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab
- GitHub

Learning Outcomes

Through this project, I gained practical experience in:

- Data exploration and analysis
- Handling missing values
- Feature engineering
- Categorical data encoding
- Outlier detection
- Data visualisation
- Exporting cleaned datasets

Project Status

- Week 1: Completed and Approved
- Week 2: Completed
- Week 3: Upcoming – Prediction Model using Scikit-learn
- Week 4: Upcoming – Streamlit Dashboard

---

Thank you for visiting my project!
