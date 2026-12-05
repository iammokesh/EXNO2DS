# EXNO2DS
# AIM:
To perform Exploratory Data Analysis on the given data set.
      
# EXPLANATION:
  The primary aim with exploratory analysis is to examine the data for distribution, outliers and anomalies to direct specific testing of your hypothesis.
  
# ALGORITHM:
STEP 1: Import the required packages to perform Data Cleansing,Removing Outliers and Exploratory Data Analysis.

STEP 2: Replace the null value using any one of the method from mode,median and mean based on the dataset available.

STEP 3: Use boxplot method to analyze the outliers of the given dataset.

STEP 4: Remove the outliers using Inter Quantile Range method.

STEP 5: Use Countplot method to analyze in a graphical method for categorical data.

STEP 6: Use displot method to represent the univariate distribution of data.

STEP 7: Use cross tabulation method to quantitatively analyze the relationship between multiple variables.

STEP 8: Use heatmap method of representation to show relationships between two variables, one plotted on each axis.

## CODING AND OUTPUT
 ```python
        # STEP 1: IMPORT REQUIRED PACKAGES

import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# Load Dataset
data = pd.read_csv('titanic_dataset.csv')

# Clean column names
data.columns = data.columns.str.strip().str.lower()

print("First 5 Rows:")
print(data.head())

print("\nColumn Names:")
print(data.columns.tolist())


# STEP 2: REPLACE NULL VALUES USING MEDIAN AND MODE

print("\nNull Values Before Cleaning:")
print(data.isnull().sum())

# Replace missing numerical values using Median
for col in data.select_dtypes(include=np.number).columns:
    data[col] = data[col].fillna(data[col].median())

# Replace missing categorical values using Mode
for col in data.select_dtypes(include=['object', 'category']).columns:
    if data[col].isnull().any():
        data[col] = data[col].fillna(data[col].mode()[0])

print("\nNull Values After Cleaning:")
print(data.isnull().sum())


# STEP 3: USE BOXPLOT TO ANALYZE OUTLIERS

# Select numerical column
numeric_columns = data.select_dtypes(include=np.number).columns

# Use Age column if available, otherwise first numerical column
target = 'age' if 'age' in numeric_columns else numeric_columns[0]

plt.figure(figsize=(8, 5))
sns.boxplot(x=data[target])
plt.title('Boxplot - ' + target)
plt.show()


# STEP 4: REMOVE OUTLIERS USING IQR METHOD

Q1 = data[target].quantile(0.25)
Q3 = data[target].quantile(0.75)

IQR = Q3 - Q1

lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR

# Remove outliers
data = data[(data[target] >= lower) & (data[target] <= upper)]

print("\nDataset After Removing Outliers:")
print(data.shape)

plt.figure(figsize=(8, 5))
sns.boxplot(x=data[target])
plt.title('Boxplot After Removing Outliers')
plt.show()


# STEP 5: USE COUNTPLOT FOR CATEGORICAL DATA

# Select categorical column
categorical_columns = data.select_dtypes(
    include=['object', 'category', 'bool']
).columns

if len(categorical_columns) > 0:
    cat_col = 'sex' if 'sex' in categorical_columns else categorical_columns[0]

    plt.figure(figsize=(6, 4))
    sns.countplot(x=cat_col, data=data)
    plt.title('Countplot - ' + cat_col)
    plt.show()


# STEP 6: USE DISPlot FOR UNIVARIATE DISTRIBUTION

sns.displot(data=data, x=target, kde=True)
plt.title('Distribution of ' + target)
plt.show()


# STEP 7: USE CROSS TABULATION

# Find two categorical columns
if len(categorical_columns) >= 2:

    col1 = 'sex' if 'sex' in data.columns else categorical_columns[0]

    # Use survived if available, otherwise another categorical column
    col2 = 'survived' if 'survived' in data.columns else next(
        col for col in categorical_columns if col != col1
    )

    cross_tab = pd.crosstab(data[col1], data[col2])

    print("\nCross Tabulation:")
    print(cross_tab)


# STEP 8: USE HEATMAP TO SHOW RELATIONSHIPS

numeric_data = data.select_dtypes(include=np.number)

correlation = numeric_data.corr()

plt.figure(figsize=(10, 6))
sns.heatmap(correlation, annot=True, cmap='coolwarm', fmt='.2f')
plt.title('Correlation Heatmap')
plt.show()


# FINAL DATASET

print("\nFinal Dataset:")
print(data.head())

print("\nFinal Dataset Shape:")
print(data.shape)

print("\nProgram Completed Successfully!")
 ```

# RESULT
<img width="710" height="342" alt="image" src="https://github.com/user-attachments/assets/98639756-9f64-4a1e-96dd-96e61dc14399" />
<img width="1044" height="344" alt="image" src="https://github.com/user-attachments/assets/f95b4783-a30d-43aa-a05a-b4a831af8d41" />
<img width="334" height="297" alt="image" src="https://github.com/user-attachments/assets/0b5a4a23-a994-40d3-aad3-00ba9c615e78" />
<img width="742" height="517" alt="image" src="https://github.com/user-attachments/assets/f51e3736-2395-4f26-bf5b-00cbd9233baf" />
<img width="678" height="442" alt="image" src="https://github.com/user-attachments/assets/47bea234-771d-40df-9e85-b14338bf271b" />
<img width="752" height="550" alt="image" src="https://github.com/user-attachments/assets/860dee45-0d7c-4840-a002-2515a894f04b" />
<img width="754" height="710" alt="image" src="https://github.com/user-attachments/assets/4751ac9c-2c8e-408a-a712-a9a94342f2e5" />


