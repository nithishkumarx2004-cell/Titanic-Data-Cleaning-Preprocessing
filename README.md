# Titanic-Data-Cleaning-Preprocessing
A beginner-friendly Data Cleaning and Preprocessing project using Python, Pandas, NumPy, Matplotlib, Seaborn, and Scikit-learn. Includes missing value handling, categorical encoding, feature engineering, outlier detection, normalization, standardization, and preparation of data for Machine Learning using the Titanic dataset.


# Titanic Dataset – Data Cleaning and Preprocessing

## 📌 Project Overview

This project focuses on cleaning and preprocessing the Titanic dataset using Python and popular data science libraries.

The main objective is to understand how to prepare raw data for Machine Learning by handling missing values, encoding categorical variables, detecting outliers, and scaling numerical features.

## 🎯 Project Objectives

- Explore and understand the dataset.
- Identify and handle missing values.
- Perform categorical data encoding.
- Detect outliers using statistical methods.
- Apply normalization and standardization.
- Perform feature engineering.
- Prepare clean data for Machine Learning.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📂 Dataset Information

**Dataset:** Titanic Dataset

The dataset contains 891 passenger records and 12 columns.

Important columns include:

| Column | Description |
|---|---|
| PassengerId | Unique passenger ID |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Passenger class |
| Name | Passenger name |
| Sex | Gender |
| Age | Passenger age |
| SibSp | Siblings/spouses aboard |
| Parch | Parents/children aboard |
| Ticket | Ticket number |
| Fare | Ticket fare |
| Cabin | Cabin number |
| Embarked | Port of embarkation |

## 🔄 Project Workflow

### 1. Data Loading and Exploration
- Imported the dataset using Pandas.
- Examined the first and last records.
- Checked dataset shape and column names.
- Examined data types and statistical summaries.
- Identified duplicate records and missing values.

### 2. Missing Value Handling
- Used median imputation for Age.
- Used mode imputation for Embarked.
- Extracted deck information from Cabin.
- Handled missing categorical information.

### 3. Exploratory Data Analysis (EDA)
- Analyzed passenger survival distribution.
- Compared survival by gender.
- Compared survival by passenger class.
- Visualized age and fare distributions.
- Used charts and heatmaps to understand patterns.

### 4. Feature Engineering
Created additional features:
- FamilySize
- IsAlone
- Title
- Deck

### 5. Categorical Encoding
- Identified categorical variables.
- Applied One-Hot Encoding.
- Prepared categorical features for Machine Learning.

### 6. Outlier Detection
- Used boxplots to visualize outliers.
- Applied the Interquartile Range (IQR) method.
- Examined extreme values.
- Retained genuine observations unless treatment was justified.

### 7. Feature Scaling
- Applied MinMaxScaler for normalization.
- Applied StandardScaler for standardization.
- Compared original and transformed numerical features.

### 8. Train-Test Split and Preprocessing
- Separated independent and dependent variables.
- Used an 80:20 train-test split.
- Applied SimpleImputer.
- Used OneHotEncoder.
- Used StandardScaler.
- Combined transformations using ColumnTransformer and Pipeline.
- Avoided data leakage by fitting transformations only on training data.

## 📁 Project Structure

```text
Titanic-Data-Cleaning-Preprocessing/
│
├── data/
│   └── Titanic-Dataset.csv
│
├── notebooks/
│   └── Titanic_Data_Cleaning.ipynb
│
├── outputs/
│   ├── X_train_processed.csv
│   ├── X_test_processed.csv
│   ├── y_train.csv
│   └── y_test.csv
│
├── README.md
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### Step 1: Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Titanic-Data-Cleaning-Preprocessing.git
```

### Step 2: Navigate to the project folder

```bash
cd Titanic-Data-Cleaning-Preprocessing
```

### Step 3: Install required libraries

```bash
pip install -r requirements.txt
```

### Step 4: Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

`notebooks/Titanic_Data_Cleaning.ipynb`

## 📊 Key Learnings

Through this project, I learned:

- How to explore and understand raw datasets.
- How to identify and handle missing values.
- How to encode categorical variables.
- How to detect outliers using the IQR method.
- How to perform feature engineering.
- How to apply normalization and standardization.
- How to build preprocessing pipelines using Scikit-learn.
- How to prevent data leakage during preprocessing.

## 🏁 Conclusion

This project demonstrates the complete data cleaning and preprocessing workflow using Python.

The cleaned and transformed dataset is prepared for Machine Learning applications. This project helped me develop practical knowledge of Pandas, NumPy, data visualization, and Scikit-learn preprocessing techniques.

---

**Project Category:** Data Science / Machine Learning

**Level:** Beginner

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
