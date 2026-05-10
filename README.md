# 📊 Data Visualizer — Interactive EDA & Visualization Toolkit

A comprehensive menu-driven Python project for Exploratory Data Analysis (EDA) and Data Visualization — load any CSV dataset and explore, clean, analyze and visualize it interactively using Pandas, NumPy, Matplotlib and Seaborn.

---

## 🚀 Features

| Feature | Description |
|---|---|
| Load Dataset | Load any CSV file dynamically at runtime |
| Explore Data | View first/last rows, column names, data types, basic info |
| DataFrame Operations | Check null values, describe dataset statistics |
| Handle Missing Data | Display, fill, drop or replace missing values |
| Descriptive Statistics | Generate full statistical summary (mean, std, min, max, quartiles) |
| Data Visualization | Bar, Line, Scatter, Pie, Histogram, Stack plots |
| Save Visualization | Export generated charts as image files |

---

## 📈 Charts Supported

| Chart Type | Use Case |
|---|---|
| Bar Plot | Compare categories |
| Line Plot | Show trends over time |
| Scatter Plot | Identify correlations |
| Pie Chart | Show proportions |
| Histogram | Show data distribution |
| Stack Plot | Compare cumulative data |

---

## 🛠️ Tech Stack

- **Language:** Python 3.13
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Concepts:** EDA, Data Cleaning, Data Visualization, DataFrame Operations
- **Dataset:** Sales data (550 rows × 6 columns)
- **Tool:** Jupyter Notebook

---

## 📁 Project Structure

```
python-data-visualizer/
│
├── visualizer.ipynb   # Main Jupyter Notebook
├── sales_data.csv     # Sample dataset used
└── README.md          # Project documentation
```

---

## ▶️ How to Run

1. Clone the repository
```bash
git clone https://github.com/ravindra-data/python-data-visualizer.git
```

2. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn
```

3. Open the notebook
```bash
jupyter notebook visualizer.ipynb
```

4. Load `sales_data.csv` when prompted and explore!

---

## 📸 Sample Dataset Preview

```
         Date     Product  Sales   Region  Profit  Quantity
0  2023-01-01  Headphones  32350    North    8713         2
1  2023-01-02  Smartwatch  32472     West    5069         6
2  2023-01-03      Tablet  33761    South   11883        28
3  2023-01-04  Smartwatch  30351    South    6853        29
4  2023-01-06  Smartwatch  28132  Central    2853        26

Total Rows: 550 | Columns: Date, Product, Sales, Region, Profit, Quantity
```

---

## 📊 Descriptive Statistics

```
              Sales        Profit    Quantity
count    550.000000    550.000000  550.000000
mean   27003.461818   7802.029091   24.347273
std    13043.566354   4289.600556   13.895176
min     5009.000000    501.000000    1.000000
max    49912.000000  14951.000000   49.000000
```

---

## 💡 What I Learned

- Loading and exploring real-world CSV datasets using Pandas
- Performing EDA — checking nulls, data types, descriptive stats
- Handling missing data using `fillna()`, `dropna()`
- Creating 6 different chart types using Matplotlib and Seaborn
- Building a complete data analysis pipeline from load to visualization

---
