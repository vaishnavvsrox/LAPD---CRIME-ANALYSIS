# 🚔 Los Angeles Crime Data Analysis (2020–Present)

### Exploratory Data Analysis | Python | Jupyter Notebook

---

## 📌 Project Overview

This project focuses on analysing real-world crime data from Los Angeles, California, using Python and various data analytics libraries.

The primary objective is to explore crime patterns, identify trends, examine geographical distributions, and understand the relationship between crime occurrences and victim demographics.

The project involves data preprocessing, data cleaning, statistical analysis, and Exploratory Data Analysis (EDA) to transform raw crime records into meaningful insights.

## 🎯 Project Objectives

- Analyse crime trends across different years and time periods.
- Identify the most frequently reported crime categories.
- Examine crime distribution across different geographical areas.
- Analyse victim demographics, including age, sex, and descent.
- Investigate crime occurrence patterns based on date and time.
- Understand crime severity and investigation status.
- Identify missing values, duplicate records, and data inconsistencies.
- Perform univariate, bivariate, and multivariate analysis.
- Generate meaningful insights using statistical methods and visualisations.

---

## 📂 Dataset Information

**Dataset Name:** Crime Data from 2020 to Present

**Source:** Los Angeles Police Department (LAPD)

**Source Platform:** City of Los Angeles Open Data Portal

**Original Format:** CSV

**Processed Dataset:** Approximately 283,807 rows and 38 columns.

### 🔗 Dataset Source & URL

The dataset used in this project was obtained from the official Los Angeles Open Data Portal, published by the Los Angeles Police Department (LAPD).

- **Official Dataset:** [Crime Data from 2020 to 2024 – Los Angeles Open Data](https://data.lacity.org/Public-Safety/Crime-Data-from-2020-to-2024/2nrs-mtv8)
- **Data.gov Reference:** [Crime Data from 2020 to Present](https://catalog.data.gov/dataset/crime-data-from-2020-to-present)
- **Data Provider:** Los Angeles Police Department (LAPD)
- **Geographical Coverage:** Los Angeles, California, USA
- **Download Format:** CSV

### Dataset Description

The dataset contains reported crime incidents across Los Angeles, including information about crime descriptions, occurrence dates, geographical locations, victim demographics, premises, weapons, and investigation status.

### Key Features

| Column | Description |
|---|---|
| DR_NO | Crime report identification number |
| DATE REPORTED | Date the crime was reported |
| DATE INCIDENT OCC | Date the crime occurred |
| TIME OF INCIDENT | Time of crime occurrence |
| AREA NAME | Geographical area where the crime occurred |
| CRIME DESCRIPTION | Description of the reported crime |
| CRIME SEVERITY | Crime classification |
| VICT AGE | Age of the victim |
| VICT SEX | Sex of the victim |
| VICT DESCENT | Victim descent |
| PREMISES | Type of premises where the crime occurred |
| WEAPON | Weapon information |
| STATUS | Investigation status |
| LAT / LONG | Geographical coordinates |

*Note: The processed dataset contains approximately 283,807 records and 38 columns. The original dataset and the processed dataset may differ in their structure and number of records due to sampling, preprocessing, and column transformations.*

---

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| Jupyter Notebook | Development environment |
| Anaconda | Python environment and package management |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical data visualisation |
| CSV | Dataset storage format |

---

## 🧹 Data Cleaning & Preprocessing

The raw dataset was processed to improve data quality and ensure consistency before performing exploratory analysis.

The preprocessing activities included:

- Inspecting dataset dimensions, column names, and data types.
- Identifying and handling missing values.
- Checking for duplicate records.
- Correcting inconsistent data formats.
- Converting date and time columns into appropriate formats.
- Handling invalid and inconsistent categorical values.
- Examining numerical columns for unusual values and outliers.
- Removing unnecessary columns where appropriate.
- Preparing the cleaned dataset for further analysis.

---

## 📊 Exploratory Data Analysis (EDA)

The project applies three major types of exploratory analysis.

### 1. Univariate Analysis

Examining individual variables to understand their distributions and characteristics.

Examples:

- Distribution of crime categories.
- Victim age distribution.
- Crime frequency across different years.
- Distribution of investigation statuses.
- Frequency of crimes across different premises.

### 2. Bivariate Analysis

Examining relationships between two variables to identify patterns and associations.

Examples:

- Crime categories across geographical areas.
- Victim age across crime categories.
- Crime occurrences across different time periods.
- Relationship between crime severity and investigation status.

### 3. Multivariate Analysis

Examining multiple variables simultaneously to identify more complex patterns.

Examples:

- Crime categories, geographical areas, and occurrence years.
- Victim demographics across different crime categories.
- Crime distribution based on time, location, and severity.

---

## 📈 Analytical Outcomes

The analysis aims to provide insights into:

- Major crime categories reported in Los Angeles.
- Changes in crime frequency across different years.
- Areas with higher concentrations of reported incidents.
- Victim demographic patterns.
- Temporal patterns in crime occurrences.
- Relationships between crime classifications and other recorded attributes.

---

## 📁 Project Structure

```text
Los-Angeles-Crime-Data-Analysis/
│
├── Crime Analysis-Los Angeles.ipynb
│
├── Dataset/
│   └── crime_data.csv
│
├── README.md
│
└── requirements.txt
```

*Note: The folder and file names above are suggested. Modify them according to your actual GitHub repository structure.*

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Los-Angeles-Crime-Data-Analysis.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Los-Angeles-Crime-Data-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook to explore the data-cleaning process and analytical workflow.

---

## 📌 Project Status

**Completed:** Data Cleaning and Exploratory Data Analysis.

Further analysis and additional visualisations can be incorporated as the project develops.

---

## 👨‍💻 Author

**Vaishnav VS**

Aspiring Data Analyst | Python | SQL | Excel | Power BI

- [LinkedIn](https://www.linkedin.com/in/vaishnav-v-s2002/)

---

⭐ If you find this project useful, consider starring the repository!

**Data Source:** Los Angeles Police Department (LAPD) – City of Los Angeles Open Data Portal.
