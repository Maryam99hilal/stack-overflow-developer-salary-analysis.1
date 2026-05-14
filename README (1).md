# Stack Overflow Developer Salary Analysis

## Project Overview
In this project, I analyzed Stack Overflow Developer Survey data to explore the factors that influence developer salaries. The goal was to answer several business questions related to salary distribution, education level, remote work, and professional coding experience, and to build a machine learning model to predict salary.

This project follows the data science process:
1. Business Understanding
2. Data Understanding
3. Data Preparation
4. Data Analysis
5. Modeling
6. Conclusion

## Business Questions
The analysis focuses on the following questions:

1. What does the salary distribution look like?
2. How does education level affect salary?
3. How does remote work affect salary?
4. What is the relationship between professional coding experience and salary?
5. Can salary be predicted using selected features?

## Dataset
The dataset used in this project comes from the Stack Overflow Developer Survey. It contains information about developers’ salaries, education, work style, experience, and other professional characteristics.

For this analysis, the following columns were selected:
- `ConvertedCompYearly`
- `Country`
- `EdLevel`
- `YearsCodePro`
- `RemoteWork`
- `Employment`
- `JobSat`

## Files in this Repository
This repository should contain:

- `Stack_Overflow_Developer_Salary_Analysis.ipynb` — the Jupyter notebook containing the full analysis
- `Data.CSV` — the dataset used in the project
- `README.md` — project documentation

## Data Preparation
The following data cleaning and preparation steps were performed:

- Selected the relevant columns for analysis
- Removed rows with missing salary values
- Removed rows with missing values in `YearsCodePro` and `RemoteWork`
- Converted `YearsCodePro` values such as:
  - `"Less than 1 year"` to `0.5`
  - `"More than 50 years"` to `51`
- Converted `YearsCodePro` to numeric format
- Removed salary outliers using the IQR method
- Created a cleaned dataset for analysis and modeling

## Summary of Findings

### 1. Salary Distribution
The salary distribution is right-skewed, meaning most developers earn in the lower-to-middle salary range, while a smaller number earn very high salaries.

### 2. Salary by Education Level
Higher education levels generally correspond to higher salaries, although there is overlap between categories.

### 3. Salary by Remote Work
Remote workers had the highest average salary, followed by hybrid workers, while in-person workers had the lowest average salary.

Average salaries:
- Remote: 87,073.75
- Hybrid: 75,853.21
- In-person: 59,895.85

### 4. Salary vs Professional Coding Experience
There is a positive relationship between professional coding experience and salary. In general, salary tends to increase as years of professional coding experience increase.

### 5. Salary Prediction Model
A Random Forest Regressor was used to predict salary based on selected features. Categorical variables were one-hot encoded before training the model.

#### Model Performance
- **R² Score:** 0.478
- **RMSE:** 38788.69

This indicates moderate predictive performance. The model is useful for identifying important factors related to salary, but it is not highly precise for exact salary prediction.

#### Important Features
Some of the most important features in the model included:
- `Country_United States of America`
- `YearsCodePro`
- `RemoteWork_Remote`
- Employment type indicators
- Education level indicators
- `Country_Switzerland`
- `Country_United Kingdom of Great Britain and Northern Ireland`

## Libraries Used
The following Python libraries were used in this project:

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn

## How to Run the Project
To run this project locally:

1. Download or clone this repository.
2. Make sure `Data.CSV` is in the same folder as the notebook.
3. Open the notebook in Jupyter Notebook or JupyterLab.
4. Run the cells from top to bottom.

## Blog Post
The blog post for this project can be found here:

[Add your blog post link here]

## Acknowledgements
This project was completed as part of the Udacity Data Science program using Stack Overflow Developer Survey data.
