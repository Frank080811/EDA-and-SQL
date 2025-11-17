# UK Confectionery Sales & Profitability Analysis

An end-to-end data analytics project exploring **regional performance, product profitability, and temporal sales trends** in the UK confectionery market.  

The project takes a raw CSV of transaction-level data, cleans and transforms it in Python, and loads it into an SQLite database to support **SQL-based analysis** aligned with clearly defined research objectives.

---

## 📌 Project Overview

This project investigates how different **confectionery types** (e.g., Biscuit, Biscuit Nut, Caramel, Plain) perform across **UK regions** (England, Scotland, Wales, Jersey, N. Ireland) over time.

The workflow includes:

1. Importing and inspecting a raw CSV dataset in **pandas**
2. Cleaning and preprocessing (missing values, outliers, categorical standardisation)
3. Computing summary statistics and **visualizing distributions & group-level patterns**
4. Exporting the cleaned data to an **SQLite database**
5. Answering business-driven questions using **SQL queries**

The final result is a clean, analysis-ready dataset that supports both **Python-based EDA** and **SQL-based reporting**.

---

## 🎯 Research Objectives

1. **Regional Profit Performance**  
   Determine which confectionery types generate the **highest and lowest profit margins** within each UK region.

2. **Temporal Sales Trends**  
   Examine how **units sold** and **revenue** change over time (monthly, quarterly, yearly) within each region.

3. **Regional Comparisons**  
   Identify which regions show **peak sales activity**, and how these peaks align with specific **months, quarters, or years**.

4. **Profitability Ratios**  
   Compute and visualize **profit margins**:
   \[
   \text{Profit Margin} = \frac{\text{Profit}}{\text{Revenue}} \times 100
   \]
   for each **confectionery type** and **region**.

---

## 📂 Dataset Description

**Source**: Provided CSV file (e.g. `raw_confectionery_sales.csv`)  

**Rows**: 1,001  
**Columns**: 7

| Column         | Type           | Description                                              |
|----------------|----------------|----------------------------------------------------------|
| `Date`         | datetime       | Transaction date                                        |
| `Country(UK)`  | categorical    | Region (England, Scotland, Wales, Jersey, N. Ireland)   |
| `Confectionary`| categorical    | Product type (Biscuit, Biscuit Nut, Caramel, etc.)      |
| `Units Sold`   | numeric        | Number of units sold                                    |
| `Cost(£)`      | numeric        | Cost per transaction or unit (depending on dataset)     |
| `Profit(£)`    | numeric        | Profit for the record                                   |
| `Revenue(£)`   | numeric        | Revenue generated for the record                        |

**Key Characteristics from EDA:**

- 5 UK regions
- 8 confectionery categories (with initial spelling inconsistencies: e.g. `Choclate Chunk` vs `Chocolate Chunk`, `Caramel nut` vs `Caramel Nut`)
- 802 unique dates → near daily granularity with multiple records per day
- Initial presence of **extreme negative outliers** in `Profit(£)` and `Revenue(£)` which were corrected/removed

---

## 🧹 Data Cleaning & Preprocessing

Main cleaning operations performed in Python with `pandas`:

1. **Handling Missing Values**
   - Median imputation for:
     - `Units Sold`
     - `Cost(£)`
   - `Profit(£)` imputed where missing using:
     \[
       \text{Profit(£)} = \text{Revenue(£)} - \text{Cost(£)}
     \]

2. **Outlier Detection and Treatment**
   - Identified **extreme negative values** in `Profit(£)` and `Revenue(£)` (e.g. ~–£22M).
   - Removed or filtered unreasonable outliers to stabilize:
     - mean
     - standard deviation
     - histogram and boxplot interpretation

3. **Categorical Normalisation**
   - Standardised the `Confectionary` labels:
     - Trimmed whitespace, normalized case.
     - Mapped near-duplicates, e.g.:
       - `Choclate Chunk` → `Chocolate Chunk`
       - `Caramel nut` → `Caramel Nut`
   - Ensured consistent categorical values for grouping and visualization.

4. **Date Handling**
   - Ensured `Date` is in `datetime` format.
   - Derived time-based features for analysis (in notebook / SQL):
     - `year`, `month`, `year_month`
     - `quarter`

---

## 📊 Exploratory Data Analysis (EDA)

EDA is implemented in Python using **pandas**, **seaborn**, and **matplotlib**.

Typical analyses include:

- **Distribution plots**
  - Histograms of `Revenue(£)` and `Profit(£)` (with and without log scale)
  - Inspection of negative-profit or negative-revenue cases

- **Categorical distributions**
  - Pie charts and bar charts of:
    - `Country(UK)` distribution
    - `Confectionary` distribution

- **Grouped summaries**
  - Average and total metrics by region:
    - Average revenue, profit, cost, units sold for each `Country(UK)`
  - Average metrics by confectionery:
    - Which products show highest average revenue?
    - Which show highest average profit / units sold?

- **Visual group comparisons**
  - Bar charts:
    - *Average Revenue by Confectionary Type*
    - *Average Profit by Country*

---

## 🗄️ Database & SQL Layer

To enable SQL-based analytics, the cleaned dataset is exported to an **SQLite** database.

### 1. Create SQLite Database and Load Data

```python
import pandas as pd
import sqlite3

# Load cleaned CSV
df = pd.read_csv("cleaned_confectionery_sales.csv")

# Create/connect to SQLite database
conn = sqlite3.connect("confectionery_sales.db")

# Write DataFrame to 'sales' table
df.to_sql("sales", conn, if_exists="replace", index=False)

conn.close()
