# README.md

# Heart Disease Dataset Analysis

## Table of Contents

1. [Introduction](#introduction)
2. [Imports](#imports)
3. [Task 1: Load and Explore the Dataset](#task-1-load-and-explore-the-dataset)
    - [Loading the Dataset](#loading-the-dataset)
    - [Dataset Exploration](#dataset-exploration)
        1. Inspect first rows
        2. Show dataset info
        3. Handle missing values
        4. Drop columns with high missing values
        5. Convert to numeric
        6. Impute missing values
4. [Task 2: Basic Data Analysis](#task-2-basic-data-analysis)
    - [Descriptive Statistics](#descriptive-statistics)
    - [Group Statistics](#group-statistics)
5. [Task 3: Data Visualization](#task-3-data-visualization)
    - [Line Chart](#line-chart)
    - [Bar Chart](#bar-chart)
    - [Histogram](#histogram)
    - [Scatter Plot](#scatter-plot)


### Introduction
This document outlines the analysis process for a heart disease dataset. It encompasses dataset loading, exploration, basic data analysis, and data visualization.

### Imports
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np
import zipfile
import os
```

### Task 1: Load and Explore the Dataset
#### Loading the Dataset
```python
# Extract files if not already extracted
zip_path = "C:/Users/ADMIN/Downloads/heart+disease.zip"
extract_path = "C:/Users/ADMIN/Downloads/heart_disease_data"

    if not os.path.exists(extract_path):
        with zipfile.ZipFile(zip_path, "r") as z:
            z.extractall(extract_path)
    
    # Load dataset
    df = pd.read_csv(f"{extract_path}/processed.hungarian.data", header=None)
    print("\nDataset loaded successfully.")
```
#### Dataset Exploration
- **Inspect first rows**: Display the first several rows to get a preliminary look at the data.
- **Show dataset info**: Display the dataset's info including column types and memory usage.
- **Handle missing values**: Replace question mark ('?') with `NaN` and handle missing values.
- **Drop columns with high percentage of missing values** (10th, 11th, 12th index-based).
- **Convert all columns to numeric**: This is crucial for further analysis and visualization.
- **Impute missing values with the mean**: Replace remaining `NaN` values with the mean of their respective columns.

### Task 2: Basic Data Analysis
#### Descriptive Statistics
```python
# Basic Statistics:
print("\nBasic Statistics:")
display(df.describe())
```
#### Group Statistics
```python
# Grouping by column (assumed diagnosis or target)
target_col = df.columns[-1]
print("\nGrouping by column {} (assumed diagnosis/target):".format(target_col))
group_stats = df.groupby(target_col).mean()
display(group_stats)
```
### Task 3: Data Visualization
#### Line Chart
Visualize the trend of the first numeric column over the index.

#### Bar Chart
Show the average values of a feature across different diagnosis categories.

#### Histogram
Display the distribution of a numeric feature.

#### Scatter Plot
Explore the relationship between two numeric features using color to denote the target category.

---

**Note**: This analysis assumes that the last column is the diagnosis or target variable. Always ensure to verify this assumption with domain knowledge or detailed dataset information.

**Additional Instructions**:
- Ensure that the file paths and assumptions about the dataset align with your local setup.
- Further exploration may involve feature engineering, model building, and validation.
- Always save your work and make your Jupyter Notebook, or script, reproducible by documenting each step.

Happy analyzing!
