# Employee Attrition Prediction

## Project Overview

Employee attrition is one of the major challenges faced by organizations. This project uses Data Analytics and Machine Learning techniques to analyze employee data, identify the factors contributing to attrition, and predict whether an employee is likely to leave the organization.

The project helps HR teams make data-driven decisions to improve employee retention and workforce planning.

---

## Objectives

- Analyze employee attrition patterns and trends.
- Perform data cleaning and preprocessing.
- Explore relationships between employee characteristics and attrition.
- Build and compare machine learning models for attrition prediction.
- Identify the most influential factors affecting employee turnover.
- Provide actionable insights for employee retention.

---

## Dataset Features

The dataset contains employee-related information such as:

- Age
- Gender
- Department
- Job Role
- Education
- Monthly Income
- Years at Company
- Job Satisfaction
- Work-Life Balance
- Overtime
- Performance Rating
- Attrition (Target Variable)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Collection
- Loaded the employee dataset.
- Examined dataset structure and attributes.

### 2. Data Cleaning
- Handled missing values.
- Removed duplicate records.
- Converted categorical variables into numerical format.

### 3. Exploratory Data Analysis (EDA)
- Attrition distribution analysis.
- Department-wise attrition trends.
- Income and attrition relationship.
- Job satisfaction analysis.
- Correlation analysis among variables.

### 4. Feature Engineering
- Feature selection.
- Data transformation and encoding.
- Scaling numerical variables.

### 5. Model Development
Machine Learning models used:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Support Vector Machine (SVM)

### 6. Model Evaluation
Models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1 Score
- Confusion Matrix
- ROC-AUC Score

---

## Results

The machine learning model successfully predicts employee attrition and highlights the key factors influencing employee turnover.

Important factors identified include:

- Overtime
- Monthly Income
- Job Satisfaction
- Years at Company
- Work-Life Balance

---

## How to Run

### Clone the Repository

```bash
git clone https://github.com/your-username/Employee_Attrition_Prediction.git
```

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

### Open the Project Notebook

```text
employee_attrition_prediction.ipynb
```

Run all cells to reproduce the analysis and prediction results.

---

## Business Impact

This project can help organizations:

- Reduce employee turnover.
- Improve workforce retention strategies.
- Enhance employee satisfaction.
- Support HR decision-making with predictive analytics.

---

## Future Improvements

- Hyperparameter tuning.
- Deployment using Flask or Streamlit.
- Real-time attrition prediction dashboard.
- Integration with HR management systems.

---

## Author

**Pratap Kumar Mishra**

---

## License

This project is developed for educational, research, and internship purposes.
