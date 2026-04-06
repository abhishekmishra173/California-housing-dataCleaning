# 🏠 California Housing: Data Cleaning & Visualization Project

## 📋 Project Overview

This project demonstrates a professional data science workflow that transforms a raw and messy dataset into a clean, structured, and visually insightful report.

Using a dataset of 20,640 California housing records, the project implements a full pipeline including:

 **Data Preprocessing**
**Outlier Handling**
**Statistical Storytelling**
**Data Visualization**


## 🎯 Project Objectives
1. Handle Missing Values & Duplicates

Identify and resolve missing data and redundant records.

2. Outlier Management

Detect and treat extreme values using the IQR (Interquartile Range) method.

3. Data Visualization

Create professional charts using Pandas, Matplotlib, and Seaborn.

4. Storytelling with Data

Convert technical analysis into meaningful and easy-to-understand insights.

## 🛠️ Step-by-Step Technical Procedure
**Step 1: Data Loading & Environment Setup**

The project was conducted using VS Code with Python 3.9.
The dataset was loaded directly using Pandas to avoid file path issues.

## Libraries used
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np

## Load dataset
df = pd.read_csv('housing.csv')

**Step 2: Data Audit (Identifying the Mess)**

Before preprocessing, the dataset was analyzed for inconsistencies:

Missing Values:
207 missing entries found in total_bedrooms
Duplicate Records:
No duplicate rows detected

This step ensured clarity on data quality issues.

**Step 3: Data Preprocessing (Cleaning)**

The following techniques were applied:

Median Imputation:
Missing values in total_bedrooms were replaced with the median value (435.0)
→ Median was chosen to avoid distortion caused by extreme values
Data Standardization:
All columns were verified and formatted correctly for analysis

**Step 4: Outlier Handling (IQR Method)**

To handle extreme values in median_house_value, the IQR method was applied:

Process:
Calculate Q1 (25th percentile) and Q3 (75th percentile)
Compute IQR = Q3 − Q1
Determine upper bound
Findings:
1,071 outliers identified
Values above approximately $482,000
Action Taken:
Outliers were capped at the upper bound

**Step 5: Visual Dashboard Generation**

A professional dashboard was created and saved as:
### 📁 Housing_Final_Dashboard.png

**Chart 1 – Distribution:**
Histogram showing housing price distribution after cleaning

**Chart 2 – Comparison:**
Bar chart showing impact of ocean proximity on housing prices

**📊 Key Findings (Storytelling)**

**🌊 Location Premium**

Properties located near the ocean or bay are significantly more expensive than inland properties.

### 💰 Market Distribution

Most houses fall within the price range of $150,000 – $300,000.

### ✅ Data Completeness

Median imputation ensured 100% data retention by filling all missing values.

## 📂 Project Structure
\`\`\`text
California_Housing_Project/
│
├── housing.csv                 # Raw dataset
├── data_cleaning.ipynb         # Main notebook
├── Housing_Final_Dashboard.png # Final visualization
└── README.md  
\`\`\`

## Documentation
### ⚙️ Requirements & Installation

Install required libraries using:

\`\`\`bash
pip install pandas matplotlib seaborn numpy
📌 Project Status
\`\`\`

## 👨‍💻 Author

**Abhishek Mishra**

## 🖥️ Environment
VS Code
Python 3.9

## 📅 Date

April 2026