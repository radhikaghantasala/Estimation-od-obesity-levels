# Estimation-od-obesity-levels
# Estimation of Obesity Levels Based on Eating Habits and Physical Condition

## 📌 Project Overview

This project focuses on analysing and predicting obesity levels using Machine Learning and Predictive Analytics.

The project uses the **Estimation of Obesity Levels Based on Eating Habits and Physical Condition** dataset from the UCI Machine Learning Repository.

It analyses how physical characteristics, eating habits and lifestyle factors are related to obesity. Different Machine Learning algorithms are implemented to predict body weight and classify individuals into different obesity categories.

## 🎯 Objectives

- Understand the dataset using Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Analyse missing values, duplicate records and data distributions.
- Study relationships between numerical features using correlation analysis.
- Predict weight using Regression algorithms.
- Classify obesity levels using Classification algorithms.
- Compare the performance of different Machine Learning models.
- Evaluate models using suitable performance metrics.

## 📂 Dataset Information

- **Dataset Name:** Estimation of Obesity Levels Based on Eating Habits and Physical Condition
- **Source:** UCI Machine Learning Repository
- **Total Records:** 2,111
- **Input Features:** 17
- **Target Variable:** NObeyesdad
- **Data Types:** Numerical and Categorical

### Important Features

| Feature | Description |
|---|---|
| Age | Age of the individual |
| Gender | Gender of the individual |
| Height | Height in metres |
| Weight | Weight in kilograms |
| FCVC | Frequency of vegetable consumption |
| NCP | Number of main meals |
| CH2O | Daily water consumption |
| FAF | Physical activity frequency |
| TUE | Time using technology devices |
| FAVC | Frequent consumption of high-calorie food |
| CAEC | Eating between meals |
| CALC | Alcohol consumption frequency |
| NObeyesdad | Obesity category |

### Obesity Categories

1. Insufficient Weight
2. Normal Weight
3. Overweight Level I
4. Overweight Level II
5. Obesity Type I
6. Obesity Type II
7. Obesity Type III

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels

## 🔍 Project Workflow

### 1. Data Collection
Collected the obesity dataset from the UCI Machine Learning Repository.

### 2. Data Exploration
- Checked dataset shape.
- Examined column names and data types.
- Generated descriptive statistics.
- Checked missing values.
- Identified duplicate records.

### 3. Data Preprocessing
- Removed duplicate records.
- Separated numerical and categorical features.
- Applied categorical encoding.
- Used feature scaling where required.
- Divided data into training and testing sets (80:20).

### 4. Exploratory Data Analysis (EDA)

The following visualizations were created:

- Obesity Category Distribution
- Age Distribution
- Height vs Weight Scatter Plot
- BMI by Obesity Category
- Correlation Heatmap

### 5. Regression Models

The following algorithms were implemented to predict weight:

- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression
- Ordinary Least Squares (OLS) Regression

### 6. Classification Models

The following algorithms were used to predict obesity categories:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
- Decision Tree
- Support Vector Machine (SVM)

### 7. Model Evaluation

**Regression Metrics:**
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

**Classification Metrics:**
- Accuracy
- Precision
- Recall
- F1-Score
- Log Loss
- ROC-AUC
- Confusion Matrix

## 📊 Results

### Regression Results

Multiple Linear Regression performed better among the three regression models based on the recorded test results.

| Model | MAE | R² Score |
|---|---:|---:|
| Simple Linear Regression | 19.37 | 0.2286 |
| Multiple Linear Regression | 17.24 | 0.3793 |
| Polynomial Regression | 19.57 | 0.2259 |

### Classification Results

The Decision Tree classifier achieved the highest accuracy among the four models in the notebook's comparative evaluation.

| Model | Accuracy |
|---|---:|
| KNN | 82.30% |
| Naive Bayes | 65.55% |
| Decision Tree | 96.89% |
| SVM | 88.28% |

**Best Performing Model:** Decision Tree Classifier (96.89% accuracy).

## 📁 Project Structure

```text
Obesity-Level-Prediction/
│
├── Estimation of Obesity Levels Based on
│   Eating Habits and Physical Condition.ipynb
│
├── ObesityDataSet.csv
│
├── obesity Report.pdf
│
└── README.md
```

## ⚙️ Installation and Execution

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-link>
```

### Step 2: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels
```

### Step 3: Download the Dataset

Download the dataset from the UCI Machine Learning Repository and place `ObesityDataSet.csv` in your project folder.

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Run the Project

Open the project `.ipynb` file and execute the notebook cells one by one.

**Note:** Update the dataset file path in the notebook according to your system.

## ✅ Conclusion

This project demonstrates how Machine Learning techniques can be used to analyse obesity-related data and predict obesity categories based on physical characteristics and lifestyle factors.

Exploratory Data Analysis helped identify patterns in age, weight, height, BMI and eating habits. Different regression and classification algorithms were implemented and compared.

The Decision Tree classifier achieved the highest accuracy of 96.89% in the notebook's classification comparison.

This project provides an understanding of how Predictive Analytics can support obesity-related data analysis and general health awareness. The predictions are for educational purposes and should not be considered a medical diagnosis.

## 🚀 Future Scope

- Include larger datasets from different populations.
- Explore advanced algorithms such as Random Forest and XGBoost.
- Perform hyperparameter tuning and cross-validation.
- Develop a web-based obesity prediction application.
- Include additional health-related features.

## 👩‍💻 Author

**Ghantasala Radhika**

B.Tech – Computer Science and Engineering

Lovely Professional University

## 📜 License

This project is created for educational and academic purposes.
