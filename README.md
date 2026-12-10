# Task 1: Data Cleaning & Preprocessing (Titanic Dataset)

Synent Technologies Data Science Internship, Basic Level, Task 1
Author: Gözde Dilek Sak

## Problem Statement

Raw data is rarely ready for analysis. The Titanic passenger dataset contains missing values, columns with unsuitable data types and unclear column names. The goal of this project is to **clean and prepare the raw Titanic data for analysis** by:

1. Handling missing values
2. Removing duplicate rows
3. Converting data types
4. Renaming columns

**Output:** a clean dataset (`titanic_clean.csv`) that is ready for analysis.

## Dataset Details

- **Name:** Titanic passenger dataset (891 passengers)
- **Source:** Kaggle "Titanic: Machine Learning from Disaster" competition (https://www.kaggle.com/c/titanic). The copy used in the notebook was loaded from https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv
- **Size:** 891 rows and 12 columns
- **Files in this repository:**
  - `titanic_raw.csv`: the original data before cleaning
  - `titanic_clean.csv`: the cleaned data

### Columns (original names)

| Column | Description |
|---|---|
| PassengerId | Unique ID of each passenger |
| Survived | Survival status (0 = No, 1 = Yes) |
| Pclass | Ticket class (1 = first, 2 = second, 3 = third) |
| Name | Passenger name |
| Sex | Passenger sex |
| Age | Age in years |
| SibSp | Number of siblings / spouses aboard |
| Parch | Number of parents / children aboard |
| Ticket | Ticket number |
| Fare | Ticket price paid |
| Cabin | Cabin number |
| Embarked | Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton) |

### Problems found in the raw data

| Column | Missing values | Percentage |
|---|---|---|
| Cabin | 687 | 77.1% |
| Age | 177 | 19.9% |
| Embarked | 2 | 0.2% |

In total there were **866 missing values**. In addition, `Pclass` and `Survived` were stored as numbers although they are categories, `Sex` and `Embarked` were stored as text, `Age` was stored as a decimal number, and several column names were unclear abbreviations (`Pclass`, `SibSp`, `Parch`).

## Approach

The work was done in Google Colab with Python (pandas and numpy). Before changing anything, an untouched copy of the raw data was saved so the result could be compared before and after cleaning.

**1. Duplicate rows**
Duplicates were checked with `df.duplicated()`. The check was repeated while ignoring `PassengerId`, because a unique ID can hide the same passenger entered twice. Both checks returned **0**, so no rows needed to be removed.

**2. Renaming columns**
All columns were renamed to clear, lowercase `snake_case` names:

| Old name | New name |
|---|---|
| PassengerId | passenger_id |
| Survived | survived |
| Pclass | passenger_class |
| Name | name |
| Sex | sex |
| Age | age |
| SibSp | siblings_spouses |
| Parch | parents_children |
| Ticket | ticket |
| Fare | fare |
| Cabin | cabin |
| Embarked | embarked |

**3. Missing values**
Each column was handled with a different method, chosen by how much data was missing and what the column represents:

- **age (177 missing):** filled with the **median age of the passenger's own group** (ticket class and sex combined). The median is not affected by extreme values, and the group medians differ clearly, so a group-based estimate is more realistic than one global value. Deleting these rows would have removed about 20% of the data.

  | Class | Sex | Median age |
  |---|---|---|
  | 1 | female | 35.0 |
  | 1 | male | 40.0 |
  | 2 | female | 28.0 |
  | 2 | male | 30.0 |
  | 3 | female | 21.5 |
  | 3 | male | 25.0 |

- **embarked (2 missing):** a categorical column, so the **most frequent value (mode)** was used. This is `S` (Southampton, 644 passengers). With only 2 rows affected, the effect on the results is negligible.
- **cabin (687 missing):** more than three quarters of the values were missing, so filling them would mean inventing data. However, whether a cabin was recorded turned out to be informative. Passengers with a recorded cabin had a survival rate of about **66.7%**, compared with about **30.0%** for passengers without one. A new indicator column `has_cabin` (1 = recorded, 0 = missing) was created and the original `cabin` column was dropped.

**4. Data types**

| Column | Old type | New type | Reason |
|---|---|---|---|
| survived | int64 | category | Two groups, not a quantity |
| passenger_class | int64 | category | Class 2 is not "twice" class 1 |
| sex | object | category | Few repeating values |
| embarked | object | category | Few repeating values |
| age | float64 | int64 | Whole years are easier to read (converted after filling the missing values) |

`name` and `ticket` are free text and stay as `object`. `fare` is a real decimal amount and stays `float64`.

## Results

| | Rows | Columns | Missing values | Duplicate rows |
|---|---|---|---|---|
| Raw data | 891 | 12 | 866 | 0 |
| Clean data | 891 | 12 | 0 | 0 |

- All **866 missing values** were handled and the clean dataset has **0 missing values**.
- No duplicate rows were found, so all 891 passengers were kept.
- The number of columns stayed at 12: `cabin` was removed and `has_cabin` was added.
- The saved file `titanic_clean.csv` was loaded again and verified: shape (891, 12) and no missing values.

**Note:** CSV files do not store data types, so the category and integer conversions exist in the notebook and are not kept in the CSV file. If the file is loaded again, the types can be re-applied with the code in the notebook.

## Repository Structure

```
.
├── README.md
├── synent_task1_titanic_data_cleaning.ipynb   # full step-by-step notebook
├── titanic_raw.csv                            # original data
└── titanic_clean.csv                          # cleaned data
```

## How to Run

1. Open `synent_task1_titanic_data_cleaning.ipynb` in Google Colab (or Jupyter Notebook).
2. Run all cells in order (Runtime > Run all). The notebook loads the data directly from the URL above, so no manual upload is needed.

## Tools

Python, pandas, numpy, Google Colab
